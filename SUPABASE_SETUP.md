# Lidhja e llogarive të Kosova Arkiv

Regjistrimi dhe kyçja përdorin Supabase Auth në projektin `kosova-arkiv-auth`. URL-ja dhe çelësi publik janë vendosur te `supabase-config.js`.

## Konfigurimi

1. Sigurohu që ofruesi **Email** është aktiv te Authentication → Sign In / Providers.
2. Te Authentication → URL Configuration, vendos adresën e faqes si Site URL dhe lejo këto Redirect URLs:
   - `https://arkivkosova-del.github.io/kosova-arkiv-1998-1999/**`
   - `https://kosova-arkiv-1998-199.com/**`
3. Supabase nuk dërgon email-e të Auth te adresa publike pa SMTP të personalizuar. Për regjistrime dhe rivendosje fjalëkalimi, konfiguro SMTP te Authentication → SMTP Settings. Për shembull, Resend kërkon domain dërgues të verifikuar; kredencialet SMTP vendosen vetëm në panelin Supabase.
4. Publiko `index.html` dhe `supabase-config.js` në GitHub Pages.

Kontributet me material vazhdojnë të dërgohen te `arkivkosova@gmail.com` përmes FormSubmit. Skedari bashkëngjitet në email dhe kufizohet në 10 MB; CAPTCHA është i aktivizuar.

`anonKey` është çelës publik për shfletuesin dhe mund të jetë në GitHub. Mos vendos kurrë çelësin `service_role`, fjalëkalimin SMTP ose çelës sekret në `supabase-config.js`.
