<div align="center">
  <h1>🚀 Secure File Sharing Platform</h1>
  <p>A high-performance, full-stack file sharing and storage solution built with the modern PERN stack.</p>
</div>

<br />

## 📖 Description

This project is a complete File Sharing and Storage platform designed to simulate core features of services like Google Drive or Dropbox. It allows users to securely upload, organize (via nested folders), and share files with granular permissions. 

Built with scalability and security in mind, the system uses a **Recursive Folder Hierarchy** stored in a relational database, **JWT-based Authentication**, and supports both **Local Storage** and **Cloudinary** for file blobs.

---

## ✨ Key Features

* 🔐 **Secure Authentication:** JWT-based login, registration, and session management with bcrypt password hashing.
* 📁 **Hierarchical Storage System:** Create nested folders with no depth limits using self-referencing SQL relationships.
* ⬆️ **Robust File Uploads:** Supports large file uploads using Multer streams, with options for Local disk storage or Cloudinary integration.
* 🤝 **Granular Sharing & Access Control:**
  * Share files/folders with specific registered users.
  * Generate secure **Public Links** for unauthenticated access.
  * Recursive permission inheritance (accessing a parent folder grants access to its children).
* 🛡️ **Input Validation:** Strict payload validation using Zod schemas.

---

## 🏗️ System Architecture & Data Flow

### 1. File Upload Flow
```mermaid
sequenceDiagram
    participant User
    participant React UI
    participant Express API
    participant Storage (Local/Cloud)
    participant MySQL DB

    User->>React UI: Select File & Upload
    React UI->>Express API: POST /api/files/upload (multipart/form-data)
    Express API->>Express API: Verify JWT & Parent Folder Permissions
    Express API->>Storage (Local/Cloud): Stream File Data
    Storage (Local/Cloud)-->>Express API: Return File URL/Path
    Express API->>MySQL DB: Insert new FileItem Record
    MySQL DB-->>Express API: Confirm Save
    Express API-->>React UI: 201 Created (File Details)
    React UI-->>User: Show Uploaded File
```

### 2. Recursive Access Control Flow
```mermaid
graph TD
    A[User requests File/Folder] --> B{Is user the Owner?};
    B -- Yes --> C[Grant Access];
    B -- No --> D{Is file explicitly shared with User?};
    D -- Yes --> C;
    D -- No --> E{Does User have access to ANY Parent Folder?};
    E -- Yes --> C;
    E -- No --> F{Is the File marked Public?};
    F -- Yes --> C;
    F -- No --> G[Deny Access - 403 Forbidden];
```

---

## 💻 Tech Stack

**Frontend Layer**
- React 19 (Hooks, Context API)
- Vite (Build Tool)
- Tailwind CSS (Styling)
- React Router DOM
- Axios

**Backend & Infrastructure Layer**
- Node.js & Express.js
- MySQL & Sequelize ORM
- Multer (File Handling)
- JWT & bcryptjs (Security)
- Zod (Validation)

---

## 🚀 Getting Started

### Prerequisites
- Node.js (v18+)
- MySQL (v8.0+)

### 1. Database Setup
Create a new MySQL database for the project:
```sql
CREATE DATABASE file_sharing_platform;
```

### 2. Backend Setup
```bash
cd server
npm install

# Setup Environment Variables
cp .env.example .env
```
*Edit the `.env` file and update `DB_PASSWORD` with your local MySQL password.*

```bash
# Start the server (runs on port 2100)
npm run dev
```

### 3. Frontend Setup
Open a new terminal:
```bash
cd client
npm install

# Start the React app (runs on port 5173)
npm run dev
```

---

## 🔗 Core API Reference

| Endpoint | Method | Description | Auth Required |
|----------|--------|-------------|---------------|
| `/api/auth/register` | `POST` | Register a new user account | ❌ |
| `/api/auth/login` | `POST` | Authenticate and get JWT | ❌ |
| `/api/files/upload` | `POST` | Upload a new file (Form-Data) | ✅ |
| `/api/files/folder` | `POST` | Create a new nested directory | ✅ |
| `/api/files/:id/share` | `POST` | Share a file with specific users | ✅ |
| `/api/files/:id/public`| `POST` | Generate a public sharing link | ✅ |

---

<div align="center">
  <i>Designed and developed by Kunal Bhatia</i>
</div>
