# Railway Deployment

Push the contents of this folder to GitHub, then create a Railway service from that repository.

Build command:
`npm run build`

Start command:
`npm start`

Railway supplies `PORT` automatically.

Set Railway Variables:
- NODE_ENV=production
- MONGODB_URI=<MongoDB Atlas connection string>
- JWT_SECRET=<strong random secret>
- CLIENT_ORIGIN=<your frontend URL>
- LLM_API_KEY=<server-side AI key, if required>
- LLM_PROVIDER=<provider, if required>

Generate a Railway public domain and test:
`https://YOUR-RAILWAY-DOMAIN/health`

Never commit `.env` or API keys.
