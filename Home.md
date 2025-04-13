# 📘 Document Management System – Docs

![image](https://github.com/user-attachments/assets/a87f2323-31cb-4f3f-93da-555555dd13c4)

## 🗂 Overview
The Document Management System (DMS) allows users to organize, upload, and manage documents within groups using a secure and role-based structure. Admins can create groups, add participants, and manage files. All file uploads are backed by Google Drive.

---

## ⚙️ Features

| Feature                         | Description                                       |
|-------------------------------|---------------------------------------------------|
| User Authentication            | JWT + bcrypt-based sign-up/sign-in               |
| Google Drive Integration       | OAuth2 upload flow with token management         |
| Role Management                | Admins & Participants per group                  |
| Group-Based Access             | Files are grouped; access controlled             |
| File Upload/Download           | Files stored on Google Drive, metadata in DB     |
| Custom Middleware              | Server-side protection for secure access         |

---

## 🧱 Data Models

### `User`
```prisma
model User {
  id                   String  @id @unique @default(cuid())
  username             String  @unique
  password             String
  oauth                String  @unique
  participating_groups Group[] @relation("participants")
  admin_groups         Group[]  @relation("admins")
}

```
<h3 data-start="1769" data-end="1780" class=""><code data-start="1773" data-end="1780">Group</code></h3>
<pre class="overflow-visible!" data-start="1781" data-end="1995"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">prisma</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-prisma"><span>model Group {
  id           String @id @unique @default(cuid())
  name         String
  participants User[] @relation("participants")
  admins       User[] @relation("admins")
  files        File[]
}
</span></code></div></div></pre>
<h3 data-start="1997" data-end="2007" class=""><code data-start="2001" data-end="2007">File</code></h3>
<pre class="overflow-visible!" data-start="2008" data-end="2201"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">prisma</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-prisma"><span>model File {
  id      String  @id @unique @default(cuid())
  url     String
  name    String?
  groupId String?
  Group   Group?  @relation(fields: [groupId], references: [id])
}
</span></code></div></div></pre>
<hr data-start="2203" data-end="2206" class="">
<h2 data-start="2208" data-end="2227" class="">🛠 API Endpoints</h2>
<h3 data-start="2229" data-end="2240" class="">🧑 Auth</h3>
<ul data-start="2241" data-end="2338">
<li data-start="2241" data-end="2289" class="">
<p data-start="2243" data-end="2289" class=""><code data-start="2243" data-end="2262">POST /auth/signup</code> – <code data-start="2265" data-end="2289">{ username, password }</code></p>
</li>
<li data-start="2290" data-end="2338" class="">
<p data-start="2292" data-end="2338" class=""><code data-start="2292" data-end="2311">POST /auth/signin</code> – <code data-start="2314" data-end="2338">{ username, password }</code></p>
</li>
</ul>
<h3 data-start="2340" data-end="2351" class="">📁 File</h3>
<ul data-start="2352" data-end="2512">
<li data-start="2352" data-end="2414" class="">
<p data-start="2354" data-end="2414" class=""><code data-start="2354" data-end="2368">POST /upload</code> – Upload a file (requires Google OAuth token)</p>
</li>
<li data-start="2415" data-end="2462" class="">
<p data-start="2417" data-end="2462" class=""><code data-start="2417" data-end="2438">GET /files/:groupId</code> – List files in a group</p>
</li>
<li data-start="2463" data-end="2512" class="">
<p data-start="2465" data-end="2512" class=""><code data-start="2465" data-end="2494">GET /files/download/:fileId</code> – Download a file</p>
</li>
</ul>
<h3 data-start="2514" data-end="2526" class="">👥 Group</h3>
<ul data-start="2527" data-end="2665">
<li data-start="2527" data-end="2570" class="">
<p data-start="2529" data-end="2570" class=""><code data-start="2529" data-end="2542">POST /group</code> – Create group (Admin only)</p>
</li>
<li data-start="2571" data-end="2625" class="">
<p data-start="2573" data-end="2625" class=""><code data-start="2573" data-end="2605">POST /group/:id/addParticipant</code> – Add user to group</p>
</li>
<li data-start="2626" data-end="2665" class="">
<p data-start="2628" data-end="2665" class=""><code data-start="2628" data-end="2644">GET /group/:id</code> – View group details</p>
</li>
</ul>
<h3 data-start="2667" data-end="2679" class="">🔒 Users</h3>
<ul data-start="2680" data-end="2751">
<li data-start="2680" data-end="2751" class="">
<p data-start="2682" data-end="2751" class=""><code data-start="2682" data-end="2697">GET /user/all</code> – ❗Returns all users, unprotected (secure this route)</p>
</li>
</ul>
<hr data-start="2753" data-end="2756" class="">
<h2 data-start="2758" data-end="2788" class="">☁️ Google Drive Integration</h2>
<ul data-start="2790" data-end="3017">
<li data-start="2790" data-end="2835" class="">
<p data-start="2792" data-end="2835" class="">Uses Google OAuth2 flow to get access token</p>
</li>
<li data-start="2836" data-end="2909" class="">
<p data-start="2838" data-end="2909" class="">Access token returned and stored in cookie (⚠️ not HTTPOnly → insecure)</p>
</li>
<li data-start="2910" data-end="3017" class="">
<p data-start="2912" data-end="3017" class="">File upload handled via:<br data-start="2936" data-end="2939">
<code data-start="2941" data-end="3017">POST https://www.googleapis.com/upload/drive/v3/files?uploadType=multipart</code></p>
</li>
</ul>
<blockquote data-start="3019" data-end="3094">
<p data-start="3021" data-end="3094" class=""><strong data-start="3021" data-end="3030">Issue</strong>: Public access must be manually enabled. Tokens expire quickly.</p>
</blockquote>
<hr data-start="3096" data-end="3099" class="">
<h2 data-start="3101" data-end="3123" class="">🚀 Deployment Stack</h2>
<div class="pointer-events-none relative left-[50%]! flex w-[100cqw] translate-x-[-50%] justify-center *:pointer-events-auto"><div class="tableContainer horzScrollShadows">
Layer | Service
-- | --
Backend | Render
Frontend | Vercel → Moved to Render
Database | Neon (PostgreSQL)
Cloud | Google Drive
Notes | Subdomain + cookie issues with secure browsers like Brave

</div></div>
<hr data-start="3392" data-end="3395" class="">
<h2 data-start="3397" data-end="3423" class="">🧪 Known Issues / TODOs</h2>
<ul data-start="3425" data-end="3795">
<li data-start="3425" data-end="3499" class="">
<p data-start="3427" data-end="3499" class="">🔐 Secure token flow (move to server-side or find secure storage method)</p>
</li>
<li data-start="3500" data-end="3545" class="">
<p data-start="3502" data-end="3545" class="">🧑‍🤝‍🧑 <code data-start="3511" data-end="3522">/user/all</code> route needs protection</p>
</li>
<li data-start="3546" data-end="3611" class="">
<p data-start="3548" data-end="3611" class="">📄 Middleware cookie issues in Next.js – custom middleware used</p>
</li>
<li data-start="3612" data-end="3657" class="">
<p data-start="3614" data-end="3657" class="">🧭 Pagination currently handled on frontend</p>
</li>
<li data-start="3658" data-end="3716" class="">
<p data-start="3660" data-end="3716" class="">☁️ Better DevOps: consider AWS / consolidated deployment</p>
</li>
<li data-start="3717" data-end="3795" class="">
<p data-start="3719" data-end="3795" class="">🌐 Consider switching frontend from Next.js to vanilla React for flexibility</p></li></ul>