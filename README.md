# Vweet

A Twitter-style social app built with Next.js, NextAuth, Prisma, and MongoDB.

## Requirements

- Node.js 20.9 or newer
- npm
- A MongoDB database (MongoDB Atlas works)

## Run locally

1. Install the locked dependencies:

   ```powershell
   npm ci
   ```

2. Create your local environment file:

   ```powershell
   Copy-Item .env.example .env.local
   ```

3. Edit `.env.local` and set `DATABASE_URL` to your MongoDB connection string.
   In MongoDB Atlas, create a database user and allow your development machine's
   IP address in Network Access.

4. Generate separate secrets for `NEXTAUTH_SECRET` and
   `NEXTAUTH_JWT_SECRET`:

   ```powershell
   node -e "console.log(require('node:crypto').randomBytes(32).toString('base64'))"
   ```

   Run the command twice and use one value for each secret. Keep `.env.local`
   private.

5. Sync the Prisma schema with the database:

   ```powershell
   npm run db:push
   ```

6. Start the development server:

   ```powershell
   npm run dev
   ```

   Open [http://localhost:3000](http://localhost:3000).

## Checks

```powershell
npm run lint
npm run typecheck
npm run build
```

The app needs a reachable MongoDB database for registration, authentication,
posts, and other API features.
