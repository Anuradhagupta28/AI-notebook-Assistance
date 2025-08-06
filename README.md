# AI Notebook Assistance 📚🤖

A full-stack application that allows users to upload PDF documents and interact with them through an AI-powered chat interface. Users can ask questions about their documents and receive intelligent responses with citations.

## 🚀 Features

- Upload and view PDF files
- Chat with AI about document content
- Clickable citations with page references
- Fast, real-time responses
- Chat history and context retention

## 🛠️ Tech Stack

**Frontend:** React + TypeScript, React Router, Styled Components
**Backend:** Node.js, Express, Multer, OpenAI
**Database:** MongoDB with GridFS

## 🧱 Folder Structure

```
ai-pdf-assistant/
├── client/   // React frontend
└── server/    // Node.js backend
```

## ⚙️ Setup

### Backend

```bash
npm install
```

Start backend:

```bash
node index.js
```

### Frontend

```bash
cd ../client
npm install
```

Start frontend:

```bash
npm start
```

## 🔌 API Endpoints

- `POST /api/upload/pdf` – Upload PDF
- `POST /api/chat` – Ask question about PDF

## 📝 Usage

1. Upload a PDF
2. Ask questions in chat
3. View answers with page citations

## 🚀 Deployment

- **Frontend:** Netlify (`npm run build`)
- **Backend:** Render
- **Database:** MongoDB Atlas
