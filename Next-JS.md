# Reinstall all packages in Next.js project

 1. Remove node_modules:     rm -r node_modules

 2. Remove package-lock.json:   rm package-lock.json

 3. Clean npm cache:    npm cache clean --force

 4. Fresh install: 
   npm install


# Login Method
1. useSWRMutation
2. api/login
3. client api call

**Code Snippets:**
**using swr hook:**
      const { trigger, data, error, isMutating } = useSWRMutation(
        "/api/login",
        postLogin
      );

**Submit Function: **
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


**app > api > login > route.ts**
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


**postLogin**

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

 **How Next.js Uses SSR**
 **Dynamic HTML per Request:**
For each page request, the Next.js server dynamically generates the complete HTML.

**The Hydration Process: **
After sending the initial HTML, Next.js injects and loads its JavaScript. This process, called hydration, "attaches" React to the server-generated HTML, making the static page interactive.

# Drawbacks of SSR
 **Higher Cost and Maintenance**
* Requires a Server: Unlike Client-Side Rendering (CSR) or Static Site Generation (SSG), you cannot deploy an SSR app to a free or cheap static hosting service (like Vercel or Netlify's static tiers).
 
* Server Workload: The server must dynamically generate (re-render) the HTML for every page request, which increases the computational load.

* Higher Maintenance: You are responsible for maintaining and scaling this server, leading to higher costs and operational complexity.

**Performance and Latency**
* Slower Page Navigation: Moving between two SSR pages is slower than between CSR or statically generated pages because each navigation requires a full round-trip to the server to fetch the newly rendered HTML.

* Added Latency per Request: If a page needs data from an external API or database, the server must wait for that data to be fetched on every single request before it can send the page to the user. This introduces latency.


<div class="ds-scroll-area _1210dd7 c03cafe9"><div class="ds-scroll-area__gutters" style="position: sticky; top: 0px; left: 0px; right: 0px; height: 0px; --container-height: 208px;"><div class="ds-scroll-area__horizontal-gutter" style="left: 0px; right: 0px; top: calc(var(--container-height) - 12px); height: 8px;"><div class="ds-scroll-area__horizontal-bar" style="display: none;"></div></div><div class="ds-scroll-area__vertical-gutter" style="right: 0px; top: 8px; bottom: calc(0px - var(--container-height) + 8px); width: 8px;"><div class="ds-scroll-area__vertical-bar" style="display: none;"></div></div></div><table><thead><tr><th><span>Aspect</span></th><th><span>Drawback of SSR</span></th></tr></thead><tbody><tr><td><strong><span>Cost</span></strong></td><td><span>More expensive hosting; requires a running server.</span></td></tr><tr><td><strong><span>Maintenance</span></strong></td><td><span>Higher server maintenance and scaling effort.</span></td></tr><tr><td><strong><span>Performance</span></strong></td><td><span>Slower navigation between pages and potential latency from data fetching on every request.</span></td></tr></tbody></table></div>


# 'next/dynamic'
        const Highlight = dynamic(
            () => import('../components/Highlight'),
            { ssr: false }
        ); 

This code dynamically imports the Highlight component and disables Server-Side Rendering (SSR) for it, forcing it to render only on the client-side.
**When to Use This Pattern**
* Uses browser APIs like window, document, localStorage

* Depends on screen size/viewport

* Uses third-party libraries that need the DOM

* Is heavy and you want to load it only when needed

<table><thead><tr><th><span>Setting</span></th><th><span>Result</span></th><th><span>Use Case</span></th></tr></thead><tbody><tr><td><code>ssr: false</code></td><td><span>Client-only, safe for browser APIs</span></td><td><span>Components needing </span><code>window</code><span>, </span><code>document</code><span>, etc.</span></td></tr><tr><td><code>ssr: true</code></td><td><span>Renders on server + client</span></td><td><span>SSR-compatible components, SEO content</span></td></tr></tbody></table>


# Dynamic Routes in the App Router
In the App Router, you create a folder with square brackets and place a page.js file inside it.
**Basic Dynamic Segment (Replacing [slug].js)**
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

 **Nested Dynamic Segments (Replacing [date]/[slug].js)**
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

** Cumulative Layout Shift (CLS) **
 CLS tracks how much your webpage content "jumps around" while loading.

**What causes CLS:**

* Images without dimensions (width/height)

* Ads, embeds, or iframes without reserved space

* Dynamically injected content

* Fonts that cause text reflow

* Actions that push existing content down/up

Good CLS score: ≤ 0.1
Poor CLS score: > 0.25

**How to fix CLS:**

* Always set width and height on images/videos

* Reserve space for ads/embeds

* Use transform instead of properties that affect layout

* Preload web fonts

* Avoid inserting content above existing content


 **Handling metadat**
**Core Problem:**
* Web pages need dynamic HTML titles, meta tags, and Open Graph data for SEO and social media sharing.

* Without them, search engines penalize sites and the user experience suffers.

**The Solution in Next.js:**

Next.js provides a built-in Head component.

**Key Functionality:**

* It allows you to update the HTML <head> section from any component.

* This enables dynamic updates to metadata, links, and scripts at runtime based on user navigation.

Immediate Example:

The most common use is to dynamically set the HTML <title> tag.
**1. Basic Page Title Example**
            // pages/about.js
            import Head from 'next/head'

            export default function About() {
                return (
                    <div>
                    <Head>
                        <title>About Us - Our Company</title>
                        <meta name="description" content="Learn more about our company mission and team" />
                    </Head>
                    
                    <h1>About Page Content</h1>
                    {/* ... rest of your component */}
                    </div>
                )
            }


**2. Dynamic Title Based on Data**
        // pages/products/[id].js
        import Head from 'next/head'
        import { useRouter } from 'next/router'

        export default function Product({ product }) {
            const router = useRouter()
            
            if (router.isFallback) {
                return <div>Loading...</div>
            }

            return (
                <div>
                <Head>
                    <title>{product.name} - Our Store</title>
                    <meta name="description" content={product.description} />
                </Head>
                
                <h1>{product.name}</h1>
                <p>{product.description}</p>
                </div>
            )
        }   

**3. Open Graph Tags for Social Media**
        // pages/blog/[slug].js
        import Head from 'next/head'

        export default function BlogPost({ post }) {
            return (
                <div>
                <Head>
                    <title>{post.title}</title>
                    <meta name="description" content={post.excerpt} />
                    
                    {/* Open Graph tags */}
                    <meta property="og:title" content={post.title} />
                    <meta property="og:description" content={post.excerpt} />
                    <meta property="og:image" content={post.thumbnail} />
                    <meta property="og:url" content={`https://yoursite.com/blog/${post.slug}`} />
                    <meta property="og:type" content="article" />
                    
                    {/* Twitter Card */}
                    <meta name="twitter:card" content="summary_large_image" />
                    <meta name="twitter:title" content={post.title} />
                    <meta name="twitter:description" content={post.excerpt} />
                    <meta name="twitter:image" content={post.thumbnail} />
                </Head>
                
                <article>
                    <h1>{post.title}</h1>
                    <div dangerouslySetInnerHTML={{ __html: post.content }} />
                </article>
                </div>
            )
        }

**4. Reusable Head Component**
            // components/SeoHead.js
            import Head from 'next/head'

            export default function SeoHead({ 
                title = 'Default Site Title',
                description = 'Default site description',
                image = '/default-image.jpg',
                url = '',
                type = 'website'
            }) {
                return (
                    <Head>
                    <title>{title}</title>
                    <meta name="description" content={description} />
                    
                    <meta property="og:title" content={title} />
                    <meta property="og:description" content={description} />
                    <meta property="og:image" content={image} />
                    <meta property="og:url" content={url} />
                    <meta property="og:type" content={type} />
                    
                    <meta name="twitter:card" content="summary_large_image" />
                    <meta name="twitter:title" content={title} />
                    <meta name="twitter:description" content={description} />
                    <meta name="twitter:image" content={image} />
                    </Head>
                )
            }


# Next.js _app.js and _document.js Overview - (App router - layout.js and page.js )
Think of _app.js as the master component or the layout wrapper for all the pages in your application.

* What it does: When you navigate between pages (e.g., from /about to /contact), Next.js doesn't tear down the entire app. Instead, it uses this _app component as a persistent shell and swaps out the page-specific content inside it.

* Runs On: Both the server and the client.

        // pages/_app.js or app/_app.js (depending on Pages Router or App Router)
        import '../styles/globals.css'; // Import global styles

        // This `Component` prop is the active page being rendered.
        // The `pageProps` are the initial props for that page.
        export default function MyApp({ Component, pageProps }) {
            return (
                <div>
                <NavBar /> {/* This will appear on every page */}
                <Component {...pageProps} /> {/* This is the current page */}
                <Footer /> {/* This will also appear on every page */}
                </div>
            );
        }

Think of _document.js as the custom template for the initial, static HTML that is sent from the server. It's the foundation that your React app gets injected into.

* What it does: It allows you to override the default HTML document structure. It's only rendered on the server and is not used for client-side interactivity.

* Runs On: Server only.

**Important Note: App Router (Next.js 13+)**
With the introduction of the App Router in Next.js 13, the roles of these files have been reimagined using a file-system based routing with special layout.js and page.js files.

The functionality of _app.js is now handled by the root app/layout.js file.

The functionality of _document.js is now mostly handled by the same root app/layout.js file, as you directly export an HTML structure.

However, understanding _app.js and _document.js is still essential for working with the older (and still fully supported) Pages Router and provides a solid foundation for understanding how Next.js works under the hood.


# Design Concepts (in Next.js Context)
The overarching principles for building the application. In Next.js, this heavily involves:

**Component-Based Architecture:** Building the UI with reusable components (atoms, molecules, organisms).

**File-Based Routing:** Using the pages/ or app/ directory structure to define routes.

**Rendering Strategies:** Choosing the right data fetching method (SSR, SSG, ISR) for performance and SEO.


# React-Redux shallowEqual: Why and When to Use It
**The Problem: Unnecessary Re-renders**
**Scenario 1: Without shallowEqual (❌ PROBLEM)**

            function UserProfile() {
                const userData = useSelector((state) => ({
                    name: state.user.name,
                    email: state.user.email,
                    avatar: state.user.avatar
                }));
                
                console.log('UserProfile re-rendered!');
                return <div>{userData.name}</div>;
            }

**What happens:**

* Every time ANY part of Redux state changes, this component re-renders

* Even if state.user.name didn't change!

* Why? Because (state) => ({...}) creates a NEW OBJECT every time

**Scenario 2: The Naive Fix (❌ STILL PROBLEM)**

            function UserProfile() {
                const userData = useSelector((state) => ({
                    name: state.user.name,
                    email: state.user.email
                }));
                
                // Without shallowEqual, still re-renders unnecessarily
                console.log('UserProfile re-rendered!');
                return <div>{userData.name}</div>;
            }

**The Solution: shallowEqual (✅ CORRECT)**
**Scenario 3: With shallowEqual (✅ SOLUTION)**

            import { useSelector, shallowEqual } from 'react-redux';

            function UserProfile() {
                const userData = useSelector((state) => ({
                    name: state.user.name,
                    email: state.user.email,
                    avatar: state.user.avatar
                }), shallowEqual); // ← THIS IS THE MAGIC
                
                console.log('UserProfile re-renders ONLY when user data actually changes!');
                return <div>{userData.name}</div>;
            }


 **Real-World Examples**
**Example 1: Shopping Cart**
            // ❌ WITHOUT shallowEqual - re-renders on any state change
            function CartSummary() {
                const cartData = useSelector((state) => ({
                    items: state.cart.items,
                    total: state.cart.total,
                    itemCount: state.cart.items.length
                }));
                
                return <div>Total: ${cartData.total} ({cartData.itemCount} items)</div>;
            }

            // ✅ WITH shallowEqual - only re-renders when cart changes
            function CartSummary() {
                const cartData = useSelector((state) => ({
                    items: state.cart.items,
                    total: state.cart.total,
                    itemCount: state.cart.items.length
                }), shallowEqual);
                
                return <div>Total: ${cartData.total} ({cartData.itemCount} items)</div>;
            }

**Example 2: Multiple State Slices**
            // ✅ Efficient component that combines multiple state pieces
            function DashboardHeader() {
                const dashboardData = useSelector((state) => ({
                    userName: state.user.name,
                    unreadCount: state.notifications.unreadCount,
                    theme: state.ui.theme
                }), shallowEqual);
                
                return (
                    <header className={dashboardData.theme}>
                    <h1>Welcome, {dashboardData.userName}</h1>
                    <span>{dashboardData.unreadCount} unread messages</span>
                    </header>
                );
            }

** When NOT to Use shallowEqual**
**When You Need Deep Comparison**

            // ❌ shallowEqual won't help with nested objects
                const userWithPreferences = useSelector((state) => ({
                user: state.user.data,          // nested object
                preferences: state.ui.settings  // nested object
            }), shallowEqual);

            // ✅ Better: Select specific nested values
            const userWithPreferences = useSelector((state) => ({
                userName: state.user.data.name,
                theme: state.ui.settings.theme
            }), shallowEqual);


# Static Generation (SSG) VS Dynamic Generation (SSR)
**Static Generation (SSG):**
* When: At build time
* What: HTML is pre-built
* Performance: 🚀 Blazing fast
* SEO: ✅ Perfect (HTML ready instantly for crawlers)
* Use for: Blog posts, docs, marketing pages

**Dynamic Generation (SSR):**
* When: On each request
* What: HTML is built fresh
* Performance: ⚡ Fast (but slower than SSG)
* SEO: ✅ Excellent (fresh content for crawlers)
* Use for: User dashboards, personalized pages, real-time data

**Memory Hook:**
* SSG = Printed book (ready in advance)
* SSR = Live cooking (made to order)

# Why Are We Talking about Cookies? 
 Cookies are a good solution for storing session data. We could use different 
browser features, such as localStorage, sessionStorage, or even 
indexedDB. The problem is, everyone could steal this data by just injecting 
a malicious script into your web page. When dealing with cookies, we can (and 
we should) set an httpOnly flag to true to make cookies available on the 
server side only. That adds an extra layer of security when storing this data. 
Even though we should be aware that every user can have access to cookies by 
inspecting them using the dev tools provided by modern browsers, we should 
never share sensitive information there.


#  Testing Next.js
**Unit testing:**
These tests aim to make sure that every single function in your code 
is working. They do that by testing the codebase's functions individually against 
correct and incorrect inputs, asserting their results and possible errors to ensure 
they're working expected.

**End-to-end testing:**
This testing strategy reproduces a typical user interaction with 
your application, ensuring that the app responds with a specific output once a 
given action occurs, just like we would do by testing the website manually on a web 
browser. For instance, if we build a form, we want to automatically guarantee that it is 
working correctly, validating the input, and performing a specific action on the form's 
submission. Also, we want to test that the user interface is rendering as we intended 
by using particular CSS classes, mounting certain HTML elements, and so on.

**Integration testing:**
In this case, we want to ensure that separate parts of our 
application, such as functions and modules, are cohesively working together. 
For instance, we want to assert that composing two functions results in a certain 
output, and so on. Unlike unit tests, where we test our functions individually, with 
integration tests, we ensure that a whole group of aggregated functions and modules 
are producing a correct output when given a different set of inputs

# Create a Browser DbContext for Web app: 
* install this package: idb

**appContext.ts: **

        // Store the database instance globally
        let dbInstance = null;

        // NOTE : you have to create new object here if you want to use
        export enum indexDbObject {
          cached_img = "cached_img",
        }

        export const initializeDB = async () => {
          if (dbInstance) return dbInstance; // Return the existing instance if it exists

          dbInstance = await openDB("App_DB", 1, {
            upgrade(db) {
              if (!db.objectStoreNames.contains(indexDbObject.cached_img)) {
                db.createObjectStore(indexDbObject.cached_img, {
                  keyPath: "id",
                  autoIncrement: true,
                });
              }
            },
          });

          return dbInstance;
        };

**repository.ts:**
        import { indexDbObject, initializeDB } from "./appContext";

        const getDB = async () => {
          const db = await initializeDB();
          return db;
        };

        export const appRepository = {
          async addFile(file, objectName): Promise<{ id: number; name: string }> {
            const db = await getDB();
            const id = await db.add(objectName, {
              name: file.name,
              type: file.type,
              content: file,
            });

            return {
              id,
              name: file.name,
            };
          },

          async getFile(id) {
            const db = await getDB();
            const file = await db.get(indexDbObject.cached_img, id);

            return file;
          },

          async getAllFiles(objectName) {
            const db = await getDB();
            const files = await db.getAll(objectName);

            return files;
          },

          async updateFile(id, updatedData, objectName) {
            const db = await getDB();
            const file = await db.get(objectName, id);
            if (file) {
              await db.put(objectName, { ...file, ...updatedData });
            }
          },

          async deleteFile(id, objectName) {
            const db = await getDB();
            await db.delete(indexDbObject.cached_img, objectName);
          },
        };

customeSerive.ts: 
                import { indexDbObject } from "../appContext";
                import { appRepository } from "../repository";

                // Interface for cached image data
                export interface CachedImage {
                id?: number;
                name: string;
                type: string;
                content: File;
                size: number;
                lastAccessed?: Date;
                createdAt: Date;
                }

                // Service response interfaces
                export interface AddImageResponse {
                id: number;
                name: string;
                success: boolean;
                message?: string;
                }

                export interface GetImageResponse {
                image: CachedImage | null;
                success: boolean;
                message?: string;
                }

                export interface GetAllImagesResponse {
                images: CachedImage[];
                success: boolean;
                totalCount: number;
                totalSize: number;
                }

                export interface DeleteImageResponse {
                success: boolean;
                message?: string;
                }

                export interface ServiceError {
                success: false;
                message: string;
                error?: unknown;
                }

                export const imageCacheService = {
                /**
                 * Add an image file to the cache
                 */
                add: async (file: File): Promise<AddImageResponse> => {
                    try {
                    // Validate input
                    if (!file) {
                        throw new Error("File is required");
                    }

                    if (!file.type.startsWith("image/")) {
                        throw new Error("File must be an image");
                    }

                    // Check file size (optional: limit to 10MB)
                    const maxSize = 10 * 1024 * 1024; // 10MB
                    if (file.size > maxSize) {
                        throw new Error(
                        `File size must be less than ${maxSize / 1024 / 1024}MB`
                        );
                    }

                    // Prepare image data with metadata
                    const imageData = {
                        name: file.name,
                        type: file.type,
                        content: file,
                        size: file.size,
                        createdAt: new Date(),
                        lastAccessed: new Date(),
                    };

                    // Add to repository
                    const result = await appRepository.addFile(
                        imageData,
                        indexDbObject.cached_img
                    );

                    return {
                        id: result.id,
                        name: result.name,
                        success: true,
                        message: "Image cached successfully",
                    };
                    } catch (error) {
                    console.error("Error adding image to cache:", error);
                    return {
                        id: -1,
                        name: file?.name || "unknown",
                        success: false,
                        message:
                        error instanceof Error ? error.message : "Failed to cache image",
                    };
                    }
                },

                /**
                 * Get an image by ID
                 */
                get: async (id: number): Promise<GetImageResponse> => {
                    try {
                    if (!id || id <= 0) {
                        throw new Error("Valid ID is required");
                    }

                    const image = await appRepository.getFile(id);

                    if (!image) {
                        return {
                        image: null,
                        success: false,
                        message: "Image not found",
                        };
                    }

                    // Update last accessed time
                    await appRepository.updateFile(
                        id,
                        { lastAccessed: new Date() },
                        indexDbObject.cached_img
                    );

                    return {
                        image: image as CachedImage,
                        success: true,
                        message: "Image retrieved successfully",
                    };
                    } catch (error) {
                    console.error("Error getting image from cache:", error);
                    return {
                        image: null,
                        success: false,
                        message:
                        error instanceof Error ? error.message : "Failed to retrieve image",
                    };
                    }
                },

                /**
                 * Get all cached images
                 */
                getAll: async (): Promise<GetAllImagesResponse> => {
                    try {
                    const files = await appRepository.getAllFiles(indexDbObject.cached_img);
                    const images = files as CachedImage[];

                    const totalSize = images.reduce(
                        (sum, image) => sum + (image.size || 0),
                        0
                    );

                    return {
                        images,
                        success: true,
                        totalCount: images.length,
                        totalSize,
                    };
                    } catch (error) {
                    console.error("Error getting all images from cache:", error);
                    return {
                        images: [],
                        success: false,
                        totalCount: 0,
                        totalSize: 0,
                    };
                    }
                },

                /**
                 * Update an existing cached image
                 */
                update: async (
                    id: number,
                    updatedData: Partial<CachedImage>
                ): Promise<AddImageResponse> => {
                    try {
                    if (!id || id <= 0) {
                        throw new Error("Valid ID is required");
                    }

                    // Check if image exists
                    const existingImage = await appRepository.getFile(id);
                    if (!existingImage) {
                        throw new Error("Image not found");
                    }

                    // Prepare update data
                    const updateData = {
                        ...updatedData,
                        lastAccessed: new Date(),
                    };

                    await appRepository.updateFile(id, updateData, indexDbObject.cached_img);

                    return {
                        id,
                        name: updatedData.name || existingImage.name,
                        success: true,
                        message: "Image updated successfully",
                    };
                    } catch (error) {
                    console.error("Error updating image in cache:", error);
                    return {
                        id,
                        name: "unknown",
                        success: false,
                        message:
                        error instanceof Error ? error.message : "Failed to update image",
                    };
                    }
                },

                /**
                 * Delete an image from cache
                 */
                delete: async (id: number): Promise<DeleteImageResponse> => {
                    try {
                    if (!id || id <= 0) {
                        throw new Error("Valid ID is required");
                    }

                    await appRepository.deleteFile(id, indexDbObject.cached_img);

                    return {
                        success: true,
                        message: "Image deleted successfully",
                    };
                    } catch (error) {
                    console.error("Error deleting image from cache:", error);
                    return {
                        success: false,
                        message:
                        error instanceof Error ? error.message : "Failed to delete image",
                    };
                    }
                },

                /**
                 * Clear all cached images
                 */
                clearAll: async (): Promise<DeleteImageResponse> => {
                    try {
                    const allImages = await appRepository.getAllFiles(
                        indexDbObject.cached_img
                    );

                    // Delete all images one by one
                    const deletePromises = allImages.map((image: CachedImage) =>
                        appRepository.deleteFile(image.id!, indexDbObject.cached_img)
                    );

                    await Promise.all(deletePromises);

                    return {
                        success: true,
                        message: "All cached images cleared successfully",
                    };
                    } catch (error) {
                    console.error("Error clearing all images from cache:", error);
                    return {
                        success: false,
                        message:
                        error instanceof Error ? error.message : "Failed to clear all images",
                    };
                    }
                },

                /**
                 * Get cache statistics
                 */
                getStats: async () => {
                    try {
                    const allImages = await appRepository.getAllFiles(
                        indexDbObject.cached_img
                    );
                    const images = allImages as CachedImage[];

                    const totalSize = images.reduce(
                        (sum, image) => sum + (image.size || 0),
                        0
                    );
                    const fileTypes = images.reduce((acc, image) => {
                        acc[image.type] = (acc[image.type] || 0) + 1;
                        return acc;
                    }, {} as Record<string, number>);

                    return {
                        totalCount: images.length,
                        totalSize,
                        fileTypes,
                        success: true,
                    };
                    } catch (error) {
                    console.error("Error getting cache stats:", error);
                    return {
                        totalCount: 0,
                        totalSize: 0,
                        fileTypes: {},
                        success: false,
                    };
                    }
                },

                /**
                 * Check if an image exists in cache by name
                 */
                exists: async (
                    fileName: string
                ): Promise<{ exists: boolean; id?: number }> => {
                    try {
                    const allImages = await appRepository.getAllFiles(
                        indexDbObject.cached_img
                    );
                    const images = allImages as CachedImage[];

                    const existingImage = images.find((img) => img.name === fileName);

                    return {
                        exists: !!existingImage,
                        id: existingImage?.id,
                    };
                    } catch (error) {
                    console.error("Error checking if image exists:", error);
                    return {
                        exists: false,
                    };
                    }
                },
                };
