# ITC.apk — APK Distribution Portal

![CI](https://github.com/bs21082010/ITC.apk/actions/workflows/ci.yml/badge.svg)
![License: MIT](https://img.shields.io/badge/License-MIT-22c55e.svg)
![Deploy: Vercel](https://img.shields.io/badge/Deploy-Vercel-0284c7.svg)

A static web portal backed by Supabase Storage (`apks` bucket) for publishing, managing, and downloading Android APK builds for **ITC**, **Coder99**, and **Digital Dormatry**.

## Pages
- `index.html` — Public APK download hub
- `coder99.html` — Coder99 app page
- `digital-dormatry.html` — Digital Dormatry app page
- `upload.html` — Release upload page
- `admin.html` — Admin management panel

## Configuration & Security Note
`config.js` contains the Supabase project URL and public `anon` key (intended for browser clients). Make sure **Row Level Security (RLS)** and strict Storage policies are enabled on your Supabase project so only authenticated admins can upload or delete APKs.

## License
MIT — see [LICENSE](LICENSE).
