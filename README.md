# BAM Messenger

A real-time, two-person private messenger built with React, Vite and Supabase. It is designed to expand to four accounts (or more) by creating additional Supabase Auth users and matching profile rows.

## Features
- Username/password login
- Live text messaging using Supabase Realtime
- Image uploads and in-chat image preview
- Voice recording and voice-message playback (HTTPS required for microphone access)
- Editable display name, unique username/ID, bio, avatar and password
- Responsive Persian RTL interface
- Row Level Security: only sender and recipient can read a message; users can update only their own profile

## 1. Create Supabase project
Create a project at https://supabase.com. In Project Settings → API, copy the Project URL and `anon` public key.

## 2. Configure
Copy `.env.example` to `.env` and set:
```
VITE_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR_ANON_KEY
```
Never put a Supabase `service_role` key in this frontend app or publish it.

## 3. Create database
Open Supabase → SQL Editor and run all of `supabase/setup.sql`.

## 4. Create the first two accounts
In Supabase → Authentication → Users → Add user, create these users. Use the temporary passwords supplied by the project owner in the chat, then enable email confirmation bypass / mark email confirmed if that option is available.

| Username | Email used internally |
|---|---|
| `shayan.security` | `shayan.security@bam.local` |
| `ehsanfaryadi` | `ehsanfaryadi@bam.local` |

After creating each Auth user, copy its UUID and run the matching insert in SQL Editor (replace UUID values):
```sql
insert into public.profiles (id, username, display_name)
values
('UUID_OF_SHAYAN', 'shayan.security', 'Shayan'),
('UUID_OF_EHSAN', 'ehsanfaryadi', 'Ehsan');
```
The app signs in with username by converting it internally to the corresponding synthetic email. No actual email inbox is needed.

For a third or fourth account, repeat the same process with a unique username, synthetic email `<username>@bam.local`, and profile row. The contacts list loads all other profiles automatically.

## 5. Run locally
Requires Node.js 18+:
```bash
npm install
npm run dev
```
Open the local URL printed by Vite.

## 6. Deploy online
Deploy this folder to Vercel or Netlify as a Vite app. Set the two environment variables from `.env` in the hosting dashboard, then deploy. Use the HTTPS production URL for voice recording. The same Supabase backend is used by both users, so they can chat from different devices and locations.

## Important production notes
- The two passwords supplied in chat are initial credentials only. Change them after first login. Do not reuse them elsewhere.
- Supabase free-tier limits apply to database, storage and bandwidth.
- This starter does not yet include group chats, message deletion/editing, end-to-end encryption, push notifications, or administrator UI.
- Media are stored in the `bam-media` bucket. This starter makes the bucket public so image and voice URLs work immediately across devices; message rows remain protected by RLS, but anyone who obtains a media URL can open that file. For sensitive production use, change the bucket to private and implement signed URLs plus a media-read policy scoped to conversation participants.
- User creation is intentionally done in Supabase dashboard, not exposed to the public frontend; never expose service-role credentials in browser code.
