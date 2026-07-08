**Epic 1: Authentication & User Management**
*   *Story 1.1:* Implement Supabase OAuth for Google, Facebook, and Twitter.
*   *Story 1.2:* Implement Email OTP login using Supabase Auth.
*   *Story 1.3:* Create the DB Schema for unverified/verified mobile users.
*   *Story 1.4:* Build the Node.js round-robin SMS dispatcher using at least 3 API providers.
*   *Story 1.5:* Create the UI for OTP input (with auto-focus and paste-to-fill features).

**Epic 2: UI/UX (The VS Code Experience)**
*   *Story 2.1:* Setup the base layout grid (Activity Bar, Sidebar, Main Chat Area, Right Panel).
*   *Story 2.2:* Implement a global Dark/Light theme toggle.
*   *Story 2.3:* Create reusable UI components (Buttons, Inputs, Modals, Avatars, Badges).
*   *Story 2.4:* Ensure the layout is responsive (collapsible sidebars on mobile screens).

**Epic 3: Real-Time Messaging & Files**
*   *Story 3.1:* Setup real-time connections using Socket.io (with WebSocket and SSE fallback) between Node.js and Client.
*   *Story 3.2:* Build the 1-on-1 chat interface (Message bubbles, timestamp).
*   *Story 3.3:* Implement file upload to Supabase Storage with drag-and-drop support.
*   *Story 3.4:* Build file preview components for Images, Videos, and PDFs inside the chat window.

**Epic 4: Chatrooms & Permissions**
*   *Story 4.1:* Allow users to create groups (Name, Description, Avatar).
*   *Story 4.2:* Build the "Request to Join" workflow and DB tables.
*   *Story 4.3:* Create an Admin dashboard inside the chatroom's right panel to approve/reject requests.
*   *Story 4.4:* Implement roles (Admin vs Member) for chatroom actions.

**Epic 5: Search & Privacy**
*   *Story 5.1:* Build the global search engine querying the Supabase DB.
*   *Story 5.2:* Create the Settings UI for Privacy toggles (Mobile, City, State visibility).
*   *Story 5.3:* Implement backend logic to mask private data in search results based on user settings.