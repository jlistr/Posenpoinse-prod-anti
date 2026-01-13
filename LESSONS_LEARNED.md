# Lessons Learned: The "Pose & Poise" Refactor

## 1. Complexity Management
*   **The Trap:** We started with "Firebase for everything" because it was easy to start.
*   **The Issue:** As requirements grew (custom domains, complex relations), we ended up fighting the framework.
*   **The Fix:** Decoupling. We moved the "hard stuff" (Domains) to Vercel (where it's native) and the "data stuff" to SQL (where it belongs).
*   **Lesson:** Don't be afraid to mix vendors if it simplifies the specific problem you are solving.

## 2. Infrastructure as Code (Kind of)
*   **The Trap:** Manual console clicking for domains and secrets.
*   **The Issue:** "It works on my machine" became "It works in my specific Firebase project."
*   **The Fix:** Centralized secrets in Vercel. Programmatic domain management via API.
*   **Lesson:** If a user feature depends on infrastructure (like custom domains), that infrastructure *must* be controllable via API.

## 3. The "Hybrid" Development Cycle
*   **The Trap:** Testing against live cloud resources.
*   **The Issue:** Slow, expensive, and dangerous (data loss).
*   **The Fix:** Strict use of Emulators (Firebase) and Local Containers (Postgres).
*   **Lesson:** Invest in the `npm run dev` experience. If it takes 10 seconds to save-and-see, you're moving too slow.

## 4. Data Modeling: NoSQL vs SQL
*   **The Trap:** "NoSQL is flexible!"
*   **The Issue:** Our data wasn't flexible. A Portfolio *always* belongs to a User. A Shoot *always* belongs to a Portfolio. We spent more time writing validation code in NoSQL than we would have defining a Schema in SQL.
*   **Lesson:** If the relationship is strict, use a strict database (SQL). Use NoSQL for truly unstructured data (like logs or raw JSON blobs).
