<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/stamp-dark.png">
    <img src="assets/stamp-light.png" width="900" alt="Chapar">
  </picture>
</h1>

<p align="center"><b>The private API client that also tests, load-tests and explains your API.</b><br>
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

## How Chapar compares

Every feature of Chapar, side by side.

|  | **Chapar** | **Postman** | **Insomnia** | **HTTPie Desktop** | **Swagger UI / Editor** |
| --- | :---: | :---: | :---: | :---: | :---: |
| **Getting started** |  |  |  |  |  |
| Full use without an account | ✅ | ⚠️ lightweight client only | ⚠️ Scratch Pad only | ✅ | ✅ |
| Your data stays on your computer by default | ✅ | ⚠️ local Git folders, after sign-in | ⚠️ depends on the storage you pick | ⚠️ synced when signed in | ✅ |
| App for Windows, macOS and Linux | ✅ | ✅ | ✅ | ✅ | ⚠️ in the browser |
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
| Code snippets | ✅ cURL, fetch, axios, Python, Go… | ✅ | ✅ | ✅ | ⚠️ cURL |
| **Reading responses** |  |  |  |  |  |
| Pretty, tree, raw and preview (HTML, images, PDF) | ✅ | ✅ | ✅ | ✅ | ⚠️ |
| Table and chart of a JSON response | ✅ no code | ⚠️ Visualizer, in code | ⚠️ JSONPath filter | — | — |
| Timing of each phase, p50 / p95 | ✅ | ✅ | ✅ timeline | — | — |
| Compare two requests side by side | ✅ as sent or as written | — | — | — | — |
| Search across requests, history and commands | ✅ | ✅ | ⚠️ filter | ⚠️ | — |
| **Testing** |  |  |  |  |  |
| Tests | ✅ by clicking, no code | ✅ JavaScript | ✅ JavaScript | — | — |
| Pass a value from one response to the next request | ✅ by clicking | ✅ scripts | ✅ | — | — |
| Check a body against a JSON Schema | ✅ says where it breaks | ⚠️ in JavaScript | ⚠️ in scripts | — | — |
| Run a whole collection | ✅ | ✅ | ✅ | — | — |
| Run with a CSV / JSON data file | ✅ | ✅ | ✅ | — | — |
| Reports of each run (HTML, JSON, JUnit) | ✅ in the app | ✅ with its CLI | ⚠️ CLI text and JSON | — | — |
| **Load tests** (many users at once) | ✅ 5 patterns, pass/fail rules, live charts | ✅ virtual users, live metrics | — | — | — |
| Visual flow of chained requests | ✅ with a network simulation | ✅ Flows | — | — | — |
| **Knowing your API** |  |  |  |  |  |
| A field's type and allowed values, offered and checked as you type | ✅ | — | — | — | — |
| An editor that explains a field when you point at it | ✅ | — | — | — | ⚠️ in the spec |
| Types / models from a response or a body | ✅ 13 languages | — | — | — | — |
| Mock server | ✅ local | ✅ cloud | ✅ | — | — |
| AI assistant | ✅ your key, a local model, a chat app or your company's models; secrets hidden first | ✅ Postman AI (credits) | ⚠️ some tasks | ✅ requests from plain language | — |
| OpenAPI design and publishing | ⚠️ import, Markdown docs | ✅ | ✅ | — | ✅ its focus |
| **Working together** |  |  |  |  |  |
| Sync between your computers | ✅ encrypted, on your GitHub, WebDAV, S3 or a folder | ✅ Postman cloud | ✅ its cloud or Git | ✅ its cloud | — |
| A team server on your own machines | ✅ Chapar Server: spaces, roles, team secrets, policies | ⚠️ Private Cloud, run by Postman | — | — | — |
| **Moving in and out** |  |  |  |  |  |
| Imports Postman, Insomnia, OpenAPI, HAR, cURL | ✅ all | ⚠️ most | ⚠️ most | ⚠️ some | ⚠️ OpenAPI only |
| Imports HTTPie Desktop exports | ✅ | — | — | ✅ | — |
| Exports a Postman collection and Markdown docs | ✅ | ✅ | ⚠️ its format, HAR | ⚠️ its format | — |
| Backups you can restore | ✅ everything in one file | ⚠️ export your data | ⚠️ export | ⚠️ export | — |
| **Everyday** |  |  |  |  |  |
| Light / dark, color palettes, fonts, a macOS look | ✅ | ⚠️ light / dark | ✅ themes | ⚠️ light / dark | — |
| Command palette, right-click menus, keyboard in the sidebar | ✅ | ✅ | ✅ | ✅ | — |
| **Price** | **Free** | Free plan, paid teams | Free plan, paid teams | Free | Free, open source |

<sub>✅ yes · ⚠️ partly · — not offered or not found in its documentation. Checked against each product's public
documentation in November and December 2026 (last: December 25); products change, so see their sites for the latest.</sub>

**In short:** Postman for teams that live in a shared cloud workspace, Swagger for designing and publishing OpenAPI
specs, Insomnia for an open-source client with Git or cloud sync, HTTPie for the same tool in the terminal and on
the desktop. **Chapar** when you want everything on your machine, tests without code, load tests and flows built
in, 15 kinds of request, and an editor that knows what each field of your API may hold.

## Features

<table>
<tr>
<td width="52%"><img src="assets/kinds.png" alt="The 15 kinds of request"></td>
<td>

### Fifteen kinds of request
**For:** every API you meet, in one window with the same variables, tests and runs.

**How:** open the list at the left of the address: HTTP, GraphQL, SOAP, JSON-RPC, WebSocket, Socket.IO, SignalR, STOMP,
MQTT, Server-Sent Events, HTTP stream, Webhook, gRPC, gRPC-Web and MCP.

</td>
</tr>
<tr>
<td><img src="assets/graphql.png" alt="GraphQL schema"></td>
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
<td><img src="assets/mcp.png" alt="Tools of an MCP server"></td>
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
<tr>
<td><img src="assets/tests.png" alt="Tests"></td>
<td>

### Tests without code
**For:** knowing at once when an endpoint stops answering the way it should.

**How:** in **Tests**, pick what to check (status, a field, a header, the time) and how — _equals_, _is one of_,
_matches a JSON Schema_… or click **Suggest from response**. Results show on every send.

</td>
</tr>
<tr>
<td><img src="assets/field-rules.png" alt="Field type and allowed values"></td>
<td>

### A field's type and allowed values
**For:** the values your API's docs never list, like the kinds of `status`.

**How:** right-click a key (in the editor, Params, Headers or the JSON tree) and choose **Type and allowed values**.
Choose a type (list, number, date, email, UUID…), add values and what each means. Every field with that name offers them.

</td>
</tr>
<tr>
<td><img src="assets/editor-check.png" alt="Editor marks a wrong value"></td>
<td>

### An editor that checks and explains
**For:** catching a wrong value before you send it.

**How:** just type. A value that breaks its field's rules is underlined with the reason; hover a key to see its
values and meanings, hover `{{token}}` to see its value. `{{` suggests variables, `Ctrl/⌘ D` adds cursors,
`Shift Alt F` formats.

</td>
</tr>
<tr>
<td><img src="assets/load-test.png" alt="Load test"></td>
<td>

### Load tests
**For:** finding how much traffic an endpoint takes before it slows down or fails.

**How:** **Load test** on the left bar (or right-click a request or folder). Pick users, duration and a pattern —
constant, ramp-up, stress, spike or soak — and conditions like _p95 < 500 ms_. Watch it live; get Passed or Failed.

</td>
</tr>
<tr>
<td><img src="assets/runner.png" alt="Data-driven run"></td>
<td>

### Runs with a data file
**For:** the same requests with many inputs — users, ids, edge cases.

**How:** **Run a collection** → **Use a data file…** (CSV or JSON). Each row runs once, its columns become
`{{variables}}`; each result shows its row and why it failed.

</td>
</tr>
<tr>
<td><img src="assets/reports.png" alt="Run reports"></td>
<td>

### Reports
**For:** proof of a run for a teammate, or results for your CI.

**How:** every run is kept under **Reports**, with a pass trend. Open one, then **Export** as HTML, JSON or JUnit XML.

</td>
</tr>
<tr>
<td><img src="assets/flow.png" alt="Flows"></td>
<td>

### Flows
**For:** checking a whole journey — log in, take the token, list orders, check each one.

**How:** **Flows** → drag requests onto the canvas, wire them, add If, For each, Check or Log steps. Pick a value from
an earlier response with a click. **Run**, then click any step to see what it got back.

</td>
</tr>
<tr>
<td><img src="assets/flow-simulation.png" alt="Flow simulation over a network map"></td>
<td>

### Simulation over a network map
**For:** seeing, step by step, where each request travels and where it stops.

**How:** switch the flow to **Simulation**, draw your computer, firewall, gateway and services, then play it — at
your speed, with breakpoints.

</td>
</tr>
<tr>
<td><img src="assets/compare.png" alt="Compare two requests"></td>
<td>

### Compare two requests
**For:** "why does this one work and that one doesn't?"

**How:** right-click a request → **Compare with…**. Method, URL, query, headers, body and settings side by side,
as written or as sent.

</td>
</tr>
<tr>
<td><img src="assets/types.png" alt="Code and types"></td>
<td>

### Code in 9 languages, types in 13
**For:** the request in your own code, and models without typing them.

**How:** **Code** beside the request's tabs. On the left cURL, fetch, axios, Python, Kotlin, Java, Go…, then TypeScript,
Zod, JSON Schema, Kotlin, Python, Java, Spring Boot, Go, C#, Swift and PHP. Your fields' allowed values become real enums.

</td>
</tr>
<tr>
<td><img src="assets/table.png" alt="Table view"></td>
<td>

### Table and chart views
**For:** reading a long list at a glance.

**How:** the response's **Table** or **Chart** view, with a JSONPath filter; or Pretty, Tree, Raw, and previews of
HTML, images and PDF.

</td>
</tr>
<tr>
<td><img src="assets/mock-server.png" alt="Mock server"></td>
<td>

### Mock server
**For:** letting the front end work before the back end is ready.

**How:** save a response as an example, then start **Mock server** on the left bar. It answers on your computer.

</td>
</tr>
<tr>
<td><img src="assets/search.png" alt="Search everything"></td>
<td>

### Search everything
**For:** getting anywhere without the mouse.

**How:** `Ctrl/⌘ K` finds requests, history and actions; `Ctrl/⌘ /` lists every shortcut.

</td>
</tr>
</table>

### And also

| | For | How |
| --- | --- | --- |
| **Realtime** | Live APIs | WebSocket, Socket.IO, SignalR, SSE, HTTP streams, MQTT, STOMP and gRPC, with a live message log; an AI model's stream reads as one text |
| **Environments** | Switching between staging and production | Variables per environment, globals and `{{$uuid}}`-style values; secrets kept in your system keychain |
| **Auth** | Signing requests | Bearer, Basic, API key, OAuth 2.0 (in your browser, with PKCE), JWT, Digest, AWS, OAuth 1.0, Hawk — per request or once for the folder |
| **Network** | Testing on a bad connection | Simulated 4G / 3G / offline, proxies, custom CA, client certificates, HTTP/2 |
| **Ask AI** | Explaining an error or writing tests | Your own key, a local model, a chat app, or the models your company offers — secrets are hidden first |
| **Import / export** | Bringing your work in, sharing it | Drop a Postman, Insomnia, HTTPie, OpenAPI, HAR or cURL file; export Chapar, Collection v2.1, Markdown docs or code |
| **Sync** | The same collections on every computer | Optional: encrypted with your password on your GitHub, WebDAV, S3 or a folder; or your company's Chapar Server, with an account of your own beside it |
| **Updates** | The newest version | One click on Windows, macOS and Linux; nothing installs without it |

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
| Postman | Collection (v2.0 / v2.1) and environments, JSON |
| Insomnia | Data export (v4 JSON) or a v5 YAML collection |
| HTTPie Desktop | A request, a collection or a space, JSON |
| Swagger / OpenAPI | The spec, JSON or YAML (OpenAPI 3.x, Swagger 2.0) |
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
**Can my team share collections?** Through sync (a shared GitHub repo, WebDAV, S3, a folder or a Chapar Server), or
export a file.<br>
**How big a load can it make?** Up to 1,000 virtual users from your computer — enough to find slow endpoints and
limits early. For a full-scale benchmark, use a dedicated load generator near the server.<br>
**Found a problem or want a feature?** Open an [issue](https://github.com/MJavadSF/chapar-studio/issues).

</details>

<p align="center"><a href="https://github.com/MJavadSF/chapar-studio/releases/latest"><b>Download Chapar →</b></a></p>
