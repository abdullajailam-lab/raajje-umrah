# Raajje Umrah

Every Maldivian Umrah group in one place: compare packages in MVR, book through WhatsApp or Viber, and prepare with a step-by-step guide, duas in Arabic, English and Dhivehi, a Tawaf and Sa'i counter and a Qibla finder.

This is the customer website. It is a single static page (`index.html`) with no build step, hosted on Vercel. Staff sign in at `/admin` with their group and PIN. Groups, packages and bookings are stored in Supabase (project `raajje-umrah`); access is controlled by row-level security, so customers can read packages and send bookings, and each group's staff can only see and change their own group.
