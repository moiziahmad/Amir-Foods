# Amir Food ERP
Static app (`index.html`) on Supabase. Deploy the folder to Netlify.

## Add a user
1. Supabase > Authentication > Users > Add user: `username@amirfood.app`, PIN as password (6+ digits), auto-confirm.
2. SQL Editor (role: `admin`, `order_taker` or `delivery`):

    insert into public.app_users (id, role_code, username, full_name)
    select id, 'admin', 'amir', 'Amir' from auth.users where email = 'amir@amirfood.app';

Turn off public sign-ups in Authentication settings.

## Database changes
Get the applied migration into the repo: `supabase link --project-ref tjeyqguhjxwkesyuzcbf` then `supabase migration fetch`.
Add later changes as new migrations.
