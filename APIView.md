# Getting Started with APIView Development

This guide helps new developers get set up with APIView. It’s designed for internal Microsoft contributors with access to Azure resources and aims to clarify the project architecture, setup, and development workflow.

---

## 🔧 Project Structure & Components

### 📁 APIView (Class Library)
- Core functionality of APIView.
- Used by both the ASP.NET Core web app and the C# parser.
- ✅ **Important and actively used.**

### 📁 APIViewWeb (ASP.NET Core Backend)
- Main server project handling API endpoints and auth logic.
- Originally MVC, now fully converted to API-style controllers.

### 📁 ClientSPA (Angular Frontend)
- The UI is a Single Page App served from a subdomain (`spa.apiview.dev`).
- Built with Angular; hot reload enabled during development.

---

## 🧪 Testing Overview

| Project/File               | Status   | Notes |
|----------------------------|----------|-------|
| `APIViewIntegrationTests` | ❌ Disabled | Required Cosmos & Storage emulators. Can likely be deleted. |
| `APIViewUITests`          | ❌ Disabled | Selenium-based, now obsolete. Angular has its own test suite. |
| `ApiViewUnitTests`          | ✅ Active | Tests core API and backend logic. |
| `Angular Unit Tests`       | ✅ Active | `.spec.ts` files under each component. Use `ng test`. |

---

## 🏗️ Setup Instructions

### ✅ Prerequisites
- Must be part of Microsoft’s **Azure SDK organization**.
- Install:
  - **Visual Studio** (for backend)
  - **VS Code** (for frontend)
  - **Node.js** and **Angular CLI**

### 🔑 Permissions
- Needed for:
  - App Configuration
  - Azure Storage
  - Cosmos DB
  - Key Vault
- Run the PowerShell permission script (location: `APIViewWeb/get-permissions.ps1`)
  - Requires your Azure email (e.g., `you@microsoft.com`) and user principal (`az ad signed-in-user show`)

### 🔐 User Secrets
1. Right-click `APIViewWeb` → **Manage User Secrets**.
2. Insert:
```json
   {
     "AppConfigUrl": "https://<staging-app-config>.azconfig.io",
     "Github:ClientId": "<VALUE>",
     "Github:ClientSecret": "<VALUE>",
     "APIVIew-Host-Url": "http://localhost:5000",
     "APIVIew-SPA-Host-Url": "https://localhost:4200"
   }
```

App Configuration will then pull all required secrets and service connections.

---

## ▶️ Running the App Locally

1. **Build (ASP.NET) Web Assets**:

   * Navigate to `APIViewWeb\Client`
   * `npm install`
   * `npm run-script build`

2. **Run Backend (ASP.NET Core)**:

   * Open `APIViewWeb` in Visual Studio.
   * Press F5.

3. **Run Frontend (Angular)**:

   * Open `ClientSPA` in VS Code or any terminal.
   * Run:

     ```bash
     npm install
     npm run-script build
     ng serve --ssl
     ```

* ✅ Hot reload works in Angular.
* 🔁 Backend changes may require restarting the server.

---

## 🔐 Authentication

* **Cookie-based authentication** is used (inherited from legacy setup).
* Cookies are shared across the primary and SPA subdomains.
* Some API endpoints allow **anonymous access** (look for `[AllowAnonymous]`).

---

## 📄 Swagger & API Endpoints

* All endpoints used by Angular live under `LeanControllers` and `LeanModels`.
* Browse available endpoints via Swagger UI (served by backend).
  * [Staging Endpoints](https://apiviewstagingtest.com/swagger/index.html)
  * [Production Endpoints](https://apiview.dev/swagger/index.html)

---

## ❓ FAQ & Gotchas

### What are `LeanControllers` and `LeanModels`?

* These are the modern, API-centric endpoints.
* Legacy `Controllers` and `Models` are still present for older views (Swagger C/C++).

### Do I need to run language passes locally?

* No, unless troubleshooting a specific language parser.
* Token files can be generated or requested from parser owners.

### Can integration or UI tests be removed?

* Yes. Both are disabled and obsolete.

---

## 👩‍💻 Development Tips

* Use **Swagger** to test API endpoints.
* Angular hot reload works out of the box.
* Backend uses `AppConfigUrl` + Key Vault references for secrets.
* Look in code for `[AllowAnonymous]` to determine public endpoint access.

---

## 📢 Contacts

* **Dozie Ononiwu** – Architecture, backend, and setup knowledge.
* **Praveen** – Author of integration sync and utility tools.
* **Travis Prescott** – Current team lead for the APIView transition.

---

Other documentation related to APIView is stored here in the Internal Wiki:

https://dev.azure.com/azure-sdk/internal/_wiki/wikis/internal.wiki/356/ApiView
