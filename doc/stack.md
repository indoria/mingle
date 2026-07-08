**Frontend**
*   **Framework:** React (using Vite for fast build times, perfect for SPA desktop-like apps).
*   **Styling:** Tailwind CSS (ideal for creating the customized, spacious VS Code look).
*   **Icons:** Lucide React (clean, modern icons).
*   **State Management:** Zustand (lighter and faster than Redux for managing active chats, UI toggles).
**Real-time Client:** `socket.io-client` (configured for WebSocket and SSE fallback).

**Backend**
*   **Runtime:** Node.js.
*   **Framework:** Express.js (REST APIs for OTP, user settings).
**Real-time Server:** Socket.io (Handles chat events, typing, online presence, with SSE fallback support).
*   **SMS API Candidates (India):** Fast2SMS, MSG91, Textlocal, Twilio. *(Using `axios` with try/catch blocks for the round-robin failover)*.

**Database & BaaS (Supabase)**
*   **Database:** Supabase PostgreSQL.
*   **Authentication:** Supabase Auth (for Socials and Email). Node.js Supabase Admin SDK (for custom Mobile OTP token generation).
*   **Storage:** Supabase Storage (Files & Attachments).
*   **ORM/Query Builder:** Prisma (integrated with Node.js) or standard Supabase JS Client for database interactions.

**Deployment**
*   **Frontend:** Vercel or Netlify.
*   **Backend:** Render or Railway (Needs a persistent server for WebSockets).
*   **Database:** Hosted on Supabase cloud.