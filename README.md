# QuickAI
QuickAI is a full-stack application that provides a suite of powerful AI-driven tools for content creation. It enables users to generate high-quality articles, create catchy blog titles, produce stunning images from text prompts, and get AI-powered reviews for their resumes. The platform also features a community hub where users can share and discover AI-generated images.

## ✨ Features

*   **User Authentication:** Secure and seamless sign-up/sign-in functionality powered by Clerk.
*   **AI Article Writer:** Generate well-structured articles on any topic, with options for different lengths (short, medium, long).
*   **Blog Title Generator:** Create engaging and optimized blog titles based on keywords and categories.
*   **AI Image Generation:** Produce unique images from textual descriptions, offering various artistic styles like Realistic, Anime, and 3D.
*   **Resume Reviewer:** Upload a PDF resume to receive AI-based analysis and constructive feedback.
*   **Personal Dashboard:** A centralized space for users to view and manage all their recent creations.
*   **Community Hub:** An interactive space to browse, like, and get inspired by images created and published by other users.
*   **Subscription Tiers:** Differentiates between Free and Premium plans, with usage limits for free users and exclusive features (like image generation and resume review) for premium subscribers.

## 🛠️ Technology Stack

*   **Frontend:**
    *   **Framework/Library:** React.js, Vite
    *   **Styling:** Tailwind CSS
    *   **Routing:** React Router DOM
    *   **State Management/Auth:** Clerk
    *   **HTTP Client:** Axios
*   **Backend:**
    *   **Framework:** Node.js, Express.js
    *   **AI Models:** Google Gemini (via OpenAI-compatible API) for text generation, ClipDrop API for image generation.
    *   **Database:** Neon (Serverless Postgres)
    *   **Cloud Services:** Cloudinary for image storage.
    *   **Authentication:** Clerk (Backend SDK)
    *   **Middleware:** CORS, Multer (for file uploads)
*   **Deployment:** Vercel

## 🚀 Getting Started

To get a local copy up and running, follow these simple steps.

### Prerequisites

*   Node.js (v18 or higher)
*   npm, yarn, or pnpm

### Installation & Setup

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/arnavcs027/QuickAI.git
    cd QuickAI
    ```

2.  **Install backend dependencies and run the server:**
    ```bash
    cd server
    npm install
    npm run server
    ```
    The server will start on the port specified in your `server/.env` file (e.g., `http://localhost:3000`).

3.  **Install frontend dependencies and run the client:**
    Open a new terminal window.
    ```bash
    cd client
    npm install
    npm run dev
    ```
    The client will start, typically on `http://localhost:5173`.

## 📂 Project Structure

The project is organized as a monorepo with two main directories:

```
/
├── client/       # React frontend application (Vite)
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   └── pages/
│   └── ...
└── server/       # Node.js Express backend API
    ├── configs/    # Database, Cloudinary, Multer configurations
    ├── controllers/ # Request handling logic
    ├── middlewares/ # Authentication middleware
    ├── routes/      # API routes
    ├── server.js    # Main server entry point
    └── ...
```

## 🔐 API Endpoints

The backend exposes the following API endpoints, all prefixed with `/api`. Authentication is required for all routes.

*   `POST /ai/generate-article`: Generates a long-form article.
*   `POST /ai/generate-blog-title`: Generates blog titles.
*   `POST /ai/generate-image`: Generates an image using the ClipDrop API.
*   `POST /ai/resume-review`: Accepts a PDF file and returns an AI-powered review.
*   `GET /user/get-user-creations`: Fetches all creations for the currently authenticated user.
*   `GET /user/get-published-creations`: Fetches all publicly shared creations for the community page.
*   `POST /user/toggle-like-creation`: Adds or removes a like from a creation.
