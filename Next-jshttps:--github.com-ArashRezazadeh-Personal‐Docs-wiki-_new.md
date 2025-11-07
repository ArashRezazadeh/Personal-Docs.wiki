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