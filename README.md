# Ticketr

Ticketr is a ticket marketplace Saas, built using NextJS and mainly Convex for the backend.
Users can create events, sell tickets to their events, or buy tickets from other users.

![screenshot.png](screenshot.png)

## Getting Started

### Environment Variables

Create a `.env.local` file with:

```bash
NEXT_PUBLIC_CONVEX_URL=your_convex_url
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_key
CLERK_SECRET_KEY=your_clerk_secret
STRIPE_SECRET_KEY=your_stripe_secret
STRIPE_WEBHOOK_SECRET=your_webhook_secret
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

### Installation

```bash
# Install dependencies
npm install

# Start the development server
npm run dev

# start Convex
npx convex dev
```