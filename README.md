# GymPro — Gym Management System

Responsive English-language admin dashboard for members, memberships, payments and expenses. Data is stored in Supabase Postgres; authentication uses Supabase Auth.

## Setup
1. Create a project at https://supabase.com/.
2. Open SQL Editor and run all of `supabase-schema.sql`.
3. In Authentication settings, turn OFF public sign-ups. Create your own admin user in Authentication → Users → Add user.
4. In Project Settings → API, copy Project URL and anon/public key. Put them in `config.js`.
5. NEVER expose the service_role key, database password, or access tokens in frontend code.
6. In GitHub repository Settings → Pages, select Deploy from a branch, branch `main`, folder `/ (root)`, then Save.

## Features
- Admin email/password login
- Member register, edit, delete and search
- Membership start date, duration and automatic expiry/status
- Payment history by member, month, date and method
- Expense tracking and income/expense/net balance summary
- Estimated dues based on package fee × membership months minus recorded payments

Amounts are in BDT. This app records bKash/Nagad as payment methods but does not automatically process mobile financial service transactions. Policies grant access to authenticated users; keep public sign-ups disabled and only create the intended admin account. Back up your Supabase data regularly.