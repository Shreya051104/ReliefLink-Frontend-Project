# ReliefLink India — Disaster Relief Resource Coordination Prototype

ReliefLink is a web-based prototype for coordinating disaster-related resource needs between NGOs, shelters, donors, volunteers, and people requesting assistance. It provides role-specific demo workspaces backed by a shared Node.js API and database.

> **Project status:** Academic/demo prototype. It is not a verified emergency-response service and must not be used to coordinate real relief distribution or store sensitive personal information.

## Features

- Role-based demo workspaces for administrators, NGO partners, shelter managers, donors, volunteers, and people requesting assistance.
- Disaster incident reports with evidence attachments and administrator review.
- Resource requests linked to incidents, with separate evidence and review.
- Donor offers, matching against verified open needs, pledges, and delivery-status tracking.
- Individual assistance requests and role-specific dashboard views.
- Verification reference links for NDMA, NRSC/ISRO NDEM, IMD, SACHET, NGO Darpan, and data.gov.in.
- Leaflet and OpenStreetMap needs map, plus Google Maps location-search links.
- JSON workspace import/export and CSV exports for analysis.
- SQLite persistence by default, with optional MongoDB Atlas configuration.
- Workspace changes refresh across active sessions through the API.

## Technology stack

- **Frontend:** HTML5, CSS3, vanilla JavaScript
- **Backend:** Node.js, Express 5
- **Database:** SQLite (local) or MongoDB Atlas (configured)
- **Maps:** Leaflet, OpenStreetMap
- **Runtime:** Node.js 22.5 or newer

## Requirements

- Node.js 22.5+
- npm
- Internet access for external map tiles and Google Fonts

## Run locally

1. Clone the repository:

   ```bash
   git clone https://github.com/Shreya051104/ReliefLink-Frontend-Project.git
   cd ReliefLink-Frontend-Project
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the application:

   ```bash
   npm start
   ```

   For automatic restart during development:

   ```bash
   npm run dev
   ```

4. Open [http://localhost:4000](http://localhost:4000).

The Node.js process serves both the frontend and API. There is no separate Vite or React development server.

## Useful endpoints

| Endpoint | Purpose |
|---|---|
| `/` | Web application |
| `/api/health` | API health and active database status |
| `/api/state` | Shared workspace state |
| `/api/sources` | Official-source reference catalog |

## MongoDB Atlas (optional)

The application uses local SQLite unless MongoDB Atlas is configured.

1. Create a MongoDB Atlas database and database user.
2. Copy `.env.example` to `.env`.
3. Set `MONGODB_URI` and `MONGODB_DB_NAME`.
4. Keep `.env` private; never commit connection strings or paste them into public issues.

When connecting to an empty Atlas workspace for the first time, the application migrates existing local SQLite workspace collections. Existing Atlas records are preserved. Review the migration and backup your data before switching databases.

## Typical demo workflow

1. Open the application and choose the Administrator demo role.
2. Submit a disaster incident report with supporting evidence.
3. Review the incident and record a verification decision.
4. Choose the NGO Partner or Shelter Manager role and submit a resource need linked to a verified incident.
5. Review the resource need separately as Administrator.
6. Choose the Donor role to publish an offer and create a pledge against a verified open need.
7. Update delivery status after a handover has been confirmed.

The database starts without fabricated emergency examples. Dashboard records are created through application submissions.

## Data storage

- Local SQLite data is stored in `data/relieflink.sqlite`.
- MongoDB Atlas becomes the active database when configured.
- JSON export creates a portable backup; CSV exports are intended for analysis and cannot restore the workspace.
- The legacy `data/workspace.json` file is used only as a one-time migration source when initializing a new local database.

## Important limitations and safety

- The role selector is a demo feature, **not authentication**.
- Role-specific UI filters are not security boundaries. The shared API endpoint does not enforce user identity or role-level access.
- Verification IDs are user-provided and are not checked against NGO Darpan or another registry.
- Official portal links are references only; the application does not automatically query or verify government systems.
- Evidence uploads are stored by the demo application and are not a substitute for secure private document storage or malware scanning.
- Do not upload Aadhaar/PAN details, identity documents, victim records, or other sensitive personal data.
- Before real-world use, implement authentication, server-side authorization, per-account data filtering, secure evidence storage, audit logs, validation, rate limiting, backups, retention controls, and independent security testing.
- Verify incidents and every resource need directly with official authorities and trusted local organizations. A submitted report or uploaded file does not prove an emergency.

## Further documentation

See [ROLE_WORKSPACES.md](ROLE_WORKSPACES.md) for the role-specific interface notes, planned improvements, and critical work required before production use.

## Author

**Shreya Tripathi**

- [GitHub](https://github.com/Shreya051104)
- [LinkedIn](https://www.linkedin.com/in/shreya-tripathi-570468358)
- [Portfolio](https://shreya-tripathi.vercel.app)
