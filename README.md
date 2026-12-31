<div align="center">
  <img src="assets/icon.png" alt="Mamatikos icon" width="120" />
  <h1>Mamatikos</h1>
  <p><b>Capsule stay website — animated landing page, reservations, member portal and admin dashboard.</b></p>
  <p>
    <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" alt="React 19" />
    <img src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white" alt="TypeScript" />
    <img src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4" />
    <img src="https://img.shields.io/badge/GSAP-animation-88CE02?logo=greensock&logoColor=black" alt="GSAP" />
    <img src="https://img.shields.io/badge/Supabase-Auth_%26_Postgres-3ECF8E?logo=supabase&logoColor=white" alt="Supabase" />
  </p>
  <p><a href="https://mamahtikos-private.vercel.app"><b>Live demo</b></a> ·
     <a href="https://drive.google.com/file/d/1E0nDivyrli6GE4vUJsXj7NexqxT09YjX/view">Promo video</a> ·
     <a href="https://drive.google.com/drive/folders/1VLENF0ZHetqrbLC875GfOS82SA9bC-Ap">Showcase folder</a></p>
</div>

> 🇮🇩 **Ringkasan:** Mamatikos adalah website penginapan kapsul dengan landing page beranimasi, form reservasi (demo), login email dan Google, portal member (booking dan poin keanggotaan), serta dasbor admin untuk kapsul, tamu, pembayaran, notifikasi dan pengaturan. Akses data dijaga di database: member hanya bisa melihat datanya sendiri, dan aksi admin diperiksa di server.

<p align="center"><img src="assets/promo.gif" alt="Mamatikos promo" width="760" /></p>

## Preview

| | | |
|:-:|:-:|:-:|
| <img src="assets/preview-1.png" width="260" alt="Landing" /><br>Landing | <img src="assets/preview-2.png" width="260" alt="Capsule interior" /><br>Capsule interior | <img src="assets/preview-3.png" width="260" alt="Gallery" /><br>Gallery |
| <img src="assets/preview-4.png" width="260" alt="Sign in" /><br>Sign in | <img src="assets/preview-5.png" width="260" alt="Member portal" /><br>Member portal | <img src="assets/preview-6.png" width="260" alt="Admin dashboard" /><br>Admin dashboard |

## About

The landing page is a front-end study based on the design of
[Capsules by Moyra](https://capsules.moyra.co). On top of it I built the product side: sign-in,
a member portal, an admin dashboard and the database rules that keep each guest's data private.

## Features

- **Animated landing page** — GSAP scroll animations, smooth scrolling and a capsule gallery.
- **Reservation form (demo)** — pick a capsule and dates, then continue by WhatsApp or email; the form does not save a booking.
- **Sign-in** — email and Google.
- **Member portal** — upcoming and past bookings, loyalty tier and points.
- **Admin dashboard** — capsules, guests, payments, notifications and site settings.
- **Data protection** — row-level security: members read only their own rows; admin actions are checked on the server.
- **Responsive** — works on phones and desktops.

## Tech stack

| Area | Technology |
|---|---|
| Web app | React 19, TypeScript, Vite |
| Styling & motion | Tailwind CSS 4, GSAP, Lenis |
| Data | Supabase (Auth, Postgres with row-level security) |
| Maps | Mapbox |
| Hosting | Vercel |

## Screenshots

| | | | | |
|:-:|:-:|:-:|:-:|:-:|
| <img src="assets/screenshots/01-landing-mobile.png" width="150" alt="Landing (mobile)" /><br>Landing | <img src="assets/screenshots/03-landing-more-mobile.png" width="150" alt="Capsules (mobile)" /><br>Capsules | <img src="assets/screenshots/05-auth-mobile.png" width="150" alt="Sign in (mobile)" /><br>Sign in | <img src="assets/screenshots/06-user-mobile.png" width="150" alt="Member portal (mobile)" /><br>Member portal | <img src="assets/screenshots/07-admin-mobile.png" width="150" alt="Admin (mobile)" /><br>Admin |

Screenshots use generated, fictional guests and bookings.

More images and the promo video: [Google Drive showcase folder](https://drive.google.com/drive/folders/1VLENF0ZHetqrbLC875GfOS82SA9bC-Ap).

## Documentation

- [Documentation](docs/README.md): features, platforms and how to try it
- [Changelog](CHANGELOG.md): what changed and when

## Source code

The source code is kept in a **private repository**. It is available on request for hiring and
technical review; please get in touch through GitHub.

<p align="center"><img src="assets/source/private-repo.png" width="760" alt="Private repository on GitHub" /><br><sub>The private repository on GitHub.</sub></p>

## Contact

Alvin Ahmad · GitHub [@qalvinahmad](https://github.com/qalvinahmad)

## License

© 2026 Alvin Ahmad. Shared for portfolio viewing only. The landing page design belongs to its original authors (Capsules by Moyra); no licence is granted to copy or reuse the app, its content or its assets.
