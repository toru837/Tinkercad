# 🧠 ThinkFirst Docs AI

> An AI-powered document workspace that helps users understand, question, and analyze information through structured thinking tools instead of traditional AI chat.

## Overview

ThinkFirst Docs AI transforms document reading into an active learning experience. Users can upload a PDF or text document, select any passage, and apply AI-powered lenses to gain deeper insights, simplify complex ideas, challenge assumptions, and extract key information.

The goal is not to generate answers, but to improve understanding and critical thinking.

---

## ✨ Features

### 📄 Document Workspace

* Upload PDF and TXT documents
* Automatic document parsing
* Section-based navigation
* Editable document view

### 🔍 AI Lenses

| Lens        | Purpose                                           |
| ----------- | ------------------------------------------------- |
| 💡 Explain  | Clarifies meaning and context                     |
| ✂️ Simplify | Converts complex text into plain language         |
| ⚡ Challenge | Generates critical questions and counterarguments |
| 🔭 Expand   | Explores deeper implications and perspectives     |
| 📌 Extract  | Summarizes key points and assumptions             |

### 📝 Productivity Features

* Text selection toolbar
* Notes and annotations
* Dark / Light mode
* Responsive interface

---

## 🏗️ Architecture

```text
Document Upload
       ↓
Document Parsing
       ↓
Text Selection
       ↓
AI Lens Processing
       ↓
Structured Insights
```

---

## 🛠️ Tech Stack

### Frontend

* Next.js 14 (App Router)
* React
* TypeScript
* CSS Modules

### Backend

* Next.js API Routes
* OpenAI API

### Document Processing

* pdf-parse
* Custom text chunking engine

### Deployment

* Vercel

---

## 🚀 Local Setup

```bash
git clone <your-repo-url>
cd thinkfirst-docs-ai
npm install
```

Create `.env.local`

```env
OPENAI_API_KEY=your_api_key
```

Run locally:

```bash
npm run dev
```

Open:

```text
http://localhost:3000
```

---

## 📂 Project Structure

```text
app/
├── api/
├── workspace/
├── page.tsx

components/
├── DocumentEditor
├── FloatingToolbar
├── LensPanel
├── NotesPanel

lib/
├── lensPrompts
├── textChunker
```

---

## 🎯 Current Focus

* Improving document understanding workflows
* Enhancing AI lens quality
* Better note-taking and organization
* Faster document processing
* Improved user experience

---

## 👨‍💻 Author

**Uttam Rathore**
B.Tech, Electronics & Communication Engineering
MNIT Jaipur

---

🚧 **Work in Progress:** ThinkFirst Docs AI is actively being developed, and new features and improvements are being added regularly.
