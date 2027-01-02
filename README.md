<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/stamp-dark.png">
    <img src="assets/stamp-light.png" width="900" alt="Chapar">
  </picture>
</h1>

<p align="center"><b>The private API client that lives beside your code:<br>send, test, mock, document and share every API you work with.</b><br>
Free · no account · Windows, macOS and Linux · your data stays on your computer</p>

<p align="center">
  <a href="https://github.com/MJavadSF/chapar-studio/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/MJavadSF/chapar-studio?label=download&color=2f6fed&style=for-the-badge"></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.png">
    <img src="assets/hero-light.png" width="900" alt="Chapar: a request, its JSON body and the response">
  </picture>
</p>

<p align="center">
  <a href="#send-anything">Send</a> ·
  <a href="#beside-your-code">Beside your code</a> ·
  <a href="#check-that-it-works">Test</a> ·
  <a href="#explain-it">Document</a> ·
  <a href="#work-together">Work together</a> ·
  <a href="#every-day">Every day</a> ·
  <a href="#how-chapar-compares">Compare</a> ·
  <a href="#download">Download</a>
</p>

## How Chapar compares

Every feature of Chapar, side by side.

|  | **Chapar** | **Postman** | **Insomnia** | **HTTPie Desktop** | **Swagger UI / Editor** |
| --- | :---: | :---: | :---: | :---: | :---: |
| **Getting started** |  |  |  |  |  |
| Full use without an account | ✅ | ⚠️ lightweight client only | ⚠️ Scratch Pad only | ✅ | ✅ |
| Your data stays on your computer by default | ✅ | ⚠️ local Git folders, after sign-in | ⚠️ depends on the storage you pick | ⚠️ synced when signed in | ✅ |
| App for Windows, macOS and Linux | ✅ | ✅ | ✅ | ✅ | ⚠️ in the browser |
| **Beside your code** |  |  |  |  |  |
| In your code editor | ✅ VS Code, Cursor, Windsurf, IntelliJ IDEs, Android Studio; the app adds it | ✅ VS Code and its relatives, after sign-in | — | — | ⚠️ with Swagger Studio |
| Collections as files in your Git repository | ✅ no account; says who changed what | ✅ after sign-in | ✅ Git Sync | — | ⚠️ the spec is a file |
| Conflicts settled in the app | ✅ field by field | ✅ in forks and pull requests | ✅ three-way merge | — | — |
| Writing OpenAPI and AsyncAPI | ✅ OpenAPI 2.0 to 3.2, AsyncAPI 2.0 to 3.1 | ✅ | ✅ OpenAPI | — | ✅ its focus |
| The collection follows the spec, and the spec the collection | ✅ by itself after a pull, with one-click undo | ✅ when you accept the change | ⚠️ makes a collection from it | — | — |
| Every answer checked against the spec | ✅ on each send and in runs | ⚠️ for collections linked to an API | — | — | — |
| A client library from your API | ✅ 9 languages | ✅ 9 languages | — | — | ✅ many languages |
| **Sending requests** |  |  |  |  |  |
| REST: JSON, XML, form, multipart, binary bodies | ✅ JSON and XML trees, NDJSON, MessagePack, gzip | ✅ | ✅ | ✅ | ⚠️ from a spec |
| GraphQL, with the server's schema | ✅ search it, use a query in one click | ✅ | ✅ | ✅ completion | — |
| SOAP from a WSDL | ✅ pick an operation, the envelope is written | ✅ import | ✅ import | — | — |
| JSON-RPC 2.0: batches, notifications | ✅ a form | ⚠️ as a JSON body | ⚠️ as a JSON body | ⚠️ as a JSON body | — |
| WebSocket, gRPC | ✅ | ✅ | ✅ | — | — |
| Socket.IO, Server-Sent Events, MQTT, STOMP | ✅ | ⚠️ some | ⚠️ some | — | — |
| SignalR hubs, gRPC-Web | ✅ | — | — | — | — |
| MCP servers (tools for AI assistants) | ✅ | ✅ | ✅ | — | — |
| Receive webhooks | ✅ on your computer, checks signatures | ✅ a public address, paid plans | — | — | — |
| Auth: Bearer, Basic, API key, OAuth 2.0 | ✅ per request or from the folder | ✅ | ✅ | ⚠️ no OAuth 2.0 | ✅ from the spec |
| Auth: Digest, AWS Signature, OAuth 1.0, Hawk, signed JWT | ✅ | ✅ and NTLM, Akamai, ASAP | ⚠️ and NTLM; no JWT signing found | — | — |
| Fetch every page of a list as one answer | ✅ no code | ⚠️ in scripts | ⚠️ in scripts | — | — |
| Repeat a request until the answer is ready | ✅ no code | ⚠️ in scripts | ⚠️ in scripts | — | — |
| Environments, globals, `{{$uuid}}`-style values | ✅ | ✅ | ✅ | ✅ | — |
| Secrets kept encrypted on your computer | ✅ system keychain | ✅ Local Vault | ✅ secret variables | ⚠️ masked | — |
| Turn repeated values into variables in one click | ✅ | — | — | — | — |
| Proxy, custom CA, client certificates, HTTP/2 | ✅ | ✅ | ✅ | — | — |
| Simulated slow network (4G / 3G / offline) | ✅ | — | — | — | — |
| Code snippets | ✅ 35 languages and libraries | ✅ | ✅ | ✅ | ⚠️ cURL |
| **Reading responses** |  |  |  |  |  |
| Pretty, tree, raw and preview (HTML, images, PDF) | ✅ | ✅ | ✅ | ✅ | ⚠️ |
| Table and chart of a JSON response | ✅ no code | ⚠️ Visualizer, in code | ⚠️ JSONPath filter | — | — |
| Timing of each phase, p50 / p95 | ✅ | ✅ | ✅ timeline | — | — |
| Compare two requests side by side | ✅ as sent or as written | — | — | — | — |
| Search across requests, history and commands | ✅ | ✅ | ⚠️ filter | ⚠️ | — |
| **Testing** |  |  |  |  |  |
| Tests | ✅ by clicking, or in JavaScript | ✅ JavaScript | ✅ JavaScript | — | — |
| Scripts before and after a request | ✅ with npm and JSR packages | ✅ with npm and JSR packages | ⚠️ with built-in libraries | — | — |
| Pass a value from one response to the next request | ✅ by clicking | ✅ scripts | ✅ | — | — |
| Check a body against a JSON Schema | ✅ says where it breaks | ⚠️ in JavaScript | ⚠️ in scripts | — | — |
| Run a whole collection | ✅ | ✅ | ✅ | — | — |
| Run with a CSV / JSON data file | ✅ | ✅ | ✅ | — | — |
| Run with rows from a database | ✅ MySQL, MariaDB, PostgreSQL, SQL Server, SQLite | ✅ paid plans | — | — | — |
| Reports of each run (HTML, JSON, JUnit) | ✅ in the app | ✅ with its CLI | ⚠️ CLI text and JSON | — | — |
| **Load tests** (many users at once) | ✅ 5 patterns, pass/fail rules, live charts | ✅ virtual users, live metrics | — | — | — |
| Visual flow of chained requests | ✅ with a network simulation | ✅ Flows | — | — | — |
| **Knowing your API** |  |  |  |  |  |
| A field's type and allowed values, offered and checked as you type | ✅ for a whole folder at once, in any body, query or header | ✅ per request, JSON bodies | — | — | ⚠️ from the spec |
| An editor that explains a field when you point at it | ✅ | ✅ | — | — | ⚠️ in the spec |
| Docs beside each request, written as in a word processor | ✅ fields, samples and responses filled in from the request | ✅ | ⚠️ Markdown notes | — | ⚠️ from the spec |
| Docs as a file: web page, PDF, Word, Markdown | ✅ secrets covered | ⚠️ a page it publishes | ⚠️ HTML, with a plugin | — | ⚠️ a web page |
| Types / models from a response or a body | ✅ 13 languages | ⚠️ inside a client library | — | — | ⚠️ inside a client library |
| Mock server | ✅ on your computer: saved examples, a spec, the real server or JavaScript | ✅ on your computer or in the cloud | ✅ cloud or self-hosted | — | — |
| AI assistant | ✅ does the work step by step, each with Undo; your key, a local model, a chat app or your company's models; secrets hidden first | ✅ Agent Mode (credits) | ⚠️ some tasks | ✅ requests from plain language | — |
| **Working together** |  |  |  |  |  |
| Sync between your computers | ✅ encrypted, on your GitHub, WebDAV, S3 or a folder | ✅ Postman cloud | ✅ its cloud or Git | ✅ its cloud | — |
| Comments on requests | ✅ | ✅ | — | — | — |
| Propose changes, review, merge | ✅ | ✅ forks and pull requests | ⚠️ with Git branches | — | — |
| A team server on your own machines | ✅ Chapar Server: spaces, roles, team secrets, policies | ⚠️ Private Cloud, run by Postman | — | — | — |
| **Moving in and out** |  |  |  |  |  |
| Imports Postman, Insomnia, OpenAPI, HAR, cURL | ✅ all | ⚠️ most | ⚠️ most | ⚠️ some | ⚠️ OpenAPI only |
| Imports HTTPie Desktop exports | ✅ | — | — | ✅ | — |
| Exports a Postman collection | ✅ | ✅ | ⚠️ its format, HAR | ⚠️ its format | — |
| Exports OpenAPI from your requests | ✅ 3.0, 3.1, 3.2 | ✅ | — | — | ✅ the spec itself |
| Backups you can restore | ✅ everything in one file | ⚠️ export your data | ⚠️ export | ⚠️ export | — |
| **Everyday** |  |  |  |  |  |
| Light / dark, color palettes, fonts, your own layout | ✅ seven palettes | ⚠️ light / dark | ✅ themes | ⚠️ light / dark | — |
| Command palette, right-click menus, keyboard in the sidebar | ✅ | ✅ | ✅ | ✅ | — |
| Tokens covered while you share your screen | ✅ everywhere, with one key | ⚠️ secret variables | ⚠️ secret variables | ⚠️ secret variables | — |
| **Price** | **Free** | Free plan, paid teams | Free plan, paid teams | Free | Free, open source |

<sub>✅ yes · ⚠️ partly · — not offered or not found in its documentation. Checked against each product's public
documentation between November 2026 and January 2, 2027; products change, so see their sites for the latest.</sub>

**In short:** Postman for teams that live in a shared cloud workspace, Swagger for designing and publishing OpenAPI
specs, Insomnia for an open-source client with Git or cloud sync, HTTPie for the same tool in the terminal and on
the desktop. **Chapar** when you want all of it on your own machine and next to your code: no account, 15 kinds of
request, tests by clicking, load tests and flows built in, and collections that travel with your repository.

## Send anything

Every kind of API in one window, with the same variables, tests and runs.

<table>
<tr>
<td width="52%"><img src="assets/kinds.png" alt="The list of the 15 kinds of request"></td>
<td>

### Fifteen kinds of request
**For:** every API you meet, without a second tool.

**How:** open the list at the left of the address: HTTP, GraphQL, SOAP, JSON-RPC, WebSocket, Socket.IO, SignalR, STOMP,
MQTT, Server-Sent Events, HTTP stream, Webhook, gRPC, gRPC-Web and MCP.

</td>
</tr>
<tr>
<td><img src="assets/graphql.png" alt="A GraphQL schema and an answer"></td>
<td>

### GraphQL that knows the server
**For:** writing a query without the docs open.

**How:** the **Schema** tab lists every query, mutation and subscription. **Use** writes it with its fields and variables;
the editor completes and checks as you type. SOAP does the same from a WSDL.

</td>
</tr>
<tr>
<td><img src="assets/pages.png" alt="Fetch all pages"></td>
<td>

### Every page, or until it is ready
**For:** a list spread over many pages, or a job that takes a while.

**How:** in the request's **Settings**, turn on **Fetch all pages** or **Repeat until**. When a server says there is a next
page, Chapar offers it under the answer.

</td>
</tr>
<tr>
<td><img src="assets/mcp.png" alt="The tools of an MCP server"></td>
<td>

### MCP servers
**For:** trying the tools an AI assistant would use, before it does.

**How:** choose **MCP**, give an address or a command, and connect. Pick a tool, fill its arguments, run it.

</td>
</tr>
<tr>
<td><img src="assets/webhook.png" alt="A webhook that arrived"></td>
<td>

### Webhooks
**For:** seeing what a service really sends you.

**How:** choose **Webhook** and press **Listen**. Each request shows with its headers, body and whether its signature is
valid; **Make a request from this** lets you send it again.

</td>
</tr>
</table>

## Beside your code

Requests live where your code lives: in the editor, in the repository, in step with the specification.

<table>
<tr>
<td width="52%"><img src="assets/vscode.png" alt="Chapar in the side bar of VS Code, with Send above the lines of code"></td>
<td>

### In your code editor
**For:** trying the endpoint you are writing, without leaving the file.

**How:** **Settings → IDE integration** finds VS Code, Cursor, Windsurf and their relatives on your computer; one click adds
Chapar, with nothing to download. Above each line that calls an address of yours: **Send with Chapar**, and how it
answered last time.

</td>
</tr>
<tr>
<td><img src="assets/intellij.png" alt="Chapar inside an IntelliJ IDE"></td>
<td>

### IntelliJ IDEs and Android Studio
**For:** the same light panel in IntelliJ IDEA, WebStorm, PhpStorm, PyCharm and the rest.

**How:** find a request, change what matters, send it, read the answer, or **Insert code** in the file's own language.
Android Studio has no browser inside, so there the panel opens in yours.

</td>
</tr>
<tr>
<td><img src="assets/git-pull.png" alt="What a pull brought, and who changed it"></td>
<td>

### Collections in your Git repository
**For:** a team whose requests change together with the code.

**How:** **Keep in a project folder…** in a collection's `⋯` menu writes it as readable files. Pull, and Chapar says who changed
which request and which field of it. Commit, pull and push from Chapar or your own terminal. Secrets are never written.

</td>
</tr>
<tr>
<td><img src="assets/git-conflict.png" alt="Two people changed one field: yours, theirs or before"></td>
<td>

### Conflicts by meaning
**For:** two people who changed the same request.

**How:** nothing to do for most of them: different requests, fields and headers merge by themselves. Only a real clash is
asked about, in plain words: yours, theirs, or what it was before.

</td>
</tr>
<tr>
<td><img src="assets/specification.png" alt="Writing an OpenAPI file with its outline"></td>
<td>

### OpenAPI and AsyncAPI
**For:** writing the contract, or following the one you have.

**How:** **Specifications** on the left bar. Write with suggestions, an outline and problems line by line, or connect a file of your
project: when a pull changes it, the collection follows, says what changed, and one click takes it back.

</td>
</tr>
<tr>
<td><img src="assets/contract.png" alt="An answer with three differences from the specification"></td>
<td>

### Is the answer what was promised?
**For:** finding out that the server and its specification disagree, before your users do.

**How:** just send. A mark beside the status says whether status, headers and every field fit the specification; the
**Specification** tab lists what doesn't. In a run it counts like a test.

</td>
</tr>
<tr>
<td><img src="assets/client-library.png" alt="A client library in Go"></td>
<td>

### A client library in your language
**For:** calling the API from your code without writing the plumbing.

**How:** **Make a client library…** in a collection's or a specification's menu, for TypeScript, Python, Java, Kotlin, C#, Go, PHP,
Ruby or Rust: a whole package with types, retries and a README, saved as a folder or a .zip.

</td>
</tr>
<tr>
<td><img src="assets/code.png" alt="The Code panel beside a request"></td>
<td>

### Code and types for a request
**For:** one call in your own code, or a model without typing it.

**How:** the **Code** panel on the right bar follows the open request in 35 languages and libraries. **Types** turns a body or an
answer into TypeScript, Zod, Kotlin, Java, Python, Go, C#, Swift, PHP and more; your fields' allowed values become real enums.

</td>
</tr>
</table>

## Check that it works

From one status code to a thousand users.

<table>
<tr>
<td width="52%"><img src="assets/tests.png" alt="Tests made by clicking"></td>
<td>

### Tests without code
**For:** knowing at once when an endpoint stops answering the way it should.

**How:** in **Tests**, pick what to check (status, a field, a header, the time) and how: _equals_, _is one of_,
_matches a JSON Schema_… or click **Suggest from response**. Copy a value, like a token, for the next request in the same place.

</td>
</tr>
<tr>
<td><img src="assets/scripts.png" alt="A script, its tests and a chart it drew"></td>
<td>

### Scripts, when clicking is not enough
**For:** signing a request, a check of your own, or an answer drawn your way.

**How:** **Scripts** run before sending and after the answer, for a request or a whole folder, closed off from your computer.
Packages come from npm and JSR; **Shared scripts** can be used by every request.

</td>
</tr>
<tr>
<td><img src="assets/test-data.png" alt="Rows picked from a database with SQL"></td>
<td>

### Test data from a database or a file
**For:** running with the customers and orders you really have.

**How:** **Test data** on the left bar: MySQL, MariaDB, PostgreSQL, SQL Server, SQLite, CSV or JSON, picked with SQL. Chapar only
ever reads from a database.

</td>
</tr>
<tr>
<td><img src="assets/runner.png" alt="A run with a data file"></td>
<td>

### Runs
**For:** the same requests with many inputs: users, ids, edge cases.

**How:** **Run a collection**, and give it a data file or test data. Each row runs once, its columns become `{{variables}}`, and
each result shows its row and why it failed.

</td>
</tr>
<tr>
<td><img src="assets/reports.png" alt="Reports of runs, with their trend"></td>
<td>

### Reports
**For:** proof of a run for a teammate, or results for your CI.

**How:** every run is kept under **Reports**, with its trend. Open one, then **Export** as HTML, JSON or JUnit XML.

</td>
</tr>
<tr>
<td><img src="assets/load-test.png" alt="A load test that passed"></td>
<td>

### Load tests
**For:** finding how much traffic an endpoint takes before it slows down or fails.

**How:** **Load test** on the left bar. Pick users, duration and a pattern (constant, ramp-up, stress, spike or soak) and
conditions like _p95 < 500 ms_. Watch it live; get Passed or Failed.

</td>
</tr>
<tr>
<td><img src="assets/mock-server.png" alt="Several services behind one address"></td>
<td>

### Mock server
**For:** working before the service exists, or seeing what happens when it fails.

**How:** **Mock server** on the left bar. Put several services behind one address, each answering from saved examples, a
specification, the real server or JavaScript that remembers. Add delays, failures and limits, and see every call.

</td>
</tr>
<tr>
<td><img src="assets/flow.png" alt="A flow of requests"></td>
<td>

### Flows
**For:** checking a whole journey: log in, take the token, list orders, check each one.

**How:** **Flows** → drag requests onto the canvas, wire them, add If, For each, Check or Log steps. Pick a value from
an earlier answer with a click. **Run**, then click any step to see what it got back.

</td>
</tr>
<tr>
<td><img src="assets/flow-simulation.png" alt="A flow played over a network map"></td>
<td>

### Simulation over a network map
**For:** seeing, step by step, where each request travels and where it stops.

**How:** switch the flow to **Simulation**, draw your computer, firewall, gateway and services, then play it at your speed, with
breakpoints.

</td>
</tr>
</table>

## Explain it

What a field means, written once and shown wherever it is needed.

<table>
<tr>
<td width="52%"><img src="assets/docs.png" alt="A collection's docs page"></td>
<td>

### Docs that write half of themselves
**For:** telling the next person what a service does, while you still have it open.

**How:** open **Docs** under a collection and write, as in a word processor. Type `/` to insert fields, code samples,
responses, allowed values or a Send button from your requests; they are never out of date. Have it in Word already?
**Open Word file**.

</td>
</tr>
<tr>
<td><img src="assets/docs-fields.png" alt="A request with its docs beside it"></td>
<td>

### Docs that help you send
**For:** filling in a request without asking around.

**How:** the **Docs** tab beside a response lists every field, when it is required and what it means. Click an allowed value
to put it in the body; when something required is missing, Chapar says so and adds it.

</td>
</tr>
<tr>
<td><img src="assets/docs-share.png" alt="Shared docs in a browser"></td>
<td>

### Docs to hand to anyone
**For:** a teammate, a client or a partner who doesn't have Chapar.

**How:** **Share** saves a web page, PDF, Word or Markdown file. The web page works without the internet, and its
**Open in Chapar** button gives them the requests too. Tokens and passwords are covered.

</td>
</tr>
<tr>
<td><img src="assets/field-rules.png" alt="A field's type and allowed values"></td>
<td>

### A field's type and allowed values
**For:** the values an API's docs never list, like the kinds of `status`.

**How:** right-click a key and choose **Type and allowed values…**, add the values and what each means, or let Chapar find them in
your answers. Every field with that name in the folder knows them.

</td>
</tr>
<tr>
<td><img src="assets/field-suggest.png" alt="The editor offers the allowed values"></td>
<td>

### An editor that knows your API
**For:** choosing the right value, and catching a wrong one before you send it.

**How:** just type. Values are offered with their meanings, and one that breaks its field's rules is underlined with the reason.
Hover a key or a `{{variable}}` to see what it is.

</td>
</tr>
</table>

## Work together

With an assistant, and with your team.

<table>
<tr>
<td width="52%"><img src="assets/ai.png" alt="The AI panel beside a request"></td>
<td>

### AI that does the work
**For:** sending, fixing and testing by asking for it.

**How:** the **AI** panel on the right bar reads your collections, sends requests, writes tests, docs and mocks, and shows each step
with its own **Undo**; it asks before anything that matters. Use your own key, a model on your computer, a chat app, or
your company's models. Secrets are hidden first.

</td>
</tr>
<tr>
<td><img src="assets/comments.png" alt="A comment beside a request"></td>
<td>

### Comments
**For:** a question about a request, kept with the request.

**How:** the **Comments** tab beside a response, or on a folder. Replies stay under it until someone marks it settled.

</td>
</tr>
<tr>
<td><img src="assets/proposal.png" alt="Proposed changes, approved"></td>
<td>

### Propose, review, merge
**For:** changing a shared collection without surprising anyone.

**How:** **Make a copy to work on** in its `⋯` menu. Change what you like, **Propose these changes…**, and let others look, comment and
approve. Chapar merges by meaning, and brings the original's own changes to your copy.

</td>
</tr>
</table>

## Every day

Small things you will use the most.

<table>
<tr>
<td width="52%"><img src="assets/table.png" alt="The same answer as a table and as a chart"></td>
<td>

### Table and chart views
**For:** reading a long list at a glance.

**How:** the response's **Table** or **Chart** view, with a JSONPath filter; or Pretty, Tree, Raw, and previews of
HTML, images and PDF.

</td>
</tr>
<tr>
<td><img src="assets/compare.png" alt="Two requests side by side"></td>
<td>

### Compare two requests
**For:** "why does this one work and that one doesn't?"

**How:** right-click a request → **Compare with…**. Method, URL, query, headers, body and settings side by side,
as written or as sent.

</td>
</tr>
<tr>
<td><img src="assets/search.png" alt="Search everything"></td>
<td>

### Search everything
**For:** getting anywhere without the mouse.

**How:** `Ctrl/⌘ K` finds requests, docs, history and actions; `Ctrl/⌘ /` lists every shortcut and lets you change them.

</td>
</tr>
<tr>
<td><img src="assets/presentation.png" alt="A password and a token, covered"></td>
<td>

### Presentation mode
**For:** sharing your screen, not your tokens.

**How:** `Ctrl/⌘ Shift P` covers tokens, passwords and keys everywhere: fields, responses, headers, the console and code.
Sending and copying work as always.

</td>
</tr>
<tr>
<td><img src="assets/lock.png" alt="Chapar, locked"></td>
<td>

### Screen lock
**For:** stepping away without closing anything.

**How:** `Ctrl/⌘ L`, or by itself after some minutes. It opens with a password, or with Touch ID, Windows Hello or your
fingerprint reader. What runs goes on behind it.

</td>
</tr>
<tr>
<td><img src="assets/looks.png" alt="Six of the looks, light and dark"></td>
<td>

### Your colors, your layout
**For:** a window you look at all day.

**How:** **Settings → Appearance**: seven palettes, light, dark or with your system, corners, density and fonts. Drag panels where you
want them, and hide the tools you don't use. It all syncs.

</td>
</tr>
<tr>
<td><img src="assets/editor.png" alt="Settings of the editor"></td>
<td>

### An editor with your habits
**For:** code that looks and types the way you are used to.

**How:** **Settings → Editor**: font, size, line spacing, folding, guides, the cursor, what Tab does, and JSON tidied as you paste it.
The sample at the top shows each choice at once.

</td>
</tr>
</table>

## And also

| | For | How |
| --- | --- | --- |
| **Realtime** | Live APIs | WebSocket, Socket.IO, SignalR, SSE, HTTP streams, MQTT, STOMP and gRPC, with a live message log; an AI model's stream reads as one text |
| **Folders** | Large collections | Folders inside folders, as deep as you like; sign-in, headers, variables, field rules and scripts come from the folders above |
| **Environments** | Switching between staging and production | Variables per environment, globals and `{{$uuid}}`-style values; secrets kept in your system keychain or read from your password manager |
| **Auth** | Signing requests | Bearer, Basic, API key, OAuth 2.0 (in your browser, with PKCE), JWT, Digest, AWS, OAuth 1.0, Hawk; per request or once for the folder |
| **Tabs** | Many requests at once | Pin the ones you always need; group the rest by hand or by collection, with a name and a color |
| **Sample collection** | Looking around first | A small shop that answers on your computer, with docs, tests and values passed along |
| **Network** | Testing on a bad connection | Simulated 4G / 3G / offline, proxies, custom CA, client certificates, HTTP/2 |
| **Import / export** | Bringing your work in, sharing it | Drop a file or a whole folder; export one request or whole collections as Chapar, Collection v2.1 or OpenAPI, or share them as docs |
| **Sync** | The same work on every computer | Optional: encrypted with your password on your GitHub, WebDAV, S3 or a folder; or your company's Chapar Server, with an account of your own beside it. You choose what goes along |
| **Updates** | Staying current | One click on Windows, macOS and Linux; nothing installs without it |

## Download

<table>
<tr><td><b>Windows</b> 10 / 11</td><td><code>Chapar-x.y.z-win-x64.exe</code></td></tr>
<tr><td><b>macOS</b> Apple Silicon</td><td><code>Chapar-x.y.z-mac-arm64.dmg</code></td></tr>
<tr><td><b>macOS</b> Intel</td><td><code>Chapar-x.y.z-mac-x64.dmg</code></td></tr>
<tr><td><b>Linux</b> any distribution</td><td><code>Chapar-x.y.z-linux-x86_64.AppImage</code></td></tr>
<tr><td><b>Linux</b> Debian / Ubuntu</td><td><code>chapar_x.y.z_amd64.deb</code></td></tr>
</table>

From **[Releases → Latest](https://github.com/MJavadSF/chapar-studio/releases/latest)**. Chapar tells you when a
new version is out; nothing installs without your click.

<details>
<summary><b>Install notes</b></summary>

- **Windows:** if SmartScreen warns, click **More info → Run anyway**.
- **macOS:** drag Chapar to Applications. The first time, macOS can't verify it: open **System Settings → Privacy &
  Security** and click **Open Anyway** (or run `xattr -dr com.apple.quarantine /Applications/Chapar.app`).
- **Linux:** `chmod +x Chapar-*.AppImage` and run it, or `sudo apt install ./chapar_*.deb`.

</details>

<details>
<summary><b>Moving from another tool</b></summary>

Drop the exported file on the Chapar window (or **Import** in the sidebar); Chapar shows what it found and lets you
choose what comes in.

| From | Export |
| --- | --- |
| Postman | Collection (v2.0 / v2.1) and environments, JSON; or a folder with a file for each request |
| Insomnia | Data export (v4 JSON) or a v5 YAML collection |
| HTTPie Desktop | A request, a collection or a space, JSON |
| Swagger / OpenAPI | The spec, JSON or YAML (2.0 to 3.2), in one file or many, or the address of its docs page |
| AsyncAPI | The spec, JSON or YAML (2.0 to 3.1) |
| Browser DevTools | Network → _Save all as HAR_ |
| Terminal / docs | One or more cURL commands, pasted |

</details>

<details>
<summary><b>Privacy</b></summary>

No account, no analytics. Collections, environments and history stay on your computer; secrets are encrypted with
your system keychain. Sync is optional and encrypted with your password before anything leaves your computer. Apart
from sync you turn on, the only call Chapar makes by itself is the update check, which you can turn off.

</details>

<details>
<summary><b>FAQ</b></summary>

**Is it free?** Yes.<br>
**Does it work offline?** Yes; you only need a network to reach the API you're testing.<br>
**Can my team share collections?** As files in your project's Git repository, through sync (a shared GitHub repo, WebDAV,
S3, a folder or a Chapar Server), or as an exported file.<br>
**Does the editor panel send my secrets anywhere?** No. It sends through the app on your computer, which uses your
secrets and never shows them to the editor.<br>
**How big a load can it make?** Up to 1,000 virtual users from your computer — enough to find slow endpoints and
limits early. For a full-scale benchmark, use a dedicated load generator near the server.<br>
**Found a problem or want a feature?** Open an [issue](https://github.com/MJavadSF/chapar-studio/issues).

</details>

<p align="center"><a href="https://github.com/MJavadSF/chapar-studio/releases/latest"><b>Download Chapar →</b></a></p>
