# Sequential Development Plan: Pose & Poise

## Phase 1: The Bedrock (Data & Identity)
**Goal:** A user can sign up, log in, and have a persistent identity in the database.

### 1. Database Initialization
*   **Action:** Configure `drizzle.config.ts` and `src/db/index.ts`.
*   **Schema:** Define `users` table.
    ```typescript
    export const users = pgTable('users', {
      id: text('id').primaryKey(), // Matches Firebase UID
      email: text('email').notNull(),
      credits: integer('credits').default(5),
      subscriptionStatus: text('subscription_status').default('free'),
      createdAt: timestamp('created_at').defaultNow(),
    });
    ```
*   **Task:** Run `npx drizzle-kit push` to create the table in Cloud SQL (or local Postgres).

### 2. Auth Implementation
*   **Action:** Copy `src/lib/firebase.ts` (Client) and `src/lib/firebase-admin.ts` (Server) from the migration folder.
*   **Feature:** Build `<LoginModal />` using Firebase UI or custom form.
*   **Logic:** Create a Server Action `actions/auth.ts`:
    *   `createSession(idToken)`: Verifies token, sets HTTP-only cookie.
    *   `syncUser(uid, email)`: Inserts user into Postgres if they don't exist.

## Phase 2: The Canvas (Design System)
**Goal:** The app looks like "Pose & Poise" (Fonts, Colors, Vibe).

### 3. Tailwind Configuration
*   **Action:** Update `tailwind.config.ts` with the animations (Ken Burns) and colors from `DESIGN_SYSTEM.md`.
*   **Assets:** Add `BrandIcon.tsx` to `src/components/ui`.

### 4. Layout & Landing
*   **Action:** Build `src/app/layout.tsx` with the `AuthProvider`.
*   **Page:** Build the Hero Section in `src/app/page.tsx`.
*   **Check:** Verify the "Sign Up" button opens the Auth Modal and redirects to `/dashboard`.

## Phase 3: The Asset Engine (Storage)
**Goal:** Users can upload and view images.

### 5. Storage Setup
*   **Infrastructure:** Create two GCS buckets: `pose-poise-originals` and `pose-poise-web`.
*   **Schema:** Add `assets` table to Drizzle.
    ```typescript
    export const assets = pgTable('assets', {
      id: uuid('id').defaultRandom().primaryKey(),
      userId: text('user_id').references(() => users.id),
      url: text('url').notNull(),
      originalPath: text('original_path').notNull(), // For 8K print
      width: integer('width'),
      height: integer('height'),
    });
    ```

### 6. Upload Pipeline
*   **Component:** Build `<UploadZone />` (using `react-dropzone`).
*   **Action:** `actions/storage.ts` -> `uploadFile()`.
    *   Accepts `FormData`.
    *   Streams file to GCS.
    *   Inserts row into `assets`.

### 7. Gallery UI
*   **Component:** `<AssetLibrary />`.
*   **Logic:** Fetch user's assets from Postgres and render using the `ImageWithOverlay` component.

## Phase 4: The Product (Comp Card)
**Goal:** Users can arrange images and generate a PDF.

### 8. The Editor
*   **Schema:** Add `cards` table (storing JSON layout).
*   **UI:** Build `<CardStudio />`.
    *   State: `selectedImages: { headshot: null, fullbody: null }`.
    *   Interaction: Click library image -> Fill slot.

### 9. PDF Engine (The "Pro" Export)
*   **Action:** `actions/pdf.ts` -> `generateCompCard(cardId)`.
*   **Logic:**
    *   Fetch `originalPath` from GCS.
    *   Use `@react-pdf/renderer` to build the document.
    *   Return stream.

## Phase 5: Monetization & Expansion
**Goal:** Turn free users into paid subscribers.

### 10. Credit System
*   **Logic:** Wrap the AI features (and high-res storage) in a check:
    *   `if (user.credits > 0) { allow(); decrement(); }`

### 11. Domain Management
*   **Action:** Implement `actions/domains.ts` using Vercel API.
*   **UI:** Build the "Claim Domain" modal.

### 12. Stripe Integration
*   **Action:** Create Stripe Checkout Session for "Pro Plan".
*   **Webhook:** Listen for `checkout.session.completed` -> Update `users.subscriptionStatus`.

## Phase 6: Refinement
*   **Testing:** Run the `seed-emulators.js` script to verify flow.
*   **Optimization:** Add `next/image` optimization for the gallery.
