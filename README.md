# Incident Investigator

An AI-powered incident investigation tool that uses Claude to analyze AWS production incidents and generate structured postmortems.

Built as a prototype inspired by real-world AWS DevOps Agent problems — the kind of incidents that wake you up at 3am.

## What it does

Pick one of three pre-loaded incident scenarios (Lambda timeout cascade, RDS connection exhausted, ECS deployment regression), hit **Run AI Investigation**, and Claude returns:

- Incident classification
- Plain-English summary
- Root cause analysis with confidence scores
- Prioritized prevention actions (P1/P2/P3)
- Full postmortem draft ready to copy

## Running locally

```bash
npm install -g vercel   # if not already installed
vercel dev              # starts on http://localhost:3000
```

Set your API key in a local `.env` file:

```
ANTHROPIC_API_KEY=sk-ant-...
```

## Deploying to Vercel

```bash
vercel deploy --prod
```

## Setting the API key in Vercel

1. Go to your project in the Vercel dashboard
2. **Settings → Environment Variables**
3. Add `ANTHROPIC_API_KEY` with your key as the value
4. Redeploy for the variable to take effect
