# PDF Insight

AI-powered PDF analysis and chat application built with React, FastAPI, and Google Gemini AI.

## Features

- 🔐 **Clerk Authentication** - Secure user authentication with email, Google, and more
- 📄 **PDF Upload & Analysis** - Upload PDFs up to 50MB and analyze them with AI
- 💬 **Intelligent Chat** - Ask questions about your PDFs and get AI-powered answers
- 📚 **Document Library** - Manage multiple PDF documents
- 💾 **Chat History** - Save and resume conversations
- 📤 **Export** - Export chats as Markdown or PDF
- 🌓 **Dark Mode** - Beautiful dark mode support
- ⚡ **Fast & Responsive** - Built with modern technologies

## Tech Stack

### Frontend
- React 18 + TypeScript
- Vite
- Tailwind CSS
- Framer Motion
- Clerk Authentication
- React Router
- Zustand (state management)
- Axios

### Backend
- FastAPI
- Python 3.11+
- Google Gemini AI
- ChromaDB (vector database)
- Sentence Transformers
- PyPDF2

## Deployment

See [DEPLOYMENT.md](DEPLOYMENT.md) for detailed deployment instructions to Vercel.

## Environment Variables

### Backend
- `GEMINI_API_KEY` - Your Google Gemini API key

### Frontend
- `VITE_CLERK_PUBLISHABLE_KEY` - Your Clerk publishable key
- `VITE_API_URL` - Backend API URL

---

Built with ❤️ using React, FastAPI, and Google Gemini AI
