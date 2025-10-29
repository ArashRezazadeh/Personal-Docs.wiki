1) ✅ Best: BFF / same-origin proxy (recommended)

Keep the cookies on your website’s domain (e.g., app.example.com), and have the browser only call your Next.js routes. Your Next.js server then calls the third-party API/server from the backend.

No cross-site cookies in the browser.

No CORS headaches (browser talks only to your origin).

Your middleware and server components can read the cookies to protect pages.

How it looks:

/api/auth/login (Next.js) verifies credentials by calling your upstream API server-to-server, receives tokens, and then sets HttpOnly cookies on app.example.com.

Your /api/thirdparty/* route proxies to api.vendor.net and injects Authorization from server-side tokens.

This is exactly what I scaffolded: your browser hits /api/... on your site; the Next.js server handles all upstream calls.

2) ✅ Good (if on the same eTLD+1): Shared parent domain cookies

If your site is app.example.com and your API is api.example.com, you can set cookies with:

Domain=.example.com

SameSite=Strict (or Lax) works across subdomains because they’re same-site.

Middleware and server components on app.example.com can read the cookie.

This requires that both are under the same registrable domain (example.com). If your API is on a different eTLD+1 (e.g., api.example.net), this won’t work.

3) ⚠️ Last resort: Cross-site cookies to the API domain

If you must call https://api.example.net directly from the browser:

API must set cookies with SameSite=None; Secure.

API must enable CORS with credentials:

Access-Control-Allow-Credentials: true

Access-Control-Allow-Origin: https://app.example.com (not *)

Browser calls must use fetch(url, { credentials: 'include' }).

Caveats:

Those cookies are scoped to api.example.net, so your Next.js app on app.example.com can’t read them. That means:

You can’t use middleware or server components on app.example.com to check that cookie.

You’ll end up doing client-side auth checks (weaker UX/security) or duplicating a separate app-domain session.



// app/api/auth/login/route.ts (on app.example.com)
// 1) Call your upstream auth endpoint from the server
const upstream = await fetch(`${process.env.AUTH_API}/login`, {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ email, password }),
  // server-to-server: no credentials include needed
  cache: 'no-store',
});

if (!upstream.ok) return NextResponse.json({ error: 'Invalid credentials' }, { status: 401 });
const { accessToken, refreshToken } = await upstream.json();

// 2) Set YOUR site’s HttpOnly cookies (on app.example.com)
setAuthCookies({ accessToken, refreshToken });

return NextResponse.json({ ok: true });