---
title: "Why I’d like WebMCP support in Microsoft 365 Copilot"
longTitle: ""
customField: ""
slug: "/i’d-webmcp-support-microsoft-365-copilot/"
description: "Discover how WebMCP could let Microsoft 365 Copilot use SharePoint solution actions, simplify authentication, and automate translations securely."
date: "2026-12-14T09:33:47.547Z"
lastmod: "2026-12-14T09:33:48.147Z"
preview: "/social/e6deca4d-96d4-40f7-96c1-ee542d822912.png"
draft: false
comments: true
tags:
  - "AI"
  - "Copilot"
  - "MCP"
  - "SharePoint"
  - "WebMCP"
  - "Microsoft 365"
  - "SharePoint Framework"
type: "post"
fmContentType: "post"
---

If you ask [Microsoft 365 Copilot](https://www.microsoft.com/microsoft-365/copilot) to turn your quarterly update into a SharePoint news post, you don’t need anything new. Writing content is what Copilot is good at, and a skill can take care of the template and the metadata.

It gets harder when the action lives inside a solution you installed on SharePoint. Take a translation app. You want a page translated into French, or a document folder with all its documents translated into German. The app already knows how to do that. It uses your translation service, your glossary, and the language setup of your site. Copilot can read the page, but it can’t press the app’s *Translate* button for you.

That’s what interests me about [WebMCP](https://webmachinelearning.github.io/webmcp/). It gives a web page a way to tell a compatible agent which tools it offers, what inputs they need, and what they do. Reading [Shopify Engineering’s take on WebMCP](https://shopify.engineering/webmcp) got me thinking about how much of the business logic we build on SharePoint already has a front end. For those solutions, I’d like the agent to start where the user starts: on the page, signed in, with the solution’s tools ready to use.

## Translating a page or a folder from a prompt

I tried this with PointFire Translator Express, a SharePoint app that translates modern pages and documents with your own Azure AI Translator. In the app, you pick a page or a folder, choose the target language, and start the translation. With WebMCP, the page exposes those same actions as tools, so I can tell the agent to translate this page into Dutch, or to translate everything in a document folder into French.

Here’s how that interaction works:

1. You open the SharePoint site and sign in as usual.
2. A SharePoint Framework extension on the page registers the translation tools through the proposed `document.modelContext` API. Each tool describes its inputs, like the page or folder, and the target language.
3. You ask the agent to translate the page or folder. It discovers the tools on the page and calls the one that fits. If it doesn’t know the language, it can ask you rather than guess.
4. The tool passes the inputs to the same function the app’s UI uses. The app starts the translation with its existing configuration and permissions.
5. You follow the progress in the app, and you review the translated drafts before anyone publishes them.

That last step is one reason I like the browser approach. The app shows its usual progress while the translation runs, and the translated pages show up where you expect them. WebMCP doesn’t update the UI for you, but calling the same application code gives you a natural place to do it. If a separate server starts the translation, the browser needs some way to learn about that change, even if it’s you hitting refresh.

In code, the tool is a thin wrapper around what your solution already does. Here’s a simplified version of a tool that translates the current page:

```typescript wrap
await document.modelContext.registerTool({
  name: "translatePage",
  description: "Translate the current SharePoint page to the target language",
  inputSchema: {
    type: "object",
    properties: {
      language: { type: "string", description: "Target language code, for example nl or fr" }
    },
    required: ["language"]
  },
  execute: async ({ language }) => {
    // The same function the Translate button in the UI calls
    const result = await translationService.translatePage(this.context.pageContext.listItem.id, language);
    return `Draft created at ${result.url}`;
  }
});
```

The `translationService` is your own code. The tool only adds a name, a description, and the inputs the agent needs to provide.

{{< blockquote type="tip" text="Register your tools in an SPFx application customizer. It loads on every page of the site, so the tools are available as soon as the page opens, without the user having to open a web part or panel first." >}}

I showed this demo on a [Microsoft 365 & Power Platform community (PnP)](https://pnp.github.io/) call a while ago:

{{< youtube A1FOT8UYRCg >}}

## Trying it yourself

Right now, WebMCP is behind a flag in Chrome and Microsoft Edge. To enable it:

1. Open `chrome://flags/#enable-webmcp-testing` in Chrome, or `edge://flags/#enable-webmcp-testing` in Edge.
2. Set *WebMCP for testing* to **Enabled**.
3. Relaunch the browser.

{{< blockquote type="info" text="If you don’t see the flag, check the WebMCP page in the [Chrome docs](https://developer.chrome.com/docs/ai/webmcp) or the [Edge docs](https://learn.microsoft.com/microsoft-edge/web-ai/webmcp) for the version you need. Edge supports it from version 159. Both browsers also offer an origin trial, so you can enable WebMCP on your site without asking users to set the flag." >}}

You can start with a prompt that asks the agent to discover the tools:

```text wrap
Which WebMCP tools are available on the SharePoint page at https://<your-sharepoint-site>? Describe what each tool does and which inputs it needs.
```

When you know which tools are available, you can ask the agent to use them:

```text wrap
Translate this page to Dutch and French. Leave the translations as drafts so I can review them before they get published.
```

Or, for a document folder:

```text wrap
Translate all documents in the "Contracts/2026" folder to German. Tell me the job ID when it has started.
```

The agent picks the `translatePage` or `translateFolder` tool, fills in the inputs from your prompt, and calls it. If it doesn’t know which language you mean, it asks.

{{< blockquote type="tip" text="For your users, you can create a skill that could ask the user for the site, and then use that input to discover and interact with the WebMCP tools on the page." >}}

## What happens to the authentication dance?

You could expose the same actions through a remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server. If users should only be able to translate content they already have access to, I’d choose delegated access: the server acts on behalf of the signed-in user.

Consider an implementation using [Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/) and [Microsoft Graph](https://learn.microsoft.com/en-us/graph/overview). You need to host the MCP server, configure the client and server identities, and expose an API scope the client can request. The client uses [OAuth authorization code flow with PKCE](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-auth-code-flow) to get a token for the server. The server validates that token, then uses the [on-behalf-of flow](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-on-behalf-of-flow) to obtain a different token for Graph. Someone owns the consent configuration, sign-in failures, and server maintenance. That’s one architecture, rather than a requirement of MCP itself.

For the translation app, the user has already signed in, and the page can already start a translation. The WebMCP tool calls that function without giving the agent a SharePoint access token or introducing a server to exchange one. SharePoint still checks the user’s permissions. If the existing solution calls Graph or its own API, its existing permission and consent requirements still apply.

{{< blockquote type="note" text="In case they use Claude Desktop for instance. You can let it use a browser instance or the in-app browser to interact with the page. The user signs in and once that is done, the agent can perform actions on the page as if it were the user. Next time, the agent can continue interacting without requiring the user to sign in again (if the session is still valid)." >}}

For a company maintaining SharePoint solutions, that changes the cost of a small request. When you add an option to the translation dialog, you still need to update the tool’s inputs, but the UI and the tool share the same code and validation. There’s no second service to deploy for that change.

## What I’d want Copilot to do on the page

The capability I’m missing is discovery of *my solution’s actions*. Today, Copilot in SharePoint can find and read content, but it can’t interact with what’s on the page. Another agent with a browser can open the page and call its WebMCP tools. I’d like Copilot to do the same.

I’d like to open Copilot on a site and ask, “What can I do on this page?” On a news page, it could offer to translate it into the languages of the site. In a document library, it could offer to translate the selected folder. A reusable skill could check each morning which pages don’t have a translation yet. Those are examples of the integration I’d like to see, not claims about what Copilot supports today.

{{< blockquote type="note" text="WebMCP is a community proposal. Check the current API and support in the browser and agent you intend to use. An agent being able to open a browser doesn’t by itself mean it can discover WebMCP tools." >}}

## Reusing your Entra ID secured APIs

Many SharePoint solutions don’t do all their work in the browser. The translation app, for instance, sends the content to a backend that talks to the translation service. When you build those backends yourself, you usually secure them with Entra ID, and your SPFx solution already knows how to call them.

SPFx does the heavy lifting for you. You request the permission to your API in the `webApiPermissionRequests` of the `package-solution.json` file, an admin approves it once on the API access page, and from then on the [`AadHttpClient`](https://learn.microsoft.com/en-us/sharepoint/dev/spfx/use-aadhttpclient) gets a token for the signed-in user and calls your API.

A WebMCP tool can use that same client. Here’s a simplified example of a tool that starts the translation of a folder:

```typescript wrap
const client = await this.context.aadHttpClientFactory.getClient("api://translator-api");

await document.modelContext.registerTool({
  name: "translateFolder",
  description: "Translate all documents in a folder to the target language",
  inputSchema: {
    type: "object",
    properties: {
      folderUrl: { type: "string", description: "Server-relative URL of the folder" },
      language: { type: "string", description: "Target language code, for example fr or de" }
    },
    required: ["folderUrl", "language"]
  },
  execute: async ({ folderUrl, language }) => {
    const response = await client.post(
      "https://translator-api.contoso.com/api/translate/folder",
      AadHttpClient.configurations.v1,
      { body: JSON.stringify({ folderUrl, language }) }
    );
    const job = await response.json();
    return `Translation job ${job.id} started`;
  }
});
```

The API doesn’t know or care that an agent started the request. It receives the same token it gets when the user clicks the button in the UI, and it checks the same permissions.

To make the same API available through a remote MCP server, you’d need everything from the authentication dance above. An MCP server in front of your API, an app registration for the MCP client, OAuth metadata so the AI tool knows where to sign in, and an on-behalf-of flow so the MCP server can call your API as the user. With WebMCP, your API stays as it is. You add a tool to the SPFx solution you already deploy, and the agent uses your APIs with the permissions your admin already approved.
