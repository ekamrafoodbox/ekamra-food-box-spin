UPLOAD BOTH FILES TO THE ROOT OF YOUR GITHUB REPOSITORY:
- index.html
- ekamra-logo.png

Before committing index.html, replace:
PASTE_SUPABASE_PROJECT_URL
PASTE_SUPABASE_ANON_KEY
with Project URL and anon/publishable key from Supabase Project Settings > API.
Never use service_role/secret key in this public file.

Then GitHub repository Settings > Pages > Deploy from a branch > main > /(root) > Save.
The page calls claim_ekamra_order_spin(p_phone, p_spin_code), so run the database SQL supplied earlier first.
