**High-Level Architecture Pattern:** Client-Server with Backend-as-a-Service (BaaS) augmentation.

**1. Frontend (Client):** 
*   A Single Page Application (SPA) that maintains WebSocket connections (with SSE fallback) and handles UI state (optimistic updates, caching).

**2. Backend (Node.js Server):**
*   Acts as the middleman for complex logic that Supabase shouldn't handle directly:
    *   **Real-time Hub:** Manages active connections via WebSockets (falling back to SSE if necessary), presence (online/offline), and real-time message routing.
    *   **SMS Service Module:** A dedicated module implementing the *Strategy Pattern*. It holds credentials for SMS Providers (Fast2SMS, Textlocal, etc.). If Provider A returns a 500/400 error, it triggers Provider B.
    *   **Custom Auth Flow:** Once the Node server verifies the SMS OTP, it uses the Supabase Admin SDK to issue a custom JWT for the user, logging them into the Supabase ecosystem.

**3. Database & Storage (Supabase):**
*   **PostgreSQL:** Stores Users, Messages, Rooms, Memberships, and Privacy Settings. Row Level Security (RLS) is used to ensure users can only read messages in rooms they belong to.
*   **Storage:** AWS S3-backed buckets managed by Supabase for user avatars and chat attachments.

**Data Flow Example (SMS Login):**
1. Client requests OTP -> Node.js API.
2. Node.js writes user to Supabase `Users` table (`verified: 0`).
3. Node.js triggers SMS Round-Robin logic -> Sends SMS.
4. User submits OTP -> Node.js API verifies against temporary store (Redis or DB).
5. Node.js updates Supabase `Users` (`verified: 1`), generates Auth Token, sends to Client.
6. Client stores Auth Token