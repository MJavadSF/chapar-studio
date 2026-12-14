<p align="center"><img src="assets/icon.png" width="112" alt="Chapar"></p>

<h1 align="center">chapar://</h1>

<p align="center"><b>A fast, private API client for the desktop.</b><br>
Build requests, test them, load-test them, chain them into flows and share them — no account needed, no cloud
required.</p>

<p align="center">
  <a href="https://github.com/MJavadSF/chapar-studio/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/MJavadSF/chapar-studio?label=download&color=2f6fed"></a>
  <img alt="Windows, macOS, Linux" src="https://img.shields.io/badge/Windows%20%C2%B7%20macOS%20%C2%B7%20Linux-supported-444">
  <img alt="No account" src="https://img.shields.io/badge/account-not%20needed-2a9d6a">
</p>

<p align="center"><img src="assets/workspace-dark.png" width="880" alt="Chapar, dark theme"></p>

---

## Why Chapar

- **Yours, on your machine.** No sign-up, no workspace in someone else's cloud. Collections, environments and
  history are files on your computer; secrets are encrypted with your system keychain.
- **Fast to start, fast to use.** Open the app and send a request. Search everything with `Ctrl/⌘ K`, and every
  action has a shortcut.
- **Tests without scripts.** Write checks like _status is 200_, _`$.user.id` exists_ or _the body matches this
  JSON Schema_ by clicking — Chapar even suggests them from a response. Run them for every row of a CSV file, keep
  a report of each run, and export it for CI.
- **Load testing built in.** Put a request or a folder under many virtual users — constant, ramp-up, stress, spike
  or soak — and watch p95, errors and requests per second live, with pass/fail conditions.
- **Knows your API's values.** When the docs don't list what `eventType` can be, write it down once: every field
  with that name offers the values in a list, types use them, and tests can check them.
- **Brings your work with it.** Import from Postman, Insomnia, HTTPie Desktop, OpenAPI / Swagger, HAR or cURL in one
  drop — and choose which folder the requests go into.

## Features

| | |
| --- | --- |
| **Connections** | WebSocket, Socket.IO, Server-Sent Events, MQTT and gRPC (server reflection or .proto; unary and streaming) with a live message log |
| **Requests** | Every HTTP method; JSON (editor or tree builder), form, multipart, raw, XML, binary and GraphQL bodies; URL ⇄ params kept in sync with encode/decode and array styles; `{{variable}}` suggestions as you type; bulk edit |
| **Auth** | Bearer, Basic, API key, OAuth 2.0 (client credentials, password) — per request or inherited from the folder. Tokens and passwords stay hidden until you click the eye |
| **Environments** | Variables per environment, globals and dynamic values (`{{$uuid}}`, `{{$timestamp}}`, `{{$randomEmail}}` …); secret values encrypted with the system keychain |
| **Two engines** | **GAE** (got-api-engine: retries, per-phase timings) and **Fetch** — switch with one click |
| **Responses** | Pretty, Tree (JSON and XML), Raw, Table and Chart views; HTML, image, SVG and PDF previews; cookies and timing; clear error cards with a suggested fix; compare with the previous run |
| **Types** | Models from a response in TypeScript, Zod, JSON Schema, Kotlin, Python, Java, Spring Boot, Go, C#, Swift and PHP |
| **Ask AI** | Explain, debug or write tests for a request — secrets hidden first; in Claude, ChatGPT or Gemini, or with your own key or a local Ollama model |
| **Testing** | Declarative tests, suggested from a response — including _is one of_ and _matches a JSON Schema_ with exact error locations; extract values into variables; collection runner with **data files** (CSV or JSON, one run per row) and a **report** of every run (HTML, JSON, JUnit XML) |
| **Load tests** | Virtual users on this computer: constant, ramp-up, stress, spike and soak patterns; live requests/s, p50–p99, errors and status codes per second and per request; conditions such as _p95 < 500 ms_ and _errors < 1%_ that pass, fail or stop the test early |
| **Flows** | Build API flows on a canvas: requests, If / Switch / For each / Parallel / Wait, variables, checks and logs (pick a field of an earlier response with a click); Realtime runs or a step-by-step **Simulation** over a network map, with breakpoints |
| **Enums** | The values a field may take, per folder, found for you in responses; offered in query, headers, forms, the JSON tree and the body editor; used by types, tests and docs |
| **Compare** | Two requests side by side — as written or as sent — and any response with the previous run |
| **Mock server** | Serves the examples you saved, locally, so the front end can work before the back end is ready |
| **Network** | Simulated 4G / 3G / offline, cookie jar, system or custom proxy, custom CA, client certificates (mTLS), HTTP/2 |
| **Import** | Postman (collections and environments), Insomnia v4 / v5, HTTPie Desktop, OpenAPI 3 / Swagger 2 (JSON or YAML), HAR, cURL, Chapar |
| **Export** | Chapar, Collection v2.1, Markdown API docs; code for cURL, fetch, got-api-engine, axios, Python, OkHttp, RestTemplate, HTTPie and Go |
| **Sync (optional)** | End-to-end encrypted sync through your own GitHub repository, WebDAV, S3, a shared folder, or your company's Chapar Server with team spaces — or none at all |
| **Comfort** | History, console, find and replace in every editor, `Ctrl/⌘ /` for every shortcut, search in Settings, drag and drop, dark and light themes (plus an Islands beta), confirmation before anything is deleted, in-app updates |

<table>
  <tr>
    <td><img src="assets/load-test.png" alt="Load test"><br><sub><b>Load tests with live numbers and pass/fail conditions</b></sub></td>
    <td><img src="assets/reports.png" alt="Run reports"><br><sub><b>Data-driven runs and their reports</b></sub></td>
  </tr>
  <tr>
    <td><img src="assets/enums.png" alt="Enums"><br><sub><b>Enums: the values a field may take, found in responses</b></sub></td>
    <td><img src="assets/tests.png" alt="Tests without scripts"><br><sub><b>Tests without scripts</b></sub></td>
  </tr>
  <tr>
    <td><img src="assets/flow.png" alt="Flows"><br><sub><b>Flows: requests, logic and data on a canvas</b></sub></td>
    <td><img src="assets/mock-server.png" alt="Mock server"><br><sub><b>Local mock server</b></sub></td>
  </tr>
  <tr>
    <td><img src="assets/search.png" alt="Search everything"><br><sub><b>Search everything with Ctrl/⌘ K</b></sub></td>
    <td><img src="assets/chart.png" alt="Chart view"><br><sub><b>Table and chart views of a response</b></sub></td>
  </tr>
</table>

## Download

Get the newest version from **[Releases → Latest](https://github.com/MJavadSF/chapar-studio/releases/latest)**.

| System | File |
| --- | --- |
| Windows 10 / 11 (64-bit) | `Chapar-x.y.z-win-x64.exe` |
| macOS, Apple Silicon (M1 and later) | `Chapar-x.y.z-mac-arm64.dmg` |
| macOS, Intel | `Chapar-x.y.z-mac-x64.dmg` |
| Linux, any distribution | `Chapar-x.y.z-linux-x86_64.AppImage` |
| Linux, Debian / Ubuntu | `chapar_x.y.z_amd64.deb` |

## Install

<details open>
<summary><b>Windows</b></summary>

Run the installer and choose where to install. If SmartScreen shows a warning, click **More info → Run anyway**.

</details>

<details open>
<summary><b>macOS</b></summary>

Open the `.dmg` and drag **Chapar** to **Applications**. macOS asks once before the first launch:

1. Open Chapar; macOS says it cannot verify the app.
2. Open **System Settings → Privacy & Security**, scroll down and click **Open Anyway**.

Or in Terminal: `xattr -dr com.apple.quarantine /Applications/Chapar.app`

</details>

<details open>
<summary><b>Linux</b></summary>

- **AppImage:** `chmod +x Chapar-*.AppImage`, then run it.
- **Debian / Ubuntu:** `sudo apt install ./chapar_*.deb`

</details>

## Moving from another tool

Drag the exported file onto the Chapar window (or use **Import** in the sidebar). Chapar shows what it found and
lets you choose what to bring in.

| From | What to export |
| --- | --- |
| **Postman** | Collection (v2.0 or v2.1) and environments, as JSON |
| **Insomnia** | Data export (v4 JSON) or a v5 YAML collection |
| **HTTPie Desktop** | A request, a collection or a whole space, as JSON |
| **Swagger / OpenAPI** | The spec file, JSON or YAML (OpenAPI 3.x or Swagger 2.0) |
| **Browser DevTools** | Network tab → _Save all as HAR_ |
| **Terminal / docs** | Paste one or more cURL commands |

## Updates

Chapar checks this page for new versions and shows a notice in the app. On Windows and Linux it downloads only
what changed and installs when you restart; on macOS the notice opens the new download. Nothing is installed
without your click, and you can turn checking off in **Settings → About**.

## Privacy

- No account needed, no analytics.
- Your collections, environments and history stay on your computer. Sync is optional, and what it sends is
  encrypted with your password before it leaves your computer.
- Secret variables are encrypted with your system keychain.
- Apart from sync you turned on, the only network call Chapar makes on its own is the update check to GitHub — and
  you can turn it off.

## FAQ

**Is Chapar free?** Yes.

**Does it work offline?** Yes. Everything runs locally; you only need a network to reach the API you are testing.

**Can I share collections with my team?** Turn on sync through a shared GitHub repository, WebDAV, S3 or folder,
or use your company's Chapar Server with team spaces. Or export as a Chapar or Postman v2.1 file and share it however
you like. Markdown docs are one click away too.

**How big a load can it make?** Up to 1,000 virtual users from your computer — enough to find slow endpoints, error
spikes and limits early. For a full-scale benchmark, run a dedicated load generator near the server.

**Where do I report a problem or ask for a feature?** Open an
[issue](https://github.com/MJavadSF/chapar-studio/issues) in this repository.

## How Chapar compares

| | **Chapar** | **Postman** | **Insomnia** | **HTTPie Desktop** | **Swagger UI / Editor** |
| --- | :---: | :---: | :---: | :---: | :---: |
| What it is | Desktop API client | API platform | API client | API client (desktop, web, CLI) | OpenAPI docs and editor with a “try it out” console |
| Full use without an account | ✅ | ⚠️ lightweight client only | ⚠️ Scratch Pad only | ✅ | ✅ |
| Data stays on your machine by default | ✅ | ⚠️ local Git folders, after sign-in | ⚠️ depends on the storage you pick | ⚠️ synced when signed in | ✅ |
| Collections and environments | ✅ | ✅ | ✅ | ✅ | — |
| Tests | ✅ no code needed | ✅ JavaScript | ✅ JavaScript | — | — |
| Collection runner | ✅ | ✅ | ✅ | — | — |
| Visual flow of chained requests | ✅ | ✅ Flows | — | — | — |
| Mock server | ✅ local | ✅ cloud | ✅ | — | — |
| Simulated slow network (4G / 3G / offline) | ✅ | — | — | — | — |
| Imports HTTPie Desktop exports | ✅ | — | — | ✅ | — |
| Imports Postman, Insomnia, OpenAPI, HAR, cURL | ✅ all | ⚠️ most | ⚠️ most | ⚠️ some | ⚠️ OpenAPI only |
| Types / models from a response | ✅ 13 languages, incl. Spring Boot | — | — | — | — |
| AI assistant | ✅ your key, a local model or a chat app — secrets hidden first | ✅ Postman AI (50 credits a month free) | ⚠️ mock servers and commit messages | ✅ requests from plain language | — |
| OpenAPI design and documentation | ⚠️ import, Markdown docs | ✅ | ✅ | — | ✅ its focus |
| WebSocket, gRPC | ✅ | ✅ | ✅ | — | — |
| Socket.IO, Server-Sent Events, MQTT | ✅ | ⚠️ some | ⚠️ some | — | — |
| Price | Free | Free plan for one user, paid teams | Free plan, paid teams | Free | Free (open source) |

<sub>✅ yes · ⚠️ partly · — not offered or not its focus. Based on each product's public documentation as of
November 2026; products change, so check their sites for the latest.</sub>

**In short:** choose Postman for large teams that live in a shared cloud workspace, Swagger for designing and
publishing OpenAPI specs, Insomnia for an open-source client with Git or cloud sync, and HTTPie when you want the
same tool in the terminal and on the desktop. Choose **Chapar** when you want a quick, private client that keeps
everything on your machine and still does testing, chaining, mocks, network simulation and realtime connections —
plus types in 13 languages, a JSON tree builder, query encode/decode tools, error cards that explain what went
wrong, and AI help that never sends a secret you didn't choose to share.

<p align="center"><a href="https://github.com/MJavadSF/chapar-studio/releases/latest"><b>Download Chapar →</b></a></p>
