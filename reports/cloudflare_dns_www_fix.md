# Cloudflare DNS & `www` Redirect Fix for `digitalerp.shop`

> **Problem Detected by `claude-seo`:** `https://digitalerp.shop/` currently returns a `307` redirect to `https://www.digitalerp.shop/`, while `CNAME`, `sitemap.xml`, and `<link rel="canonical">` point to `https://digitalerp.shop/`.

## Step-by-Step Fix in Cloudflare Dashboard
1. **Login & Select Domain:** Open Cloudflare (`https://dash.cloudflare.com`) and select `digitalerp.shop`.
2. **Check DNS Records (`DNS` -> `Records`):**
   - Keep **4 `A` records** for `@` (`digitalerp.shop`) pointing to GitHub Pages IPs:
     - `185.199.108.153`
     - `185.199.109.153`
     - `185.199.110.153`
     - `185.199.111.153`
   - Keep **1 `CNAME` record** for `www` pointing to `digitalerp1.github.io` (Proxied / Orange cloud).
3. **Remove Reverse Redirect (`Rules` -> `Redirect Rules` or `Page Rules`):**
   - Look for any rule redirecting `digitalerp.shop/*` → `www.digitalerp.shop/*` and **Delete / Disable** it.
4. **Add Clean `www` → Apex `301` Redirect (`Rules` -> `Redirect Rules` -> `Create rule`):**
   - **Rule name:** `www to apex`
   - **When incoming requests match:** `Hostname` `equals` `www.digitalerp.shop`
   - **Then:** `Type: Dynamic`, **Expression:** `concat("https://digitalerp.shop", http.request.uri.path)`, **Status code:** `301` (Preserve query string: ON).
5. **Verify GitHub Pages & SSL:**
   - In GitHub repo `digitalerp1/digital-ERP` → **Settings → Pages**: ensure Custom domain is `digitalerp.shop` and **Enforce HTTPS** is checked.
   - In Cloudflare **SSL/TLS → Overview**: set mode to **Full (strict)**.
6. **Test:** Run `curl -I https://digitalerp.shop/` (should return `200 OK` directly) and `curl -I https://www.digitalerp.shop/` (should return `301` → `https://digitalerp.shop/`).
