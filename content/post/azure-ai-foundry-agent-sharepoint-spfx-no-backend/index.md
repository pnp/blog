---
title: "Call an Azure AI Foundry agent from SharePoint with SPFx, without a backend"
date: 2026-12-28T18:05:54-00:00
author: "Ayoub E."
githubname: Ayoub-EL-GARMIT
categories: ["Community post"]
images:
- images/thumbnail.png
tags: ["SharePoint Framework (SPFx)", "Azure AI Foundry", "Microsoft Graph"]
type: "regular"
draft: false
---

You built an agent in Azure AI Foundry and want people to use it on a SharePoint page. A common answer is to host a small API between the two, with a key to protect. An SPFx web part can also call the agent directly, with the identity of the person who is signed in.

This post walks through the four parts that matter: the token, the streamed answer, the function calls and the permissions. The snippets are simplified from [Foundry Agents](https://nemoura.com/en/foundry-agents), a free, MIT-licensed web part written by my colleague Youssef El Garmit.

![An agent answering on a SharePoint page, with its sources and a table of invoices](images/thumbnail.png)

*Illustration with sample data, French user interface.*

## The flow

1. The web part asks SPFx for a Microsoft Entra token for `https://ai.azure.com`.
2. It sends the message to the Foundry project and names the agent.
3. Foundry streams the answer back as server-sent events.
4. If the agent asks for a function call, the browser runs it with the user's own delegated token and returns the result.

There is no server to host in this flow and no API key to store.

## 1. Get a token for Foundry

Declare the permission in `config/package-solution.json`:

```json
"webApiPermissionRequests": [
  {
    "resource": "Azure Machine Learning Services",
    "scope": "user_impersonation"
  }
]
```

An administrator approves it on the API access page of the SharePoint admin center. The web part then asks for a token:

```typescript
const provider = await this.context.aadTokenProviderFactory.getTokenProvider();
const token = await provider.getToken('https://ai.azure.com');
```

Two things can block you here:

- **The audience is `https://ai.azure.com`.** With a token for another resource, Foundry answers 401.
- **The permission may be reported as invalid** if the tenant has no Foundry project yet. Create the project first, then deploy the package again.

Each user also needs the **Foundry User** role on the Foundry resource or project. Microsoft [renamed it recently](https://learn.microsoft.com/en-us/azure/foundry/concepts/rbac-foundry), so you may still see "Azure AI User". Someone without that role can open the page but cannot chat.

## 2. Send the message and stream the answer

The agent is referenced by name, and the conversation lives in Foundry:

```typescript
const response = await fetch(
  `${projectEndpoint}/openai/responses?api-version=2025-11-15-preview`,
  {
    method: 'POST',
    headers: {
      Authorization: `Bearer ${token}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      conversation: conversationId,
      input: [{ type: 'message', role: 'user', content: message }],
      stream: true,
      agent: { name: 'hr-assistant', type: 'agent_reference' }
    }),
    signal: abortController.signal
  }
);
```

`projectEndpoint` looks like `https://<resource>.services.ai.azure.com/api/projects/<project>`. This API version is a preview, so keep it in one constant and expect to change it.

The browser's `EventSource` only sends GET requests, so read the body yourself. Network chunks do not follow line breaks. Keep the last incomplete line for the next read:

```typescript
const reader = response.body!.getReader();
const decoder = new TextDecoder();
let buffer = '';

while (true) {
  const { done, value } = await reader.read();
  if (done) break;

  buffer += decoder.decode(value, { stream: true });
  const lines = buffer.split(/\r?\n/);
  buffer = lines.pop() ?? '';

  for (const line of lines) {
    if (!line.startsWith('data:')) continue;
    const payload = line.slice(5).trim();
    if (!payload || payload === '[DONE]') continue;

    const event = JSON.parse(payload);
    if (event.type === 'response.output_text.delta') {
      appendText(event.delta);
    }
  }
}
```

Handle `error` and `response.failed` too. A stream can open with HTTP 200 and fail later.

## 3. Run function calls as the signed-in user

An agent can ask for a Microsoft Graph request instead of answering straight away. The web part gives its functions one simple contract:

```json
{ "request": { "path": "/me/drive/recent", "method": "GET" } }
```

The browser gets a Graph token for the user, runs the request and sends the result back with the same `call_id`:

```typescript
body: JSON.stringify({
  agent: { name: 'hr-assistant', type: 'agent_reference' },
  previous_response_id: responseId,
  input: [{
    type: 'function_call_output',
    call_id: call.call_id,
    output: JSON.stringify(result)
  }]
})
```

**Always return an output, even when you refuse or the request fails.** If a call stays unanswered, the next user message is rejected with a 400 error: "No tool output found for function call". Sending an error as the output closes the call, and the agent can explain the problem to the user.

Loop until the response contains no more function calls, because an agent often chains several.

## 4. Decide what the agent may do

Running as the user is a good start: the agent cannot read a file that the person cannot open. It is not enough on its own. The agent can still do whatever that person and the approved scopes allow, and a document it reads may contain instructions written by someone else.

Keep function calls **off** for each agent until you need them. When you turn them on, list what is allowed rather than what is blocked. `POST` also has effects, such as sending an email. For an agent that only looks things up, allow `GET` and nothing else:

```typescript
const allowedMethods = ['GET'];

if (!allowedMethods.includes(request.method.toUpperCase())) {
  return { error: `HTTP method ${request.method} is not allowed for this agent.` };
}
```

There is one more point to raise with your administrator. In the shared SPFx model, [grants are not isolated to the solution that requested them](https://learn.microsoft.com/en-us/sharepoint/dev/spfx/use-aadhttpclient). A Graph scope approved for your chat web part is available to other SPFx solutions in the tenant. Ask for the smallest set you can.

## When a backend is still the right choice

Keep a server when the agent must do things the user is not allowed to do, when you have to call a system with a secret, or when you need rules that nobody can change from the browser. Checks made in a web part guide the agent. They do not replace permissions on the server side.

For an agent that answers questions and works with the user's own content, the direct route leaves you with one package to deploy and no server to maintain.

## Try it

To see it running in your own tenant, follow our [step-by-step installation guide](https://nemoura.com/en/guides/install-foundry-agents-sharepoint-teams). It covers the Foundry project, the API approvals, the roles and Teams.

---

*Ayoub E. is a project manager at [Némoura](https://nemoura.com/en), a Microsoft 365 development and training studio in Nice, France.*
