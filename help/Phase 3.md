# Phase 3, Track A — Plain HTML/JS Frontend with AJAX
## Goal
A single-page UI that:

- Lists all assets (GET)

- Filters by status (GET with query param)

- Adds a new asset (POST)

- Shows how JSON flows both directions over AJAX

---

## Step 1: Decide where to serve the UI from
Two options:

Option | How | Trade-off
---|---|---
**A1: Same app** | Put files in `src/main/resources/static/` | Simplest; no CORS; but requires relaxing the static-resource setting you disabled
**A2: Separate dev server** | Serve from another port/tool | Realistic for modern dev; needs CORS config

**Recommendation:** 

We can now focus on **A1** for learning — it's one app, one port, no CORS headaches. I will, however, list the **Global CORS configuration** for **Phase 3, Track B (Optional) — Minimal GWT Familiarization** at the end of this instruction.  

> [!TIP]
> **Cross-Origin Resource Sharing (CORS)** is a browser security mechanism that uses HTTP headers to let a server say which external origins (protocol, domain, and port) are allowed to read its resources. By default, web browsers enforce the **Same-Origin Policy (SOP)**, which blocks scripts like `fetch` or `XMLHttpRequest` from reading responses from a different origin unless the target server explicitly grants permission.
>
> Learn more from [MDN's Cross-Origin Resource Sharing documentation](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS).

**Important**: In Phase 1 we had this set in `application.properties`:
```
spring.web.resources.add-mappings=false
```
That setting **disables** serving static files. To serve the UI from the same app, we will need to **remove or comment out** that line:

```
# spring.web.resources.add-mappings=false
```
Keep `spring.mvc.throw-exception-if-no-handler-found=true` — the 404 handler still works. Just be aware that with static mappings back on, unmapped paths may now return a default 404 from the resource handler rather than triggering `NoHandlerFoundException`. **Test the 404 handler** after this change; if it stops firing, that's expected and fine — the important thing is the API still returns clean errors for real endpoints.

---

## Step 2: Create the static files
Create the directory `src/main/resources/static/` and add three files.

### index.html
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Asset Tracker</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <h1>Asset Tracker</h1>

    <section class="panel">
        <h2>Filter</h2>
        <label for="statusFilter">Status:</label>
        <select id="statusFilter">
            <option value="">All</option>
            <option value="IN_USE">In Use</option>
            <option value="AVAILABLE">Available</option>
            <option value="IN_REPAIR">In Repair</option>
            <option value="RETIRED">Retired</option>
        </select>
        <button id="refreshBtn">Refresh</button>
    </section>

    <section class="panel">
        <h2>Add Asset</h2>
        <form id="addForm">
            <input id="name" placeholder="Name" required>
            <input id="type" placeholder="Type" required>
            <input id="status" placeholder="Status" required>
            <input id="serialNumber" placeholder="Serial Number">
            <input id="assignedTo" placeholder="Assigned To">
            <button type="submit">Add</button>
        </form>
        <p id="message" class="message"></p>
    </section>

    <section class="panel">
        <h2>Assets</h2>
        <table id="assetTable">
            <thead>
                <tr>
                    <th>ID</th><th>Name</th><th>Type</th>
                    <th>Status</th><th>Serial</th><th>Assigned To</th>
                </tr>
            </thead>
            <tbody></tbody>
        </table>
    </section>

    <script src="app.js"></script>
</body>
</html>
```

### styles.css
```
body {
    font-family: system-ui, sans-serif;
    max-width: 900px;
    margin: 2rem auto;
    padding: 0 1rem;
    color: #222;
}

h1 { border-bottom: 2px solid #333; padding-bottom: .5rem; }

.panel {
    border: 1px solid #ccc;
    border-radius: 8px;
    padding: 1rem;
    margin-bottom: 1.5rem;
}

.panel h2 { margin-top: 0; font-size: 1.1rem; }

input, select, button {
    padding: .4rem .6rem;
    margin: .2rem .3rem .2rem 0;
    font-size: .95rem;
}

button {
    cursor: pointer;
    background: #2563eb;
    color: white;
    border: none;
    border-radius: 4px;
}

button:hover { background: #1d4ed8; }

table { width: 100%; border-collapse: collapse; }

th, td {
    text-align: left;
    padding: .5rem;
    border-bottom: 1px solid #e5e5e5;
}

th { background: #f5f5f5; }

.message { min-height: 1.2rem; font-size: .9rem; }
.message.ok { color: #15803d; }
.message.error { color: #b91c1c; }
```

### app.js — the AJAX/JSON core
```
const API = '/api/assets';

const tableBody = document.querySelector('#assetTable tbody');
const statusFilter = document.getElementById('statusFilter');
const refreshBtn = document.getElementById('refreshBtn');
const addForm = document.getElementById('addForm');
const message = document.getElementById('message');

// --- Read: GET /api/assets (optionally ?status=...) ---
async function loadAssets() {
    const status = statusFilter.value;
    const url = status ? `${API}?status=${encodeURIComponent(status)}` : API;

    try {
        const response = await fetch(url);
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        const assets = await response.json();   // JSON → JS objects
        renderTable(assets);
    } catch (err) {
        showMessage(`Failed to load: ${err.message}`, false);
    }
}

function renderTable(assets) {
    tableBody.innerHTML = '';
    for (const a of assets) {
        const tr = document.createElement('tr');
        tr.innerHTML = `
            <td>${a.id}</td>
            <td>${escapeHtml(a.name)}</td>
            <td>${escapeHtml(a.type)}</td>
            <td>${escapeHtml(a.status)}</td>
            <td>${escapeHtml(a.serialNumber ?? '')}</td>
            <td>${escapeHtml(a.assignedTo ?? '')}</td>
        `;
        tableBody.appendChild(tr);
    }
}

// --- Create: POST /api/assets ---
async function addAsset(event) {
    event.preventDefault();

    const payload = {
        name: document.getElementById('name').value,
        type: document.getElementById('type').value,
        status: document.getElementById('status').value,
        serialNumber: document.getElementById('serialNumber').value || null,
        assignedTo: document.getElementById('assignedTo').value || null
    };

    try {
        const response = await fetch(API, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(payload)     // JS object → JSON
        });

        if (!response.ok) {
            const text = await response.text();
            throw new Error(`HTTP ${response.status}: ${text}`);
        }

        addForm.reset();
        showMessage('Asset added.', true);
        loadAssets();
    } catch (err) {
        showMessage(`Failed to add: ${err.message}`, false);
    }
}

function showMessage(text, ok) {
    message.textContent = text;
    message.className = 'message ' + (ok ? 'ok' : 'error');
}

function escapeHtml(s) {
    return String(s)
        .replace(/&/g, '&amp;').replace(/</g, '&lt;')
        .replace(/>/g, '&gt;').replace(/"/g, '&quot;');
}

refreshBtn.addEventListener('click', loadAssets);
statusFilter.addEventListener('change', loadAssets);
addForm.addEventListener('submit', addAsset);

loadAssets();   // initial load
```

---

## Step 3: Understand the AJAX/JSON flow
This is the heart of Phase 3 — the flow works like this:
```
Browser                          Spring Boot
  │                                   │
  │  fetch('/api/assets')  ────────►  │  AssetController.getAssets()
  │  (AJAX, no page reload)           │        │
  │                                   │  AssetService.findAll()
  │                                   │        │
  │                                   │  AssetRepository → DB
  │                                   │        │
  │  ◄──────── JSON array  ────────── │  Jackson serializes List<Asset>
  │                                   │
  │  response.json() → JS objects     │
  │  renderTable() updates DOM        │
```
Here are the key points:

- **AJAX** = asynchronous HTTP from JavaScript, without a full page reload. `fetch()` is the modern API.

- **JSON** = the wire format. `JSON.stringify()` sends it; `response.json()` parses it.

- `Content-Type: application/json` tells the server how to parse the body — which is exactly what the `@RequestBody` expects.

- `encodeURIComponent` safely encodes query params.

- `escapeHtml` prevents XSS — never inject untrusted strings as raw HTML. This is an important habit.

> [!TIP]
> A **Cross-Site Scripting (XSS)** attack is `a web security flaw where an attacker tricks a website into running malicious code—usually JavaScript—inside a victim's browser`. Because the browser thinks the script comes from the trusted site, it can act with that user's permissions.
>
> For deeper walkthroughs and examples, see [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS).

---

## Step 4: Run and test
1. Restart the app: `./mvnw spring-boot:run`

2. Open `http://localhost:8080/` → the static `index.html` should show up

3. Add an asset via the form → it should appear in the table

4. Change the filter → the list should update via the query param

5. Open the browser's **DevTools → Network** tab and watch the requests:

   - Click Refresh → see `GET /api/assets` with the JSON response

   - Submit the form → see `POST /api/assets` with the JSON request body and `201` response

6. Try submitting an empty name → you should see the error message (the validation + `@Valid` in action)

**This DevTools observation is the single most valuable part of Phase 3** — from which we literally watch AJAX/JSON requests and responses.

---

## Step 5: Selenium connection (Phase 4 preview)
Notice that our UI has stable IDs (`#addForm`, `#name`, `#assetTable`). That's deliberate — it makes the Selenium tests in Phase 4 straightforward:

```
driver.findElement(By.id("name")).sendKeys("Dell Laptop");
driver.findElement(By.cssSelector("#addForm button")).click();
// assert the new row appears in #assetTable
```
Good test-friendly markup is a real-world practice.

---

## What You'll Have Learned

Concept | Evidence
---|---
**AJAX with** `fetch()` | GET/POST without page reload
**JSON both directions** | `JSON.stringify` / `response.json()`
**REST consumption** | Query params, content-type, status handling
**DOM rendering** | Building table rows from data
**XSS awareness** | escapeHtml on all injected values

---

## Next: Phase 3, Track B (Optional) — Minimal GWT Familiarization
Do this after Track A works. It's a minimal GWT app — to see how Java compiles to JavaScript and how GWT's RPC/AJAX works.

This sample [GWT project can be found here:](https://github.com/xwei-ca/gwtassettracker)

**Important: CORS**. Since the GWT dev server and Spring Boot run on different ports, we'll hit a cross-origin request. Two options:

1. **Add CORS to Spring Boot** (simplest for learning): in `AssetController`, add `@CrossOrigin(origins = "*")` — or better, configure it properly in a `WebMvcConfigurer`.

2. **Use a server-side proxy** in the GWT server module .

For a quick experiment, option 1 is fine. In production, you'd configure allowed origins properly.

Since we plan to run the sample GWT application on `http://localhost:9080`, we will add **Global CORS configuration** in the entry point `AssetTrackerApplication.java`:
```
@Bean
public WebMvcConfigurer corsConfigurer() {
    return new WebMvcConfigurer() {
        @Override
        public void addCorsMappings(CorsRegistry registry) {
            // The following endpoints can be accessed from "http://localhost:9080" which runs a sample GWT app 
            // Endpoint not added in the registry will be blocked due to the 
            // Cross-Origin Resource Sharing (CORS) policy
            // even if it returns a http code 200(OK), in this case the 403(Forbidden) will show up
            registry.addMapping("/api/assets").allowedOrigins("http://localhost:9080");
            registry.addMapping("/api/assets/{id}").allowedOrigins("http://localhost:9080");
        }
    };
}
```

> [!TIP]
> More to discover at [Enabling Cross Origin Requests for a RESTful Web Service](https://spring.io/guides/gs/rest-service-cors).
