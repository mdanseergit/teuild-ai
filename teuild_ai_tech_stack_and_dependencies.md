# Teuild AI — Tech Stack & Dependencies

# 🚀 Core Technology Stack

| Category | Technology |
|---|---|
| Frontend Framework | React 18 |
| Build Tool | Vite |
| Styling | Vanilla CSS + CSS Custom Properties |
| State Management | React Context API |
| Animations | Pure CSS + requestAnimationFrame |
| Particle Engine | HTML5 Canvas |
| Charts & Metrics | SVG + CSS |
| Icons | Lucide React |
| Code Highlighting | react-syntax-highlighter |
| Utility Functions | clsx |
| Fonts | Inter |
| Deployment | Vercel / Netlify |

---

# 📦 Main Dependencies

## Core Dependencies

```bash
npm install react react-dom
```

## Routing

```bash
npm install react-router-dom
```

## Icons

```bash
npm install lucide-react
```

## Syntax Highlighting

```bash
npm install react-syntax-highlighter
```

## Utility Helpers

```bash
npm install clsx
```

## Optional Animation Library (If Needed Later)

```bash
npm install framer-motion
```

---

# 🛠️ Development Dependencies

## Vite + React

```bash
npm install -D vite @vitejs/plugin-react
```

## ESLint

```bash
npm install -D eslint eslint-plugin-react eslint-plugin-react-hooks eslint-plugin-react-refresh
```

---

# 📁 Recommended package.json

```json
{
  "name": "teuild-ai",
  "private": true,
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "clsx": "^2.1.1",
    "lucide-react": "^0.453.0",
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "react-router-dom": "^6.28.0",
    "react-syntax-highlighter": "^15.6.1"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.3.3",
    "eslint": "^9.13.0",
    "eslint-plugin-react": "^7.37.2",
    "eslint-plugin-react-hooks": "^5.0.0",
    "eslint-plugin-react-refresh": "^0.4.14",
    "vite": "^5.4.10"
  }
}
```

---

# 🧠 Why This Stack?

## React + Vite
- Extremely fast development experience
- Instant hot module reload
- Lightweight SPA architecture
- Perfect for animation-heavy dashboards
- Easier deployment and maintenance

## Vanilla CSS
- Full control over futuristic UI
- Better performance than heavy UI frameworks
- Easier custom animation systems
- Advanced glassmorphism support
- Minimal bundle size

## Canvas + SVG
- Smooth particle rendering
- High-performance visualizations
- Real-time pipeline animations
- Fully customizable charts and graphs

## React Context API
- Lightweight state management
- No Redux complexity
- Perfect for orchestration state sharing

---

# 🌌 Planned Future Integrations

## AI APIs
- OpenAI API
- Anthropic Claude API
- Google Gemini API
- Local LLM Support

## Backend
- Node.js
- Express.js
- WebSocket Streaming
- Redis Cache
- PostgreSQL

## Deployment & Infra
- Docker
- Kubernetes
- Vercel
- AWS
- Cloudflare

---

# ⚡ Performance Goals

| Metric | Target |
|---|---|
| First Load | < 2s |
| Animation FPS | 60 FPS |
| Lighthouse Score | 90+ |
| Bundle Size | Minimal |
| Runtime Performance | Smooth Real-Time UI |

---

# 🔥 Recommended VS Code Extensions

- ES7+ React Snippets
- Prettier
- ESLint
- Error Lens
- Tailwind CSS IntelliSense (optional)
- GitLens
- Thunder Client

---

# 🖥️ Recommended System Requirements

## Development
- Node.js 18+
- npm 9+
- 16GB RAM Recommended
- Modern Browser

## Browser Support
- Chrome
- Edge
- Brave
- Firefox

---

# 📌 Final Notes

Teuild AI is intentionally built with a frontend-first architecture.

The current system focuses on:
- Visual orchestration
- Compiler simulation
- AI routing visualization
- Token analytics
- Immersive futuristic UI/UX

Real AI backend orchestr