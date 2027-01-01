---
title: "Stream SharePoint Files as a ZIP: No Temp Folder, No Timer"
description: "Learn how to stream SharePoint files into a ZIP straight from an Azure Function with Graph contentStream, with no temp folder, no blob link and no cleanup timer."
# set to the day the pull request is opened (after the original is indexed by Google)
date: 2026-12-20T08:00:00+01:00
author: "Jeppe Spanggaard"
githubname: jeppesc11
# don't change
categories: ["Community post"]
# link to the thumbnail image for the post
images:
- images/stream-sharepoint-files-as-zip.png
# don't change
tags: []
# don't change
type: "regular"
canonicalUrl: https://jeppe-spanggaard.dk/blogs/stream-sharepoint-files-as-zip/
---

*Originally published on [jeppe-spanggaard.dk](https://jeppe-spanggaard.dk/blogs/stream-sharepoint-files-as-zip/).*

> **TL;DR:** Don't build the ZIP first. Open a `ZipArchive` straight on the HTTP response body, read each SharePoint file from Graph's `/contentStream` and copy it into its entry, so the first byte leaves after under a second and nothing touches the disk. Send the Kiota request with `SendPrimitiveAsync<Stream>`, not `SendNoContentAsync`, or `HttpClient` buffers every file in memory first. In the browser, save with `showSaveFilePicker` and `pipeTo`, so the ZIP doesn't land in memory there instead.

Two years ago I wrote a post about [exporting SharePoint files as a zip](https://jeppe-spanggaard.dk/blogs/download-multiple-files-from-sharepoint/). It ended with an admission: the zip files piled up on disk, a timer job deleted them afterwards, and I didn't think that was the best solution.

Then the same requirement came back. A client portal, where an employee picks a folder, a task's files or a whole project and gets it all as one zip.

This time I wanted it done properly. No temp folder, no cleanup timer.

My first "proper" version didn't survive the evening.

## The Blob Detour (Or: 230 Seconds)

The old solution's problem was the disk, so I moved the zip off it. The function built the zip into Azure Blob Storage and answered with a link that lived for five minutes. No local files. Still a container, though, and still a cleanup timer for the leftovers. Next to it, I put a route that streamed the zip straight into the answer, as a trial.

Clean. And wrong.

An HTTP-triggered function on Azure gets at most 230 seconds to respond, whatever its own timeout says. The hosting docs put it in a footnote and blame the Azure Load Balancer's idle timeout. My blob version couldn't respond until the whole zip was written, because the response *was* the link. In practice that capped the zip at about 1 GB.

The trial route didn't have that problem. I tested it against the deployed function the same evening: the first byte of the zip arrived after 0.8 seconds, and a client throttled to 120 KB/s got the whole zip in 251.8 seconds. That's past 230, and the connection stayed up. My reading is that the limit is about an *idle* connection, and a stream that keeps sending is never idle. That's what I measured, not something the docs promise. On paper, the next limit is the function's own timeout, which is 30 minutes on my plan.

The blob container, the link and the cleanup timer went out in the next commit.

## How do you download multiple SharePoint files as one zip without running out of memory?

You don't build the zip at all. I open a `ZipArchive` directly on the HTTP response stream, then for each file I open Graph's `/contentStream` and copy it into a new zip entry. Each file flows from SharePoint, through the function, to the browser, and only a buffer's worth of it is ever in memory.

Think of a conveyor belt instead of a warehouse. The 2024 version filled a warehouse (the disk) and needed a janitor (the timer). This one never stores anything.

The function is isolated worker with ASP.NET Core integration, so it can return its own `IActionResult` and write to `Response.Body` itself:

```csharp
private sealed class ZipStreamResult(ZipExporter exporter, ExportPlan plan) : IActionResult
{
    public async Task ExecuteResultAsync(ActionContext context)
    {
        var http = context.HttpContext;
        http.Response.ContentType = "application/zip";
        http.Response.Headers.ContentDisposition = ZipExporter.DispositionOf(plan.FileName);
        http.Response.Headers.CacheControl = "no-store";
        http.Features.Get<IHttpResponseBodyFeature>()?.DisableBuffering();
        if (http.Features.Get<IHttpBodyControlFeature>() is { } body)
        {
            body.AllowSynchronousIO = true;
        }

        await exporter.WriteAsync(plan, http.Response.Body, http.RequestAborted);
    }
}
```

And the writer, simplified to one file at a time:

```csharp
public async Task WriteAsync(ExportPlan plan, Stream output, CancellationToken ct)
{
    await using var zip = await ZipArchive.CreateAsync(
        output, ZipArchiveMode.Create, leaveOpen: true, entryNameEncoding: null, ct);

    foreach (var entry in plan.Entries)
    {
        await using var source = await site.OpenContentStreamAsync(entry.DriveId, entry.DriveItemId, ct);
        if (source is null)
        {
            continue; // deleted from SharePoint after the plan was made
        }

        await using var target = await zip
            .CreateEntry(entry.Path, CompressionLevel.NoCompression)
            .OpenAsync(ct);
        await source.CopyToAsync(target, ct);
    }
}
```

**What's happening here?**

1. `ZipArchive.CreateAsync` and `ZipArchiveEntry.OpenAsync` are new in .NET 10. In `ZipArchiveMode.Create`, the archive writes forward only, so it never needs to seek in the response stream.
2. `DisableBuffering()` tells ASP.NET Core to send bytes as they're written, instead of collecting the response first. `AllowSynchronousIO` is a safety net: Kestrel throws on synchronous writes by default, and I didn't want to find out in production that something in the zip stack still makes one.
3. `CompressionLevel.NoCompression`, because the files are mostly PDFs and Office documents, which are compressed already. Compressing them again costs CPU and slows the stream for almost no gain.
4. `ExportPlan` is made *before* the first byte. Finding the files, checking access and refusing an empty zip all happen up front (more on why in the Gotchas).

## The Kiota Method That Read Everything First

The first streaming version worked. Then I ran the export ten times in a row locally and watched the worker climb to 545 MB.

The v1.0 Graph SDK I use has no request builder for `/contentStream`, so I build the request by hand and send it through the SDK's `RequestAdapter`. I'd sent it with `SendNoContentAsync` and a `NativeResponseHandler`, to get the raw `HttpResponseMessage` back. Kiota's `SendNoContentAsync` calls `HttpClient.SendAsync` without `HttpCompletionOption.ResponseHeadersRead`, and that overload doesn't return until the entire response body is read. So every file sat fully in memory before I'd copied a single byte.

`SendPrimitiveAsync<Stream>` is the one that asks for `ResponseHeadersRead`:

```csharp
var request = new RequestInformation(Method.GET,
    "{+baseurl}/drives/{driveId}/items/{itemId}/contentStream",
    new Dictionary<string, object> { ["driveId"] = driveId, ["itemId"] = itemId });

var handler = new NativeResponseHandler();
request.AddRequestOptions([new ResponseHandlerOption { ResponseHandler = handler }]);

// Before: the whole file was in memory when this returned
// await graph.RequestAdapter.SendNoContentAsync(request, cancellationToken: ct);

// After: returns as soon as the headers are in
await graph.RequestAdapter.SendPrimitiveAsync<Stream>(request, cancellationToken: ct);

var response = (HttpResponseMessage)handler.Value!;
if (response.StatusCode == HttpStatusCode.NotFound)
{
    response.Dispose();
    return null;
}

response.EnsureSuccessStatusCode();
return await response.Content.ReadAsStreamAsync(ct);
```

Same request, same handler, one method name changed. After the fix the worker stayed flat over the same ten exports.

Nothing fails here. Memory just climbs with every export, and nothing in the logs tells you why.

## Don't Let a Slow Client Hold SharePoint's Hand

One file at a time straight through has a catch: the SharePoint read goes at the *client's* pace. On a slow connection, SharePoint dropped a 24 MB file read while it trickled out at 120 KB/s.

So the real writer splits the work. Files are fetched in parts of at most 8 MB (a big file in `Range` requests, a small one whole), four at a time, with at most 48 MB in flight per zip, and written into the zip in order. SharePoint gets read at full speed and released, and only the buffered parts wait for the client. A part that fails is fetched again, up to three tries.

It made the export faster too. A folder that took 2.6 seconds locally took 1.9, with every file byte for byte the same.

## Why I Dropped Graph Batching

The 2024 version, and my post on [mapping Graph batch responses](https://jeppe-spanggaard.dk/blogs/graph-batching-file-content-mapping/), fetched files in `$batch` requests of 20. That doesn't stream. A batch answer is one JSON document, with the file content base64-encoded inside it, so nothing moves until the whole batch is in.

And batching saves round trips, not requests. Every step in a batch still counts against SharePoint's throttling. For a zip, four parallel streams beat one big JSON blob.

## The Browser Is a Client Too

If the browser does `fetch(url).then(r => r.blob())`, it holds the entire zip in memory before the user sees a file. I'd moved the problem from my server to their laptop.

So the browser streams too. It asks where to save first, then pipes the response straight into that file:

```ts
const file = await window.showSaveFilePicker({
    suggestedName,
    types: [{ description: 'Zip', accept: { 'application/zip': ['.zip'] } }],
});

const response = await fetch(url, { headers: { Authorization: `Bearer ${token}` } });
await response.body!.pipeThrough(countBytes).pipeTo(await file.createWritable());
```

The order matters. `showSaveFilePicker` needs transient user activation, which means it has to run straight from the click. If you await the fetch first, the activation can expire, and the picker throws a `SecurityError`. The `countBytes` transform just counts chunks for a progress label.

The catch is support: `showSaveFilePicker` is Chromium only (Edge and Chrome). Firefox and Safari don't have it. So the portal checks for it and tells the user when the browser can't save a zip this way.

## Gotchas

- **Once the first byte is out, you can't answer 500.** The `200 OK` and the headers are already sent. If SharePoint fails halfway, the client gets a broken zip, not an error code. Do everything that can refuse (find the files, check access, answer 409 when there's nothing to zip) before you write a byte, and make the streaming part retry.
- **An Office file isn't the size SharePoint says it is.** SharePoint writes its fields into a `.docx` or `.xlsx` when it serves it, so the bytes you get don't match `driveItem.size`. My `Range` parts were cut from the stored size, so for those files they didn't add up. When the served length differs, I stream that file whole instead, and resume it with `Range` at the last byte if the connection drops.
- **`/contentStream` is only documented in beta.** There's no v1.0 page, and no builder in the v1.0 SDK either, not even the newest one. `Microsoft.Graph.Beta` has it (`ContentStreamRequestBuilder`), but I didn't want to pull in the whole beta SDK for one endpoint. So I build the `RequestInformation` by hand and send it through my v1.0 client. That means I'm calling an endpoint v1.0 doesn't document: it works, but nothing promises it will keep working. If that bothers you, the documented v1.0 `/content` answers with a `302` to a pre-authenticated download URL, and `Range` goes on that URL, not on `/content`. Either way, the beta page is the one to read for how `Range` and `206 Partial Content` behave.
- **Names need two kinds of cleaning.** `Content-Disposition` gets both `filename="..."` with an ASCII fallback and `filename*=UTF-8''...` so æøå survive. Inside the zip, two files with the same name in one folder become `report.pdf` and `report (2).pdf`, and characters Windows refuses (`<>:"/\|?*`) become `_`. Otherwise the unzip fails on the user's machine, not yours.
- **Files can vanish between plan and stream.** Someone deletes a file after the plan is made, and `/contentStream` answers 404. I skip the file rather than break the whole zip.

## Wrapping Up

The 2024 version worked, and the client was happy with it. But it stored every zip, so it needed a disk to fill and a timer to empty it.

The rule I'd give my 2024 self: don't build the zip, stream it. Open the archive on the response, pull each file from `/contentStream` with a method that doesn't buffer, and let the browser write it straight to disk. Nothing is stored anywhere, so there's nothing to clean up.

## References

- [Get file by contentStream (Microsoft Graph beta)](https://learn.microsoft.com/en-us/graph/api/driveitem-get-contentstream?view=graph-rest-beta), only documented in beta, and the page that shows the `Range` header
- [Download driveItem content (Microsoft Graph v1.0)](https://learn.microsoft.com/en-us/graph/api/driveitem-get-content?view=graph-rest-1.0)
- [Azure Functions scale and hosting: function app timeout duration](https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale#timeout), the 230-second footnote
- [ZipArchive.CreateAsync](https://learn.microsoft.com/en-us/dotnet/api/system.io.compression.ziparchive.createasync), .NET 10 and later
- [HttpClient.SendAsync](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpclient.sendasync), the default overload waits for the whole body
- [HttpClientRequestAdapter.cs (kiota-dotnet source)](https://github.com/microsoft/kiota-dotnet/blob/main/src/http/httpClient/HttpClientRequestAdapter.cs), where `SendPrimitiveAsync<Stream>` switches to `ResponseHeadersRead`
- [Window: showSaveFilePicker() method](https://developer.mozilla.org/en-US/docs/Web/API/Window/showSaveFilePicker)
