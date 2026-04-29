# AI Real-Time Chat

AI-powered real-time group chat with Google OAuth, Socket.IO, Gemini AI reply suggestions, and Razorpay premium unlock.

## Features
- Google OAuth login (NextAuth.js)
- Real-time chat via Socket.IO (single global room)
- AI "Suggest Reply" powered by Gemini 1.5 Flash (premium-gated)
- Razorpay payment flow — ₹99 to unlock AI features
- Real-time UI update via WebSocket when payment succeeds

## Tech Stack
| Layer | Tech |
|---|---|
| Frontend | Next.js 15 (App Router, JavaScript) |
| Backend | Node.js + Express |
| Real-time | Socket.IO |
| Auth | NextAuth.js + Google OAuth |
| AI | Google Gemini 1.5 Flash |
| Payments | Razorpay |

## Local Setup

### Prerequisites
- Node.js 18+
- Google OAuth credentials ([console.cloud.google.com](https://console.cloud.google.com))
- Gemini API key ([aistudio.google.com](https://aistudio.google.com/app/apikey))
- Razorpay test keys ([dashboard.razorpay.com](https://dashboard.razorpay.com/app/keys))

### 1. Clone & install

```bash
git clone <repo-url>
cd task

# Backend
cd backend && npm install
cd ../frontend && npm install
```

### 2. Environment Variables

**Backend** — copy `backend/.env.example` to `backend/.env` and fill in:
```
PORT=4000
NEXTAUTH_SECRET=<same 32-char secret as frontend>
FRONTEND_URL=http://localhost:3000
GEMINI_API_KEY=<your key>
RAZORPAY_KEY_ID=<your key>
RAZORPAY_KEY_SECRET=<your secret>
```

**Frontend** — copy `frontend/.env.local.example` to `frontend/.env.local` and fill in:
```
GOOGLE_CLIENT_ID=<your id>
GOOGLE_CLIENT_SECRET=<your secret>
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=<same 32-char secret as backend>
NEXT_PUBLIC_BACKEND_URL=http://localhost:4000
```

Generate a secret: `openssl rand -base64 32`

### 3. Google OAuth Redirect URIs
In Google Cloud Console, add:
- `http://localhost:3000/api/auth/callback/google`

### 4. Run

```bash
# Terminal 1 — Backend
cd backend && npm run dev

# Terminal 2 — Frontend
cd frontend && npm run dev
```

Visit [http://localhost:3000](http://localhost:3000)

## Deployment

### Backend → Render
1. Create a new Web Service, connect your GitHub repo
2. Set **Root Directory**: `backend`
3. Set **Start Command**: `node src/index.js`
4. Add environment variables (same as `.env` but with production values)
5. Set `FRONTEND_URL` to your Vercel deployment URL

### Frontend → Vercel
1. Connect your GitHub repo, set **Root Directory**: `frontend`
2. Add environment variables:
   - `NEXTAUTH_URL` = your Vercel URL (e.g. `https://your-app.vercel.app`)
   - `NEXT_PUBLIC_BACKEND_URL` = your Render URL
   - All other vars from `.env.local.example`
3. In Google Cloud Console, add the production callback URL:
   - `https://your-app.vercel.app/api/auth/callback/google`

## Project Structure

```
task/
├── frontend/
│   ├── app/
│   │   ├── page.js                          # Landing + login
│   │   ├── chat/
│   │   │   ├── page.js                      # Server component (auth guard)
│   │   │   └── ChatRoomClient.js            # Client wrapper
│   │   └── api/auth/
│   │       ├── [...nextauth]/route.js       # NextAuth handler
│   │       └── session-token/route.js       # Raw JWT for socket auth
│   ├── components/
│   │   ├── ChatRoom.js                      # Main class component
│   │   ├── MessageList.js                   # Class component
│   │   ├── MessageInput.js                  # Class component
│   │   ├── PaymentButton.js                 # Class component
│   │   └── Providers.js                     # SessionProvider wrapper
│   └── lib/
│       ├── SocketService.js                 # Class: socket.io-client singleton
│       └── PaymentService.js                # Class: Razorpay checkout flow
└── backend/
    └── src/
        ├── index.js                          # class Server
        ├── classes/
        │   ├── UserStore.js                  # In-memory user/premium store
        │   ├── SocketManager.js              # WebSocket events
        │   ├── GeminiService.js              # Gemini AI
        │   └── RazorpayService.js            # Payments
        └── routes/
            ├── payment.js                    # /api/payment/*
            └── ai.js                         # /api/ai/*
```
