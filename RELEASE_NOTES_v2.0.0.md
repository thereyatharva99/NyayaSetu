# Release Notes: NyayaSetu Version 2.0.0

**Release Date:** August 5, 2026

We are thrilled to announce the official release of NyayaSetu v2.0.0! This release marks a massive architectural shift from a prototyping monolith to a highly scalable, decoupled, production-ready application.

## 🌟 Highlights

- **Decoupled Architecture:** NyayaSetu now features a complete separation of concerns. The frontend is a static React Single Page Application (SPA) compiled via Vite, and the backend is a robust Express.js REST API.
- **"Stitch" Design System:** The entire UI has been rewritten using TailwindCSS to implement the "Stitch" visual language—providing an accessible, modern, and highly responsive user experience.
- **Production Ready Infrastructure:** Hardened security middlewares, optimized MongoDB indexing, and native support for Vercel/Render deployments.

## 🚀 New Features

- **Admin Portal:** A fully functional dashboard for system administrators to track user engagement, monitor document queues, and assess API health.
- **Dynamic Analysis Viewer:** An interactive, split-pane document viewer that maps Gemini AI's JSON outputs directly to the original document text.
- **Legal Dictionary integration:** Context-aware legal terminology definitions accessible directly within the analysis view.
- **Document Management:** Advanced sorting, filtering, and pagination on the User Dashboard for managing historical document uploads.

## 🛠 Architecture Improvements

- Migrated from legacy HTML/Vanilla JS templates to a modular React 19 component tree.
- Abstracted all API communications into a centralized `apiClient.js` with exponential backoff and retry logic.
- Implemented robust global state management using React Context (`AuthContext`).

## 🔒 Security Improvements

- Integrated `helmet` to set secure HTTP headers.
- Implemented `express-mongo-sanitize` and `xss-clean` to prevent injection attacks.
- Activated strict IP-based rate limiting across all API ingress points.
- Patched a critical brute-force vulnerability by properly enforcing `authLimiter` on the `/api/auth` routes.
- Eliminated all legacy "dummy" credentials and hardcoded secrets from the codebase.

## ⚡ Performance Improvements

- Implemented `React.memo` and `useCallback` on high-frequency components (like `DocumentCard`) to prevent unnecessary DOM re-renders.
- Enforced strict MongoDB compound indexes on `user` and `createdAt` to optimize document retrieval queries.
- Ensured frontend bundle tree-shaking via Vite, resulting in a highly optimized `dist` output.

## 🚧 Known Limitations

- Real-time WebSockets are not yet implemented for the background job queue (currently relying on frontend polling).
- The "Share" button on the Document Analysis page currently copies a static link; granular permission controls are planned for v2.1.

## 🔮 Future Plans

- **v2.1:** Implement Socket.io for real-time analysis progress bars.
- **v2.2:** Add support for `.docx` export of the generated summaries.
- **v3.0:** Introduce multi-document comparative analysis.
