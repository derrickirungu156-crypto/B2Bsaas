# AuditShield — Incident & Evidence Redaction Studio

The deployment-ready project package is **[AuditShield-deploy-ready.zip](./AuditShield-deploy-ready.zip)**. It contains the React + TypeScript + Vite + Tailwind + Zustand web app and Electron desktop app.

## Web deployment
1. Download and extract the ZIP.
2. Open a terminal in the extracted `auditshield` folder.
3. Run `npm install`, then `npm run build`.
4. Deploy the generated `dist/` directory to Vercel, Netlify, or Cloudflare Pages.

For Vercel / Netlify / Cloudflare Pages, use `npm run build` as the build command and `dist` as the output directory.

## Desktop build
In the extracted `auditshield` folder, run `npm install` and `npm run electron:build`. The installer is generated in `release/`. Build each platform on its matching OS.

## Validation status
- Electron main-process syntax check: passed.
- FFmpeg Gaussian-blur filter smoke test: passed against a generated sample video.
- Full TypeScript/Vite production build: not yet verified in this environment because npm dependency installation timed out. The included GitHub Actions workflow performs that check after push.

## Evidence-handling notice
AuditShield is a starter application, not a certified forensic product. Its face/plate action inserts a sample mask; it does not automatically detect or track faces or plates. Review all redactions frame-by-frame and preserve original evidence independently.
