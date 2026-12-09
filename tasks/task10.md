# 🚀 Task 10: DropLive — Real-Time Media & Notification Hub
## Focal X - Node.js Bootcamp (V11)
**Period:** 09/12/2026 – 16/12/2026  
**Focus:** File Management, Selected Integrations, WebSockets (Socket.IO) & Simple AI-Built Frontend (Vibe Coding)

---

## 1. Project Overview

**DropLive** is a lightweight, real-time media sharing and notification board. Users can upload files/images, see instant live updates across all connected browsers, trigger third-party service integrations, and interact through a clean frontend generated with a free AI tool.

---

## 2. Core Requirements

### 1. File Management (`Multer` + `Cloudinary`)
- Configure `multer` middleware with file-type filtering (e.g., `jpeg/png/webp`) and file-size limits (e.g., 5MB).
- Upload files to **Cloudinary** and store both `secure_url` and `public_id` in MongoDB.
- Implement `DELETE /api/items/:id` to delete the document from MongoDB **and** delete the asset from Cloudinary via `public_id`.
- Support replacing an existing file cleanly when updating an item.

### 2. Selected Integration (Choose at least 1–2)
- **Resend (Email):** Send a welcome email on signup or a notification email when a new file is uploaded.
- **Axios + Public API:** Fetch live data from an external public API (e.g., quotes, weather, currency rates) and attach/display it in the app.
- **Sentry (Error Monitoring):** Integrate Sentry to capture and track unhandled server errors.

### 3. Real-Time Communication (`WebSocket` / `Socket.IO`)
- Attach `socket.io` to the HTTP server alongside Express.
- Broadcast the live count of connected users (`online_users`).
- Emit real-time events on file creation (`item_created`) and deletion (`item_deleted`) so connected clients update automatically without refreshing.

### 4. Simple Frontend via Free AI Tool (Vibe Coding)
- Use a **free AI tool** of your choice (e.g., **ChatGPT**, **Google Gemini**, **Claude**, **v0.dev**, **Bolt.new**, or **Lovable**) to generate a simple frontend.
- Keep it simple (e.g., static HTML/CSS/JS served from `public/` or a minimal React page).
- Features required in the UI:
  1. Upload a file with title & description using `FormData`.
  2. Display uploaded files/items in a feed or gallery.
  3. Show live WebSocket updates and online user count via `socket.io-client`.
  4. Display output/feedback from your selected integration.

---

## 3. Suggested Project Structure

```text
src/
├── config/
│   ├── db.js                   # MongoDB connection
│   ├── cloudinary.js           # Cloudinary SDK setup
│   └── socket.js               # Socket.IO initialization
├── middlewares/
│   ├── upload.js               # Multer config & file filter
│   └── errorHandler.js         # Global error handler (+ Sentry optional)
├── models/
│   └── Item.js                 # { title, description, fileUrl, publicId, extraData }
├── controllers/
│   └── itemController.js       # Upload, get all, delete, emit socket events
├── routes/
│   └── itemRoutes.js           # /api/items
├── services/
│   └── integrationService.js   # Resend email or Axios public API helper
public/                         # Simple AI-generated frontend (index.html, app.js, style.css)
└── server.js                   # Express + HTTP server + Socket.IO
```

---

## 4. Bonus Challenges (Optional)
- Deploy the full-stack project on **Render**.
- Combine both **Resend** and **Axios Public API** in one workflow.
- Add real-time reactions (Like/Heart) synced across all connected users via Socket.IO.
