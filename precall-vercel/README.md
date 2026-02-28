# PreCall

Never walk into a phone call unprepared again.

## Deploy to Vercel

### 1. Push to GitHub

```bash
git init
git add .
git commit -m "PreCall v1"
git remote add origin https://github.com/YOUR_USERNAME/precall.git
git push -u origin main
```

### 2. Deploy on Vercel

1. Go to [vercel.com/new](https://vercel.com/new)
2. Import your `precall` repo
3. In **Settings → Environment Variables**, add:

   | Name | Value |
   |------|-------|
   | `ANTHROPIC_API_KEY` | `sk-ant-...` (your key from [console.anthropic.com](https://console.anthropic.com)) |

4. Click **Deploy**

That's it. You'll get a URL like `https://precall-xyz.vercel.app`.

### 3. Add to phone home screen

**iPhone:** Open the URL in Safari → Share → "Add to Home Screen"  
**Android:** Open in Chrome → ⋮ menu → "Add to Home Screen"

It'll launch like a native app with no browser chrome.

## Project Structure

```
precall/
├── api/
│   └── generate.js       ← Vercel serverless function (proxies Claude API)
├── public/
│   ├── index.html         ← The full app (single file)
│   └── manifest.json      ← PWA manifest
├── vercel.json            ← Routing config
├── package.json
└── README.md
```

## How it works

1. User types a call scenario ("Calling my insurance about a denied claim")
2. Frontend sends POST to `/api/generate`
3. Serverless function calls Claude API with the full domain-knowledge system prompt
4. Claude returns a structured JSON briefing
5. Frontend renders it as an interactive prep document
6. User tracks outcome after the call (Resolved / Callback / Got Nowhere)

API key stays server-side in the Vercel function — never exposed to the client.

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `ANTHROPIC_API_KEY` | Yes | Your Anthropic API key |

## Cost

- **Vercel:** Free tier covers thousands of requests/month
- **Claude API:** ~$0.02 per briefing (~1,700 input + 800 output tokens on Sonnet)
- At 100 briefings/month: ~$2/month total
