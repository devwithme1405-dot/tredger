# Tredger — Setup (login + database + deploy)

App 2 mode mein chalti hai:
- **Local mode** (default): keys ke bina — data sirf us device pe save hota hai, koi login nahi. Turant chalega.
- **Cloud mode**: Supabase keys daalte hi — login/signup, forgot-password, aur data har device pe sync.

---

## 1. Supabase project banao (free, ~3 min)
1. **supabase.com** → sign up → **New project**. Password note kar lena.
2. Project khulne ke baad left menu → **Settings → API**. Yahan se 2 cheez copy kar:
   - **Project URL** (jaise `https://abcd.supabase.co`)
   - **anon public key** (lamba token)

## 2. Database table banao
Left menu → **SQL Editor** → **New query** → ye paste karke **Run**:

```sql
create table if not exists public.entries (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null default auth.uid() references auth.users(id) on delete cascade,
  type text not null check (type in ('win','loss','deposit','withdraw')),
  amount numeric not null,
  note text default '',
  created_at timestamptz not null default now()
);

alter table public.entries enable row level security;

create policy "own rows - select" on public.entries for select using (auth.uid() = user_id);
create policy "own rows - insert" on public.entries for insert with check (auth.uid() = user_id);
create policy "own rows - delete" on public.entries for delete using (auth.uid() = user_id);

create index if not exists entries_user_time on public.entries (user_id, created_at);
```

> RLS (Row Level Security) ka matlab: har user sirf apna data dekh/badal sakta hai. Zaroori hai — isko on hi rakhna.

## 3. Keys code mein daalo
`index.html` kholo, upar `<script>` ke shuru mein:

```js
const SB_URL  = "";   // <- yahan Project URL paste kar
const SB_ANON = "";   // <- yahan anon public key paste kar
```

Dono bhar do → save. Bas, ab login/signup/forgot-password aur DB sync on ho gaya.

## 4. Email / forgot-password settings
Supabase → **Authentication → URL Configuration**:
- **Site URL** = tera Vercel domain (jaise `https://guardrail.vercel.app`). Local test ke liye `http://localhost:3000` bhi chalega.
- Forgot-password aur confirm emails isi URL pe wapas bhejte hain.

> Shuru mein Supabase ka default email service test ke liye theek hai. Baad mein apna SMTP laga sakta hai.

---

## 5. Vercel pe deploy
1. `guardrail` folder ko ek **GitHub repo** mein daal (ya zip upload).
2. **vercel.com** → **Add New → Project** → repo import kar.
3. Framework = **Other**, Root = folder jisme `index.html` hai. **Deploy**.
4. Live URL mil jayega. Supabase ke Site URL mein yahi daal dena (Step 4).

## 6. Phone pe app jaisा (PWA)
- **iPhone**: Safari mein URL khol → Share → **Add to Home Screen**.
- **Android**: Chrome mein URL khol → ⋮ → **Install app**.
- Full-screen, apne icon ke saath, offline bhi chalega.

## 7. Android APK (optional)
- **PWABuilder.com** pe apna Vercel URL daal → **Android → Generate** → signed `.apk` download.

---

### Notes
- Cloud mode on hone ke baad data Supabase mein hai — koi bhi device pe login karke wahi data milega.
- Theme (light/dark/auto) aur stake settings device pe save hote hain.
- Ye app edge nahi deta — sirf tracking aur honest record. Betting ka expected result long run mein loss hi hota hai.
