# 💬 RizzChat – Backend

The backend service for RizzChat, a real-time chat application built using Node.js, Express.js, MongoDB and Socket.IO.

It handles messaging communication, message storage, media uploads and communication between the frontend and backend.

## 🚀 Overview

RizzChat Backend provides the server-side functionality required by the RizzChat frontend.

It uses Express.js for HTTP endpoints, MongoDB for storing application data, Socket.IO for real-time communication and Cloudinary for media storage.

## ✨ Features

### 💬 Real-Time Messaging

- Establishes real-time connections using Socket.IO.
- Receives messages from connected clients.
- Broadcasts messages to connected users.
- Stores messages in MongoDB.
- Provides previously stored message history.

### 📁 Media Management

- Uploads files through an HTTP endpoint.
- Uses Multer for handling multipart file uploads.
- Uses Cloudinary for cloud-based media storage.
- Retrieves uploaded file records.
- Supports deleting uploaded media records.

### ⚙️ Backend Functionality

- REST API endpoints using Express.js.
- MongoDB database integration.
- Cross-Origin Resource Sharing (CORS).
- Environment variable management using dotenv.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| Express.js | Backend framework |
| MongoDB | Database |
| Socket.IO | Real-time communication |
| Cloudinary | Media storage |
| Multer | File upload handling |
| CORS | Cross-origin communication |
| dotenv | Environment configuration |

## 📂 Project Structure

```text
Rizzchat-BE1/
│
├── config/
│   ├── db.js
│   └── cloudinary.js
│
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
├── server.js
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

- Node.js
- npm
- MongoDB database
- Cloudinary account
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Manasvi1708/Rizzchat-BE1.git
```

### 2. Navigate to the Project

```bash
cd Rizzchat-BE1
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory.

Use the following configuration:

```env
MONGO_URL=your_mongodb_connection_string

CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
```

Replace the placeholder values with your own credentials.

The repository includes an `.env.example` file showing the required configuration variables.

**Important:** Never upload your actual `.env` file, database credentials or Cloudinary secrets to GitHub.

### 5. Start the Backend Server

For normal execution:

```bash
npm start
```

For development:

```bash
npm run dev
```

The backend server runs at:

```text
http://localhost:3000
```

## 🔌 API Endpoints

The following HTTP endpoints are implemented in the current server.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/upload` | Uploads a file and stores its metadata |
| GET | `/files` | Retrieves uploaded file records |
| DELETE | `/delete/:id` | Deletes an uploaded file record and its Cloudinary asset |

### File Upload

```http
POST /upload
```

Multipart form-data fields:

| Field | Description |
|---|---|
| `file` | File to upload |
| `username` | Username associated with the upload |
| `caption` | Caption for the uploaded file |

### Retrieve Uploaded Files

```http
GET /files
```

Returns the uploaded file records from MongoDB.

### Delete Uploaded File

```http
DELETE /delete/:id
```

Uses the MongoDB document ID to identify the file record.

## ⚡ Socket.IO Events

The backend currently supports the following Socket.IO events:

| Event | Type | Description |
|---|---|---|
| `connection` | Server event | Handles a new client connection |
| `getHistory` | Client to server | Requests stored message history |
| `history` | Server to client | Returns previously stored messages |
| `message` | Client to server | Receives a new message |
| `message` | Server to clients | Broadcasts a message to connected clients |
| `disconnect` | Server event | Handles client disconnection |

### Messaging Workflow

1. A client connects to the Socket.IO server.
2. The client requests message history using `getHistory`.
3. The server retrieves stored messages from MongoDB.
4. The server sends the history through the `history` event.
5. A client sends a new message through the `message` event.
6. The backend stores the message and broadcasts it to connected clients.

## 🔗 Frontend Integration

**Frontend Repository:**  
https://github.com/Manasvi1708/Rizzchat-FE1

The frontend uses React, Axios and Socket.IO Client to communicate with this backend.

Make sure both applications are configured with the correct backend URL.

## 🔮 Future Enhancements

- User authentication and authorization.
- Private and group conversations.
- Message delivery and read indicators.
- Improved input validation.
- Centralized error handling.
- Better file-upload validation.
- Rate limiting and stronger API security.
- Improved database indexing and performance.
- Automated backend testing.

## 👩‍💻 Author

**Manasvi Mahesh Gome**

Computer Engineering Student

GitHub: [@Manasvi1708](https://github.com/Manasvi1708)

## 📄 License

Developed for educational and learning purposes.
