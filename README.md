# scc-server-main

start server with pm2 in production

```bash
 pm2 start ts-node --name my-app -- -r tsconfig-paths/register src/index.ts
```

**Type:** Backend API server

## Tech stack

- TypeScript
- AWS S3
- bcrypt
- Express
- Firebase Admin
- JWT auth
- Multer uploads
- node-cron jobs
- Nodemailer
- PostgreSQL (pg)
- Razorpay payments
- Socket.IO
- Winston logging
- Zod validation
- dbmate migrations

## Project structure

```
commands/
db/
ecosystem.config.js
LICENSE
package-lock.json
package.json
README.md
scripts/
src/
todo.md
tsconfig.json
```

## Getting started

```bash
npm install
npm run dev
npm start
npm run build
```

## Environment variables

Create a `.env` file (never commit it). Variables from `.env.example`:

- `NODE_ENV`
- `SERVICE_NAME`
- `SERVER_PORT`
- `JWT_SECRET`
- `DB_HOST`
- `DB_PORT`
- `DB_NAME`
- `DB_USER`
- `DB_PASSWORD`
- `DB_SSL_MODE`
- `CONSOLE_LOG_LEVEL`
- `FILE_LOG_LEVEL`
- `SMTP_HOST`
- `SMTP_PORT`
- `SMTP_USER`
- `SMTP_PASSWORD`
- `RAZORPAY_KEY_ID`
- `RAZORPAY_KEY_SECRET`
- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `AWS_REGION`
- `AWS_S3_BUCKET`
- `DATABASE_URL`

## License

Proprietary. Copyright (c) 2026 One-x-agency. All rights reserved. See [LICENSE](LICENSE).
