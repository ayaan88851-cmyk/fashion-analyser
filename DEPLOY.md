# Fassion Analyser Deployment

## Local Website

```bash
npm start
```

Then open:

```text
http://127.0.0.1:5173
```

For the alternate dev port:

```bash
npm run dev
```

Then open:

```text
http://127.0.0.1:5174
```

## Public Hosting

Deploy as a Node web service.

Build command:

```bash
npm install
```

Start command:

```bash
npm start
```

Health check:

```text
/health
```

No API key is required for the current version because the app gives detailed fashion guidance instead of generating AI images.
