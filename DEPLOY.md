# Deploy to Vercel & Connect somidroy.com (GoDaddy)

## 1. Push your code to GitHub (recommended)

1. Create a new repo at [github.com/new](https://github.com/new) (e.g. `somidroy-portfolio`).
2. In this folder, run:
   ```bash
   git init
   git add .
   git commit -m "Portfolio coming soon"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/somidroy-portfolio.git
   git push -u origin main
   ```

## 2. Deploy on Vercel

1. Go to [vercel.com](https://vercel.com) and sign in (use GitHub).
2. Click **Add New…** → **Project**.
3. Import your GitHub repo (`somidroy-portfolio`).
4. Leave settings as default (Framework: Next.js) and click **Deploy**.
5. Wait for the build. You’ll get a URL like `somidroy-portfolio.vercel.app`.

## 3. Add your GoDaddy domain (somidroy.com)

### In Vercel

1. Open your project on Vercel → **Settings** → **Domains**.
2. Enter `somidroy.com` and also `www.somidroy.com` if you want both.
3. Click **Add**. Vercel will show you the DNS records to add at GoDaddy.

### In GoDaddy

1. Log in at [godaddy.com](https://www.godaddy.com) → **My Products** → **DNS** for `somidroy.com`.
2. Add/update records as Vercel says:

   **Option A – Use Vercel nameservers (simplest)**  
   In GoDaddy: **Domain Settings** → **Nameservers** → **Change** → **Enter custom nameservers** and use the two Vercel nameservers (e.g. `ns1.vercel-dns.com`, `ns2.vercel-dns.com`). Then in Vercel **Domains** add `somidroy.com` and it will configure DNS for you.

   **Option B – Keep GoDaddy DNS**  
   In GoDaddy DNS, add:

   | Type | Name | Value                    | TTL  |
   |------|------|--------------------------|------|
   | A    | @    | `76.76.21.21`            | 3600 |
   | CNAME| www  | `cname.vercel-dns.com`   | 3600 |

   (If Vercel shows different values, use those.)

3. Save. DNS can take from a few minutes up to 48 hours (often 5–30 minutes).

## 4. Check

- Visit `https://somidroy.com` and `https://www.somidroy.com`.
- Vercel will issue a free SSL certificate automatically.

---

**Quick commands from this folder**

```bash
npm run dev    # Local: http://localhost:3000
npm run build  # Test production build
```
