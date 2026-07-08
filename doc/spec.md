**1. Explicit Specifications (Direct Requirements)**
*   **Authentication:** Users can sign up/in via Google, Facebook, Twitter, Email (OTP), or Mobile (OTP).
*   **Mobile OTP System:** When a user enters a mobile number and clicks "Send OTP", their name and number are saved to the DB with `verified: 0`. A custom Node.js service will attempt to send the OTP using a round-robin strategy across free-tier Indian SMS gateways (e.g., Fast2SMS, Way2SMS, Textlocal). If one fails, it instantly falls back to the next. Upon successful entry, `verified` is set to `1`.
*   **User Discovery:** Global search bar allowing users to find others via exact or partial match of Username, Email, or Mobile Number (respecting privacy settings).
*   **1-on-1 Chat:** Real-time messaging with file sharing. Shared files must render previews (Image, Video, Audio) or file-type icons (PDF, Zip).
*   **Group Chatrooms:** Users can create chatrooms. Non-members can search and send a "Request to Join". Room Admins receive these requests and can Accept/Reject.
*   **Settings & Privacy:** A dedicated settings panel. Users can toggle visibility of their Mobile Number, City, and State.
*   **UI/UX:** A spacious, dark-mode preferred UI mimicking Visual Studio Code layout (Activity Bar, Explorer Sidebar, Main Editor, Right Panel).

**2. Implicit Specifications (Under the Hood)**
*   **Real-Time Engine:** WebSockets must be used for zero-latency message delivery, online status, and typing indicators. If WebSockets are unavailable, the system must fallback to Server-Sent Events (SSE).
*   **Security:** JWT-based authentication. API routes must be protected. All user inputs (especially search and chat) must be sanitized to prevent XSS.
*   **Rate Limiting:** OTP endpoints must be heavily rate-limited (e.g., max 3 OTP requests per number per 5 minutes) to prevent abuse.
*   **Pagination/Infinite Scroll:** Chat histories must load in chunks (e.g., 50 messages at a time) to ensure the UI remains snappy.
*   **Optimistic UI:** When a user sends a message, it should appear in the UI immediately while syncing with the server in the background.