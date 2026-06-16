# D365 JS Library Editor — Chrome Extension

Edit and publish JavaScript web resources attached to a Dynamics 365 form directly from your browser — no Power Apps, no solution exports, no context switching.

---

## What it does

When you open any D365 record, this extension:

1. **Detects** the active form and its ID via `Xrm.Page.ui.formSelector`
2. **Fetches** the form XML from the Dataverse `systemforms` endpoint to find attached JS libraries
3. **Loads** each web resource's JavaScript content via `webresourceset`
4. Presents a **dropdown** of all attached libraries
5. Opens the selected library in a **built-in code editor** with line numbers, Tab support, and a basic formatter
6. **Saves and publishes** changes via `PATCH /webresourceset` + `POST /PublishXml` in one click

---

## Permissions — why each one is needed

This extension requests the minimum required permissions to pass Chrome Web Store review.

| Permission | Why it's needed |
|---|---|
| `sidePanel` | Open the editor in a side panel |
| `activeTab` | Read the current tab's URL and inject the Xrm context reader |
| `scripting` | Execute a small function on the D365 page to read `Xrm.Page` form ID |
| `host_permissions: *.dynamics.com/*` | Make authenticated fetch calls to the Dataverse Web API using the browser session |

No `tabs`, no `cookies`, no `storage`, no `webRequest` — only what's essential.

---

## Installation

### Option A — Load unpacked (dev / team use)

1. Download or clone this repo
2. Open Chrome → `chrome://extensions/`
3. Enable **Developer mode** (top-right toggle)
4. Click **Load unpacked** → select the `d365-js-editor` folder
5. Pin the extension to your toolbar

### Option B — Chrome Web Store

_(Link once published)_

---

## Usage

1. Open any D365 record on a form that has JavaScript libraries attached
2. Click the **D365 JS Library Editor** toolbar icon
3. The side panel opens — the extension auto-detects the form
4. Select a library from the dropdown
5. Edit the code in the editor (Tab inserts 2 spaces, Ctrl+S saves)
6. Click **Save & Publish** — changes go live immediately

---

## Tips

- **Ctrl+S** while focused in the editor triggers Save & Publish
- **Format** button applies basic indentation cleanup (no external deps)
- **Revert** undoes all unsaved changes back to the last saved version
- **Managed** libraries are flagged — edits work but may be overwritten on solution import
- Click **Refresh** if you navigate to a different form or entity

---

## Authentication

All API calls use `credentials: 'include'` — your existing D365 browser session. No API keys, no OAuth flows, no separate login required.

---

## Architecture

```
d365-js-editor/
├── manifest.json          # MV3, minimal permissions
├── sidepanel.html         # Editor UI
├── icons/                 # Extension icons
└── src/
    ├── background.js      # Service worker — opens side panel on click
    └── sidepanel.js       # All logic: Xrm detection, API calls, editor
```

All code is self-contained — no remotely-hosted scripts, no CDN dependencies, no `eval()`.

---

## Limitations

- Requires **Unmanaged** web resources to save without solution context. Managed ones can be edited but may revert on next solution import.
- Very large web resources (>500 KB) may be slow to load into the textarea editor.
- The formatter is a basic indentation pass, not a full Prettier/ESLint run.

---

## Privacy

This extension does not collect, transmit, or store any data outside your own Dynamics 365 environment. All requests go directly from your browser to your org's Dataverse endpoint. See `privacy-policy.html` for full details.
