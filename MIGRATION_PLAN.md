# Project Migration Strategy: Pose & Poise

## 1. Goal
Transition the current messy, hybrid codebase into a clean, "Start Clean" architecture suitable for a portfolio review and a solid foundation for future development.

## 2. Recommended Stack (The "Clean Stack")
*   **Frontend & Hosting:** Vercel (Next.js App Router)
    *   *Role:* UI, Routing, API Routes (Server Actions), and **Domain Management**.
*   **Database:** Google Cloud SQL (PostgreSQL)
    *   *Role:* Relational data storage (users, portfolios, shoots).
    *   *Driver:* `drizzle-orm` or `prisma` (Drizzle recommended for performance/edge compatibility).
*   **Storage:** Google Cloud Storage
    *   *Role:* Image assets (portfolio photos).
*   **Auth:** Firebase Auth (Identity Platform)
    *   *Role:* User identity management.

## 3. Migration Steps (To be executed in the new workspace)

### Phase 1: Infrastructure Setup
1.  **Repo Init:** Initialize a fresh Next.js project.
2.  **Environment:** Set up `.env.local` with Vercel and GCP credentials.
3.  **Database:** Provision a Cloud SQL instance (or use local Postgres for dev).
    *   *Action:* Create migration scripts to define schema (Users, Shoots, Portfolios).

### Phase 2: Core Logic Migration
1.  **Auth Integration:**
    *   Port `src/lib/firebase.ts` (Client) and `src/lib/firebase-admin.ts` (Server) from the old project.
    *   Ensure strict separation: Client SDK for UI, Admin SDK for Server Actions.
2.  **Domain Management (High Priority):**
    *   Port `src/app/actions/domains.ts`.
    *   Implement the "Check Availability" and "Purchase" flows using Vercel API.

### Phase 3: Routing & Middleware (Unified Domain Resolution)
1.  **The Challenge:** Handling three types of traffic:
    *   **App Traffic:** `app.poseandpoise.studio` -> The Dashboard/Editor.
    *   **Subdomain Traffic:** `[user].poseandpoise.studio` -> The "Free" Portfolio.
    *   **Custom Domain Traffic:** `[user].com` -> The "Pro" Portfolio.
2.  **The Solution:** A unified `middleware.ts` strategy.
    *   **Step 1:** Extract Hostname.
    *   **Step 2:** Check if it's the Main App (`app` or `www`).
        *   *If yes:* Continue to normal Next.js routing.
    *   **Step 3:** Check for Custom Domain (Database Lookup).
        *   *Action:* Cache high-performance lookup (e.g., Redis/Edge Config) to map `user.com` -> `username`.
        *   *Rewrite:* Rewrite URL to `/portfolio/[username]`.
    *   **Step 4:** Check for Subdomain.
        *   *Rewrite:* Rewrite URL to `/portfolio/[subdomain]`.

### Phase 4: Testing Strategy (Subdomains)
1.  **Local Testing:** Use `http://[username].localhost:3000`.
    *   Modern browsers resolve `*.localhost` to `127.0.0.1` automatically.
    *   Ensure Middleware parses `hostname` to strip `:3000` port before extracting subdomain.
2.  **Cloud Testing:**
    *   **Prod:** Configure `*.poseandpoise.studio` in Vercel Domains.
    *   **Preview:** Do not attempt wildcard DNS on Vercel Preview URLs (too complex). Trust local testing for logic, and Prod for DNS wiring.

### Phase 5: UI & Feature Porting
1.  **Components:** Move atomic UI components (`src/components/ui`) first.
2.  **Features:** Move feature-specific components (`src/components/portfolio`, `src/components/wizard`).
3.  **Pages:** Reconstruct the routing in `app/`.

### Phase 6: Data Migration (If applicable)
1.  **Export:** Export existing Firestore data to JSON.
2.  **Transform:** Write a script to transform JSON (NoSQL) to SQL (Relational).
3.  **Import:** Load data into the new Postgres database.

## 4. Lessons Learned (For Interview Context)
*   **Secret Management:** Moving from decentralized secrets (local .env + Firebase config) to centralized Vercel Project Settings + GCP IAM significantly reduced complexity.
*   **Domain Management:** Trying to build a custom domain registrar on raw GCP was over-engineering. Leveraging Vercel's Platform API turned a 2-week task into a 2-day integration.
*   **Data Modeling:** Starting with NoSQL (Firestore) was good for rapid prototyping, but the relational nature of the data (Users -> Portfolios -> Shoots) made the transition to SQL necessary for data integrity and complex querying.
*   **Hybrid Cloud:** Using Vercel for Frontend/Compute and GCP for Data/Storage leverages the "best of both worlds" (DX of Vercel + Credits/Power of GCP).

## 5. Artifacts to Transfer
*   `blueprint.md`: The master plan.
*   `src/app/actions/domains.ts`: The key domain management logic.
*   `scripts/seed-emulators.js`: The robust testing setup.
