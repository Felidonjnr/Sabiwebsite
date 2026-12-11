# Sabi Marketing Website

This repository contains the standalone Sabi public marketing website source package.

## Source package

Download `sabi-marketing-website.zip` from this repository and extract it. The runnable Vite project is in `sabi-marketing-website/website/`.

## Local development

```bash
cd sabi-marketing-website/website
npm install
npm run dev
```

## Production build

```bash
npm run build
```

For Vercel, set the Root Directory to `sabi-marketing-website/website`, Build Command to `npm run build`, and Output Directory to `dist`.

The Google Play and APK destinations are intentionally configurable and remain disabled until official release URLs are supplied. The marketing site is separate from the learner application.