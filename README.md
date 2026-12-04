# GDA - Digital Project Dashboard (HTML + CSS + JS + Supabase)

Files: index.html, style.css, script.js, config.js, supabase_schema.sql, .github/workflows/keepalive.yml

## One-time setup (about 10 minutes)
1. Create a free project at https://supabase.com.
2. SQL Editor > New query > paste supabase_schema.sql > Run.
3. Authentication > Users > Add user: email `admin@gda.example.com` + a strong password, tick Auto Confirm. (You log in with Admin ID `admin`.)
4. SQL Editor: run the STEP 2 line at the bottom of the schema file to give that user the admin role.
5. Project Settings > API: copy the Project URL and the anon public key into config.js. Never use the service_role key anywhere in this project.
6. Upload all files to a GitHub repository, then Settings > Pages > deploy from branch main, folder root.
7. Open the Pages address, log in with Admin ID + password. The first login uploads the built-in data to the database.

## Daily use
Edit any record from any device. Changes save to the database automatically after about 1.5 seconds (status shown in the top bar). No code upload is needed to change data.
Roles: admin (everything + backups), editor (add/edit), viewer (read only, cannot see Accounts). Add more users in Supabase Authentication, then insert their role in gda_roles.

## Keep-alive
The app reads the database on every load, GitHub Actions pings it daily (add secrets SUPABASE_URL and SUPABASE_ANON_KEY in the repository settings), and you can enable pg_cron (see the end of the schema file).

## Backups
Admin logins create a daily backup (kept 30 days). Admin Settings > Database lists backups with Restore.
