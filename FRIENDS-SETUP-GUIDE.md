# MenuSnap -- Friend's Computer Setup Guide

**Project:** MenuSnap -- COM682 Coursework 2  
**Purpose:** Instructions for downloading, setting up and running MenuSnap on another Windows computer.

## 1. What the project needs

MenuSnap is a static HTML, CSS and JavaScript frontend connected to an existing Azure backend.

Install these tools on the friend's computer:

- **Node.js 22 or newer** (npm is included with Node.js).
- **Python 3**.
- A modern browser such as Chrome or Edge.
- An internet connection for Azure mode.

There is no local database server or local API server to install. The backend is provided by the existing Azure Logic Apps, Blob Storage and Cosmos DB resources.

Official downloads:

- Node.js: https://nodejs.org/
- Python: https://www.python.org/downloads/

After installation, close and reopen PowerShell or Command Prompt.

Check the installations:

```powershell
node --version
npm --version
py -3 --version
```

Node must be version 22 or newer. If `py -3` is not recognised, install Python 3 and enable the Python Launcher during installation.

## 2. Get the project files

### Option A -- Download from GitHub

1. Open the MenuSnap repository: https://github.com/hamzajutt3/MenuSnap
2. Click **Code**.
3. Select **Download ZIP**.
4. Extract the ZIP file.
5. Open the extracted project folder.
6. Open the **Part 2** folder. This is the application workspace.

### Option B -- Use the supplied source ZIP

1. Obtain `MenuSnap-Source.zip` from the project owner.
2. Extract it.
3. Open the extracted `MenuSnap` folder.
4. Open **Part 2**.

> Do not run commands from the outer download folder. Run them from the `Part 2` folder, where `package.json` is located.

## 3. Start MenuSnap in local mock mode (recommended first test)

A fresh setup uses **mock mode**. It displays sample photos and lets the friend try browsing, searching, filtering, uploading, editing and deleting locally. Mock changes are temporary and reset after a page reload. They are not saved to Azure.

1. Open the `Part 2` folder in File Explorer.
2. Click the address bar, type `powershell`, and press Enter. This opens PowerShell in that folder.
3. Run:

```powershell
npm.cmd run setup
```

This prepares the local configuration. It does not create or change Azure resources.

4. Start the local website using Python:

```powershell
py -3 -m http.server 5173 --bind 127.0.0.1 --directory frontend
```

5. Keep the terminal open.
6. Open this address in Chrome or Edge:

```text
http://127.0.0.1:5173
```

7. The MenuSnap website should appear with sample photos.

To stop the local website, return to PowerShell and press **Ctrl + C**.

**Important:** Do not double-click `index.html`. The application must be served over HTTP for its JavaScript modules and configuration to work.

### Alternative start command

On a computer where the `python3` command is available, the project can also be started from `Part 2` with:

```bash
npm run dev
```

Then open `http://127.0.0.1:5173`.

On Windows, use the PowerShell method above if `python3` is not recognised or PowerShell blocks `npm.ps1`. Using `npm.cmd` avoids the common PowerShell script-policy error without changing Windows security settings.

## 4. Connect the local website to the real Azure backend (optional)

Use this section only if the project owner has authorised the friend to use the existing Azure backend and has privately supplied the five current Logic App callback URLs.

**Do not guess, copy from an old screenshot, or publicly share callback URLs.** They contain signed query parameters. Do not put them in GitHub, screenshots, chat messages, or a shared ZIP.

1. From `Part 2`, run the setup command once:

```powershell
npm.cmd run setup
```

2. Open this file in VS Code or Notepad:

```text
Part 2\frontend\public\config.json
```

3. Change the configuration to Azure mode using this structure. Replace every placeholder with the complete current URL supplied by the authorised project owner:

```json
{
  "mode": "azure",
  "restaurantId": "rest-demo",
  "azure": {
    "endpoints": {
      "upload": "PASTE_FULL_POST_CALLBACK_URL",
      "list": "PASTE_FULL_GET_LIST_CALLBACK_URL",
      "detail": "PASTE_FULL_GET_ONE_CALLBACK_URL",
      "update": "PASTE_FULL_PUT_CALLBACK_URL",
      "delete": "PASTE_FULL_DELETE_CALLBACK_URL"
    }
  }
}
```

4. Save the file.
5. Start the local server using the command in Section 3.
6. Open or refresh `http://127.0.0.1:5173`.

The five endpoints correspond to these existing workflows:

| Configuration field | Azure Logic App | HTTP method |
|---|---|---|
| `upload` | `menusnap-iups` | POST |
| `list` | `menusnap-rai` | GET |
| `detail` | `menusnap-rsi` | GET |
| `update` | `menusnap-uai` | PUT |
| `delete` | `menusnap-dai` | DELETE |

Keep each complete callback URL, including its original signed query parameters. Do not add `restaurantId` or `id` test parameters to the stored URLs; the application adds those when needed.

**Security warning:** `config.json` is browser-readable. This coursework prototype uses shared callback URLs and does not provide full staff authentication. Do not use real customer data or treat this setup as a production-secure service. Never put Azure Storage account keys or Cosmos DB keys in frontend configuration.

### Optional separate demonstration gallery

To select a different restaurant context, use a URL such as:

```text
http://127.0.0.1:5173/?restaurant=hamza-demo
```

This only selects a gallery context; it is not a login or security boundary. In Azure mode, a restaurant with no records can correctly show an empty gallery.

## 5. Test the application

For a safe test, use a disposable photo that belongs to the friend.

1. Open the gallery and browse the photos.
2. Try searching for a dish.
3. Try filtering by category.
4. Open the Staff demo.
5. Upload a non-empty JPEG or PNG image smaller than 8 MiB.
6. Enter the dish name, category, caption and tags.
7. Confirm that the new photo appears.
8. Edit the test photo's details.
9. In Azure mode, refresh the page and confirm that the edit remains saved.
10. Delete only the test photo created for this test.

**Mock mode:** Changes are temporary and reset after reload.  
**Azure mode:** Changes are sent to the existing Azure services and can affect shared live data. Only use a test record and delete only the record you created.

## 6. Run project checks (optional)

Open a terminal in `Part 2` and run:

```powershell
npm.cmd run check
npm.cmd test
```

These commands check the project source and run its unit tests. They do not deploy the website or change Azure resources.

The project also includes an optional browser test:

```powershell
npm.cmd run test:browser
```

Run it only if the required browser-test environment is available.

## 7. Troubleshooting

| Problem | What to do |
|---|---|
| `npm` is not recognised | Reinstall Node.js, reopen the terminal, and try `npm.cmd`. |
| `python3` is not recognised | On Windows, use `py -3` as shown in the local start instructions. |
| `py` is not recognised | Install Python 3 and enable the Python Launcher. |
| `package.json` cannot be found | Check that the terminal is inside the `Part 2` folder. |
| Website does not open | Confirm the server is still running and use `http://127.0.0.1:5173`. |
| Port 5173 is already in use | Stop the other server with Ctrl+C. Alternatively use port 5174: `py -3 -m http.server 5174 --bind 127.0.0.1 --directory frontend`, then open `http://127.0.0.1:5174`. |
| Sample photos appear | The project is in mock mode. This is expected for a fresh local setup. |
| Changes disappear after refresh | Mock-mode changes are temporary. Configure Azure mode only if authorised callback URLs are available. |
| Azure request returns 401 or 403 | The callback may be expired, incorrect or incomplete. Ask the authorised project owner for the current URL. Do not post the signed URL publicly. |
| Azure gallery is empty | Check the selected `restaurantId`. An empty gallery may be valid. |
| Upload is rejected | Use a real, non-empty JPEG or PNG smaller than 8 MiB and complete the required fields. |
| Page is blank | Confirm that the site is opened through the local HTTP address, not by double-clicking `index.html`. |

## 8. Important notes

- Running MenuSnap locally does **not** run Azure Logic Apps on the friend's computer. In Azure mode, the local frontend calls the existing deployed Logic Apps over the internet.
- Do not recreate the Azure resource group, Storage account, Cosmos DB account, database, container or Logic Apps as part of ordinary local setup.
- Do not run backend workflow deployment or Cloud Shell update scripts just to start the website.
- Do not overwrite an existing `frontend/public/config.json` without checking whether it already contains a working configuration.
- Do not share private callback URLs, Azure connection strings, account keys or credentials.
- The GitHub Actions pipeline deploys the frontend; Azure Logic App workflow updates are a separate process.
- The live website can be opened without local installation: https://menusnapcw2hamza01.z38.web.core.windows.net/

## 9. Quick start summary

For a fresh Windows computer using mock mode:

```powershell
# Open PowerShell inside the extracted Part 2 folder
node --version
npm --version
py -3 --version

npm.cmd run setup
py -3 -m http.server 5173 --bind 127.0.0.1 --directory frontend
```

Then open:

```text
http://127.0.0.1:5173
```

Keep PowerShell open while using the website. Press **Ctrl + C** to stop it.

---

**Project repository:** https://github.com/hamzajutt3/MenuSnap  
**Live website:** https://menusnapcw2hamza01.z38.web.core.windows.net/  
**Guide:** MenuSnap Friend's Computer Setup Guide
