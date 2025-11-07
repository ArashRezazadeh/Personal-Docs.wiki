# Login Method
1. useSWRMutation
2. api/login
3. client api call

## Code Snippets:
### using swr hook:
      const { trigger, data, error, isMutating } = useSWRMutation(
        "/api/login",
        postLogin
      );

### Submit Function: 
          const handleSubmit = async (e: any) => {
            e.preventDefault();
            if (!validateForm()) return;

            try {
              setIsLoading(true);
              const result = await trigger({
                username: formData.username,
                password: formData.password,
              });

              router.replace("/");
            } catch (err: any) {
              setErrors({ failed: "خطا در هنگام ورود" });
              setIsLoading(false);
            } finally {
              setIsLoading(false);
            }
          };


### app > api > login > route.ts
      import { NextResponse } from "next/server";
      import { urls } from "@/utils/api/urls";

      export async function POST(req: Request) {
        try {
          const body = await req.json(); // { username, password }
          const base_url = process.env.BASE_URL;
          const web_site_code = process.env.WEB_SITE_CODE as string;

          if (!base_url) {
            return NextResponse.json(
              { message: "Server misconfigured: BASE_URL is not set" },
              { status: 500 }
            );
          }

          const formEncoded = new URLSearchParams({
            // Note the exact casing the upstream expects
            Username: String(body?.username),
            Password: String(body?.password),
          }).toString();

          const upstream = await fetch(`${base_url}${urls.v2.website.erpLoginUser}`, {
            method: "POST",
            headers: {
              "Content-Type": "application/x-www-form-urlencoded",
              Accept: "application/json",
              WebsiteCode: web_site_code,
            },
            body: formEncoded,
          });

          // Graceful handling of various content types
          const contentType = upstream.headers.get("content-type") || "";
          let payload: any;

          if (upstream.status === 204) {
            payload = {};
          } else if (contentType.includes("application/json")) {
            try {
              payload = await upstream.json();
            } catch {
              const text = await upstream.text();
              payload = { message: text || upstream.statusText };
            }
          } else {
            const text = await upstream.text();
            payload = { message: text || upstream.statusText };
          }

          const response = NextResponse.json(payload, { status: upstream.status });
          if (payload?.token) {
            response.cookies.set({
              name: "auth_token",
              value: payload.token,
              httpOnly: true,
              secure: process.env.NODE_ENV === "production", // only over HTTPS in prod
              sameSite: "lax", // "strict",
              path: "/",
              maxAge: 60 * 60 * 24 * 7, // 7 days
            });
          }

          if (payload?.displayName) {
            response.cookies.set({
              name: "display_name",
              value: encodeURIComponent(payload?.displayName),
              httpOnly: false, // 👈 readable by client
              secure: process.env.NODE_ENV === "production",
              sameSite: "lax",
              path: "/",
              maxAge: 60 * 60 * 24 * 7,
            });
          }

          return response;
        } catch (err: any) {
          console.error("Login route error:", err);
          return NextResponse.json(
            { message: err?.message || "Unexpected error" },
            { status: 500 }
          );
        }
      }


### postLogin

        type LoginBody = { username: string; password: string };
        type LoginResponse = {
            success: boolean;
            token?: string;
            user?: { id: string; name: string };
            message?: string;
        };

        export async function postLogin(
            url: string,
            { arg }: { arg: LoginBody }
        ): Promise<LoginResponse> {
            const res = await fetch(url, {
                method: "POST",
                headers: { "Content-Type": "application/json" },
                body: JSON.stringify(arg),
            });

            const text = await res.text();
            const data = text ? (JSON.parse(text) as LoginResponse) : undefined;

            if (!res.ok) {
                const msg = data?.message || `Login failed (${res.status})`;
                throw new Error(msg);
            }
            return data!;
        }



# Core Concept of SSR
### SSR is the Oldest Web Technique:
 It's not new. Traditional server-side languages (PHP, Ruby, Python) have always worked this way by rendering HTML on the server before sending it to the browser.

## How Next.js Uses SSR
### Dynamic HTML per Request:
For each page request, the Next.js server dynamically generates the complete HTML.

### The Hydration Process: 
After sending the initial HTML, Next.js injects and loads its JavaScript. This process, called hydration, "attaches" React to the server-generated HTML, making the static page interactive.

# Drawbacks of SSR
### Higher Cost and Maintenance
* Requires a Server: Unlike Client-Side Rendering (CSR) or Static Site Generation (SSG), you cannot deploy an SSR app to a free or cheap static hosting service (like Vercel or Netlify's static tiers).
 
* Server Workload: The server must dynamically generate (re-render) the HTML for every page request, which increases the computational load.

* Higher Maintenance: You are responsible for maintaining and scaling this server, leading to higher costs and operational complexity.

###  Performance and Latency
* Slower Page Navigation: Moving between two SSR pages is slower than between CSR or statically generated pages because each navigation requires a full round-trip to the server to fetch the newly rendered HTML.

* Added Latency per Request: If a page needs data from an external API or database, the server must wait for that data to be fetched on every single request before it can send the page to the user. This introduces latency.


<div class="ds-scroll-area _1210dd7 c03cafe9"><div class="ds-scroll-area__gutters" style="position: sticky; top: 0px; left: 0px; right: 0px; height: 0px; --container-height: 208px;"><div class="ds-scroll-area__horizontal-gutter" style="left: 0px; right: 0px; top: calc(var(--container-height) - 12px); height: 8px;"><div class="ds-scroll-area__horizontal-bar" style="display: none;"></div></div><div class="ds-scroll-area__vertical-gutter" style="right: 0px; top: 8px; bottom: calc(0px - var(--container-height) + 8px); width: 8px;"><div class="ds-scroll-area__vertical-bar" style="display: none;"></div></div></div><table><thead><tr><th><span>Aspect</span></th><th><span>Drawback of SSR</span></th></tr></thead><tbody><tr><td><strong><span>Cost</span></strong></td><td><span>More expensive hosting; requires a running server.</span></td></tr><tr><td><strong><span>Maintenance</span></strong></td><td><span>Higher server maintenance and scaling effort.</span></td></tr><tr><td><strong><span>Performance</span></strong></td><td><span>Slower navigation between pages and potential latency from data fetching on every request.</span></td></tr></tbody></table></div>


# 'next/dynamic'
        const Highlight = dynamic(
            () => import('../components/Highlight'),
            { ssr: false }
        ); 

This code dynamically imports the Highlight component and disables Server-Side Rendering (SSR) for it, forcing it to render only on the client-side.
### When to Use This Pattern
* Uses browser APIs like window, document, localStorage

* Depends on screen size/viewport

* Uses third-party libraries that need the DOM

* Is heavy and you want to load it only when needed

<table><thead><tr><th><span>Setting</span></th><th><span>Result</span></th><th><span>Use Case</span></th></tr></thead><tbody><tr><td><code>ssr: false</code></td><td><span>Client-only, safe for browser APIs</span></td><td><span>Components needing </span><code>window</code><span>, </span><code>document</code><span>, etc.</span></td></tr><tr><td><code>ssr: true</code></td><td><span>Renders on server + client</span></td><td><span>SSR-compatible components, SEO content</span></td></tr></tbody></table>


# Dynamic Routes in the App Router
In the App Router, you create a folder with square brackets and place a page.js file inside it.
### Basic Dynamic Segment (Replacing [slug].js)
* File Path: app/posts/[slug]/page.js

* Matches URLs: /posts/first-post, /posts/learn-react, /posts/anything

        // app/posts/[slug]/page.js

        export default function PostPage({ params }) {
            // The `params` object contains the dynamic segment(s)
            const { slug } = params;

            return (
                <div>
                <h1>Blog Post: {slug}</h1>
                <p>This is the content for the post with the slug: "{slug}".</p>
                </div>
            );
        }

### Nested Dynamic Segments (Replacing [date]/[slug].js)
Nesting dynamic segments works exactly as you'd expect by creating nested folders.

* File Path: app/posts/[date]/[slug]/page.js

* Matches URLs: /posts/2021-01-01/my-first-post, /posts/2023-10-31/halloween-special

        // app/posts/[date]/[slug]/page.js

        export default function DetailedPostPage({ params }) {
            // The `params` object now contains both dynamic segments
            const { date, slug } = params;

            return (
                <div>
                <h1>Post: {slug}</h1>
                <p>Published on: {date}</p>
                </div>
            );
        }