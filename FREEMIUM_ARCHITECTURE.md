# Freemium Architecture & Credit System

## 1. Core Concept
**"Try before you buy, Pay to keep."**
Users can sign up for free, get a small allowance of "AI Credits" to experience the value (generating a portfolio layout), but must subscribe to "finalize" the value (publishing to a domain or downloading high-res assets).

## 2. User Flow

### A. Acquisition (The Landing Page)
*   **Route:** `/` (Public)
*   **Content:** Hero section, value prop, "Start Free" CTA.
*   **Action:** User clicks "Start Free" -> Firebase Auth Modal (Google/Email).

### B. Onboarding (The Free Tier)
*   **Trigger:** On successful account creation (`auth.onCreate`).
*   **Backend Action:**
    1.  Create User record in Postgres.
    2.  Set `credits = 5` (or 10).
    3.  Set `tier = 'free'`.
*   **User Experience:**
    *   User is redirected to `/dashboard`.
    *   Banner: "You have 5 free AI credits to design your portfolio."

### C. The Hook (Usage)
*   **Action:** User uploads photos and clicks "Enhance with AI".
*   **Check:** `if (user.credits > 0)` -> Deduct 1 credit -> Run AI -> Show Result.
*   **Check:** `if (user.credits === 0)` -> Show "Refill Credits or Upgrade" Modal.

### D. The Paywall (Conversion)
*   **Trigger:** User clicks "Publish to [name].com" or "Download PDF".
*   **Check:** `if (user.subscription_status !== 'active')`
*   **UI:** Open Stripe Checkout Modal (Monthly/Annual Plan).
*   **Outcome:**
    *   Payment Success -> Webhook -> Update DB (`subscription_status = 'active'`).
    *   Feature Unlocked immediately.

## 3. Database Schema (Postgres)

```sql
-- Users Table Extension
ALTER TABLE users ADD COLUMN credits INTEGER DEFAULT 5;
ALTER TABLE users ADD COLUMN subscription_tier TEXT DEFAULT 'free'; -- 'free', 'pro', 'agency'
ALTER TABLE users ADD COLUMN stripe_customer_id TEXT;
ALTER TABLE users ADD COLUMN stripe_subscription_id TEXT;
```

## 4. Technical Implementation Details

### Credit Consumption (Server Action)
```typescript
// actions/ai.ts
export async function generateLayout(data: any) {
  const session = await getSession();
  const user = await db.query.users.findFirst({ where: eq(users.id, session.uid) });

  if (user.credits <= 0) {
    throw new Error("Insufficient credits. Please upgrade.");
  }

  // Deduct Credit (Atomic Transaction)
  await db.update(users)
    .set({ credits: user.credits - 1 })
    .where(eq(users.id, user.id));

  // ... Perform Expensive AI Operation ...
}
```

### Feature Gating (Component)
```tsx
// components/PublishButton.tsx
export default function PublishButton({ user }) {
  if (user.subscription_tier === 'free') {
    return (
      <Button onClick={() => openUpgradeModal()}>
        <LockIcon className="mr-2" /> Publish (Pro Only)
      </Button>
    )
  }
  return <Button onClick={publish}>Publish Live</Button>
}
```

## 5. Security & Anti-Abuse
*   **Email Verification:** Require `email_verified: true` in Firebase User before granting the 5 free credits to prevent bot spam.
*   **Rate Limiting:** standard API limits on the `/generate` endpoint.
