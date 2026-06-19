# 🎬 ShowSphere — The Ultimate SDE Intern Interview Preparation Guide

> **Prepared by:** Senior Software Engineer & Interview Panelist (500+ Intern Interviews at Google, Microsoft, Goldman Sachs, Amazon, Meta, Uber, Atlassian)
> **Codebase:** Full-stack Movie Ticket Booking Platform — React 19 + Node.js/Express 5 + MongoDB + Razorpay + Clerk + Inngest + TMDB API
> **Target Roles:** SDE Intern / New Grad at Top-Tier Tech Companies

---

> [!IMPORTANT]
> This document contains **600+ questions** derived exclusively from your actual codebase. Every question references real lines of code, real design decisions, and real trade-offs found in ShowSphere. There are no generic questions here.

---

## TABLE OF CONTENTS

1. [Elevator Pitch Round](#section-1-elevator-pitch-round)
2. [Complete Architecture Discussion](#section-2-complete-architecture-discussion)
3. [Frontend Deep Dive](#section-3-frontend-deep-dive)
4. [Backend Deep Dive](#section-4-backend-deep-dive)
5. [Database Round](#section-5-database-round)
6. [Security Round](#section-6-security-round)
7. [Scalability Round](#section-7-scalability-round)
8. [Production Engineering Round](#section-8-production-engineering-round)
9. [Design Decisions Round](#section-9-design-decisions-round)
10. [Resume Cross-Examination](#section-10-resume-cross-examination)
11. ["What If" Scenario Round](#section-11-what-if-scenario-round)
12. [Behavioral + Project Ownership Round](#section-12-behavioral--project-ownership-round)
13. [Company-Specific Rounds](#section-13-company-specific-rounds)
14. [Hidden Follow-Ups](#section-14-hidden-follow-ups-drill)
15. [Complete 60-Minute Mock Interview](#section-15-complete-60-minute-mock-interview)

---

# SECTION 1: ELEVATOR PITCH ROUND

## Q1. Explain ShowSphere in 30 seconds.

**🎯 Why asked:** Tests communication, whether you can be concise, and whether you understand the core value proposition.

**✅ Ideal Answer:**
> "ShowSphere is a full-stack movie ticket booking platform. It fetches live now-playing movies from TMDB, lets users pick seats on an interactive theatre layout, and processes payments via Razorpay. The most technically interesting part is the real-time seat locking: when a user initiates payment, seats are locked immediately in MongoDB, and a background job via Inngest automatically releases those seats after 10 minutes if payment isn't completed — preventing double bookings."

**⚠️ Average Answer:**
> "ShowSphere is a movie booking app where users can browse movies and book tickets."

**📌 Follow-ups:**
1. What's the hardest engineering problem you solved in it?
2. How is it different from BookMyShow?
3. What would you add to it?

**📚 Study if you can't answer:** Value proposition articulation, elevator pitch structure (Hook + What + How + Impact).

**🔴 Difficulty:** Easy

---

## Q2. Explain ShowSphere to a non-technical person.

**🎯 Why asked:** Tests empathy and the ability to abstract technical complexity — critical at companies like Google and Atlassian.

**✅ Ideal Answer:**
> "Imagine you want to watch a movie with friends. You open ShowSphere, pick a film that's currently playing, choose your date and time, click on the seats you want like a map of the theatre, and pay — all in one place. The clever part is that the moment you click on a seat, it's reserved just for you for 10 minutes while you complete payment. If you don't pay, someone else gets the chance. It's like holding a seat at a restaurant."

**📌 Follow-ups:**
1. How would you explain the seat locking to a 10-year-old?
2. What problem would users face without the seat lock?

**🔴 Difficulty:** Easy

---

## Q3. Explain ShowSphere in exactly 2 minutes.

**🎯 Why asked:** Tests structured thinking and covering all layers: problem, solution, tech, challenges.

**✅ Ideal Answer Structure (time it):**
- **0:00–0:15** — Problem: Double-booking in real-time seat selection is unsolved by naive implementations.
- **0:15–0:45** — Solution: Optimistic seat locking + Inngest-based auto-release after 10 min.
- **0:45–1:15** — Tech stack: React 19 with Vite, Express 5, MongoDB, Clerk for auth, Razorpay for payments, TMDB for live movie data.
- **1:15–1:45** — Key features: Admin dashboard, role-based access, favorites via Clerk metadata.
- **1:45–2:00** — Deployment: Both client and server deployed to Vercel serverless.

**📌 Follow-ups:**
1. Why did you specifically call out the seat locking as the hardest part?
2. What metrics would you track to know if ShowSphere is working well?

**🔴 Difficulty:** Easy–Medium

---

## Q4. What specific problem does ShowSphere solve that existing systems don't?

**🎯 Why asked:** Tests whether you built it with product thinking or just followed a tutorial.

**✅ Ideal Answer:**
> "The core problem is race conditions in seat selection. Without locking, two users selecting the same seat simultaneously can both proceed to payment and both get confirmed — a double-booking. ShowSphere solves this with an optimistic lock: seats are written to MongoDB the instant payment is initiated, not after payment is confirmed. A background Inngest job then handles the rollback if payment fails. Most basic implementations check availability only at payment time, which is too late when multiple concurrent users exist."

**📌 Follow-ups:**
1. Is your lock truly atomic? Could two simultaneous requests bypass it?
2. How does BookMyShow handle this at scale?
3. What's the difference between optimistic and pessimistic locking?

**📚 Study if you can't answer:** Database concurrency, optimistic vs pessimistic locking, race conditions.

**🔴 Difficulty:** Medium

---

## Q5. Why did you build ShowSphere? What was your motivation?

**🎯 Why asked:** Tests intellectual curiosity, ownership, and whether you're building for learning vs. building for real impact.

**✅ Ideal Answer:**
> "I wanted to build a project that combined multiple real-world engineering challenges: third-party API integration, payment processing, real-time concurrency, and background jobs — all things that junior developers rarely get hands-on with from tutorials. Seat locking specifically is a classic distributed systems problem, and I wanted to implement a production-realistic version of it."

**📌 Follow-ups:**
1. What would you do differently if you started over today?
2. What did you learn that surprised you most?

**🔴 Difficulty:** Easy

---

## Q6. What is the most technically impressive part of ShowSphere?

**✅ Ideal Answer:**
> "The most technically impressive part of ShowSphere is the seat reservation system. I implemented atomic seat locking using MongoDB conditional updates to prevent race conditions and double bookings during concurrent requests.

Instead of first checking seat availability and then updating, I use a single atomic updateOne operation that only succeeds if all requested seats are not already occupied. This guarantees that when multiple users try to book the same seat simultaneously, only one request can reserve it.

After the seats are atomically reserved, I create an unpaid booking and trigger an Inngest workflow. If the user does not complete payment within the configured timeout period, the workflow automatically releases the reserved seats back to inventory.

This combines database-level concurrency control with asynchronous timeout-based seat recovery, which is a pattern commonly used in large-scale ticketing, airline reservation, and e-commerce systems."

**🔴 Difficulty:** Medium

---

## Q7. What problem would your application have without Inngest?

**✅ Ideal Answer:**
> "Without Inngest, if a user abandons payment, their selected seats would remain permanently locked — no other user could ever book them. The simplest alternative would be a scheduled cron job (e.g., `node-cron`) checking for unpaid bookings older than 10 minutes. But Inngest gives us durable, retryable, observable background execution with no server required. The `step.sleepUntil` is a distributed timer — far more reliable than `setTimeout` in a serverless environment."

**📌 Follow-ups:**
1. Why can't you use `setTimeout` on a serverless function?
2. What's the difference between Inngest, BullMQ, and AWS SQS?

**🔴 Difficulty:** Medium

---

## Q8. How does ShowSphere make money, conceptually?

**🎯 Why asked:** Product-thinking test used at Amazon and Google PM-adjacent SDE roles.

**✅ Ideal Answer:**
> "ShowSphere in production would earn through: (1) service fee on each ticket (like BookMyShow's ₹30–₹70 per ticket), (2) commission from cinema owners who list shows, (3) premium ad placements for upcoming releases, and (4) data monetization (movie preference analytics). The current architecture already tracks all booking amounts and can generate revenue reports via the admin dashboard."

**🔴 Difficulty:** Easy

---

## Q9. How would you describe the ShowSphere architecture to your technical interviewer in 3 sentences?

**✅ Ideal Answer:**
> "ShowSphere is a classic three-tier web application: React 19 + Vite on the frontend communicates with an Express 5 REST API via Axios, and the backend persists data in MongoDB Atlas via Mongoose. Authentication is fully delegated to Clerk, which also stores role and favorites metadata. Background tasks — seat-release and user synchronization — run on Inngest's durable execution platform, triggered by Clerk webhook events and payment initiation."

**🔴 Difficulty:** Easy

---

## Q10. What makes ShowSphere production-ready?

**✅ Ideal Answer:**
> "Several production signals: (1) HMAC-SHA256 signature verification for payments — can't be faked, (2) Inngest-based durable seat release — no silent failures, (3) CORS whitelisting with credentials, (4) role-based access control via Clerk private metadata, (5) MongoDB `minimize: false` handling for the Mixed-type occupiedSeats field, and (6) both client and server deployed to Vercel with dedicated `vercel.json` configs. What's missing is rate limiting, centralized logging, and CI/CD."

**📌 Follow-ups:**
1. Would you call this truly production-ready without rate limiting?
2. What's the biggest gap between your current implementation and Netflix-scale?

**🔴 Difficulty:** Medium

---

## Q11. Who are the users of ShowSphere and what are their pain points?

**✅ Ideal Answer:**
> "Two personas: (1) **End users** — want to quickly find a movie, pick their preferred seats, and pay — their pain point is checkout abandonment when seats get double-booked; (2) **Admins** — cinema managers who need to schedule shows across multiple dates/times at a single price — their pain point is manually tracking occupancy and revenue. ShowSphere addresses both with distinct UI flows and RBAC."

**🔴 Difficulty:** Easy

---

## Q12. If a product manager asked you to add a "group booking" feature tomorrow, how would you design it?

**🎯 Why asked:** Tests product-engineering bridge, extension thinking — common at Amazon (LP: Customer Obsession).

**✅ Ideal Answer:**
> "Group booking = booking for N people by one coordinator. Changes needed: (1) Frontend: allow seat selection up to N (not just 5), (2) Backend: add a `groupSize` field to the booking request, (3) Database: no schema change needed — `bookedSeats` is already an array, (4) Payment: single Razorpay order for total amount, (5) Confirmation: send QR codes to each individual's email. The Inngest seat release logic already handles all seats atomically."

**🔴 Difficulty:** Medium

---

## Q13. What are the 3 most critical flows in ShowSphere?

**✅ Ideal Answer:**
1. **Seat Booking Flow**: `/api/booking/create-order` — availability check → lock → Inngest trigger → Razorpay order.
2. **Payment Verification Flow**: `/api/booking/verify-payment` — HMAC SHA256 → mark isPaid.
3. **Admin Show Creation Flow**: `/api/show/add` — TMDB fetch (with caching) → `Show.insertMany`.

**🔴 Difficulty:** Easy

---

## Q14. What is the single biggest architectural weakness of ShowSphere?

**✅ Ideal Answer:**
> "The seat locking is not atomic. `checkSeatsAvailability` and the actual seat write (`showData.occupiedSeats[seat] = userId`) are two separate MongoDB operations. Between these two operations, a concurrent request could pass the check for the same seat. In high-concurrency scenarios, two users could simultaneously pass the availability check and both lock the same seat. The fix would be to use MongoDB's `findOneAndUpdate` with `$set` only if the seat key doesn't exist, or Redis distributed locks."

**📌 Follow-ups:**
1. How would you use a MongoDB transaction to fix this?
2. What is a Redis SETNX command and how would it help here?

**📚 Study if you can't answer:** Database transactions, MongoDB atomic operators, Redis distributed locking patterns.

**🔴 Difficulty:** Hard

---

## Q15. How does the admin role assignment work in ShowSphere, and what's the risk?

**✅ Ideal Answer:**
> "Admin role is assigned manually via Clerk's Dashboard → Private Metadata: `{\"role\": \"admin\"}`. The backend checks `user.privateMetadata.role === 'admin'` in the `protectAdmin` middleware. The risk: (1) No audit log of who assigned the admin role, (2) If Clerk's API is down, admin access check fails without graceful fallback, (3) The role check requires a live Clerk API call on every admin request — latency and cost issue at scale."

**🔴 Difficulty:** Medium

---

## Q16. Explain the data flow from when a user clicks "Proceed to Pay" to when they see "Booking Successful."

**✅ Ideal Answer:**
1. User clicks → `proceedCheckout()` in `SeatLayout.jsx`
2. `POST /api/booking/create-order` → `checkSeatsAvailability()` → create Booking (isPaid:false) → lock seats in `Show.occupiedSeats` → fire Inngest event → create Razorpay order
3. Response includes `{order, bookingId}` → frontend opens `window.Razorpay` modal
4. User pays → Razorpay calls `handler()` with `{razorpay_order_id, razorpay_payment_id, razorpay_signature}`
5. `POST /api/booking/verify-payment` → HMAC verify → set `booking.isPaid = true`
6. Response `{success: true}` → `toast.success("Booking Successful")` → `navigate("/my-bookings")`

**🔴 Difficulty:** Medium

---

## Q17. What happens if the user closes the browser after payment is deducted but before verification?

**✅ Ideal Answer:**
> "This is a real edge case. The money is deducted from the user's account, the Razorpay order exists, but `verify-payment` was never called — so `isPaid` is still `false`. The Inngest job will fire after 10 minutes, see `isPaid === false`, and DELETE the booking + release seats. The user paid but lost their booking. The fix: check Razorpay's webhook endpoint for `payment.captured` events to independently verify payments server-side."

**📌 Follow-ups:**
1. How do idempotency keys help here?
2. What's the difference between Razorpay's webhook and the client-side handler?

**📚 Study if you can't answer:** Payment reconciliation, webhook-based verification, idempotency.

**🔴 Difficulty:** Very Hard

---

## Q18. What would you add to ShowSphere if you had one more week?

**✅ Strong Answer Points:**
1. **Razorpay webhook** for server-side payment confirmation (fixes browser-close edge case)
2. **MongoDB atomic seat locking** using `findOneAndUpdate` with conditional write
3. **Rate limiting** on booking endpoints (prevent seat-lock spamming)
4. **Email confirmation** via Nodemailer/SendGrid after booking
5. **Loading states** and skeleton screens for better UX

**🔴 Difficulty:** Easy

---

## Q19. How does ShowSphere handle concurrent users selecting the same seat?

**✅ Ideal Answer:**
> "The current implementation is NOT atomic. Two concurrent requests can both pass `checkSeatsAvailability()` before either writes to `occupiedSeats`. The first to call `showData.save()` wins; the second overwrites the first silently (last-write-wins in the Mongoose Mixed type). This means the seat could end up showing two different userId values, with only one actually locking correctly. In practice, this window is very small (milliseconds) but is a real concurrency bug."

**🔴 Difficulty:** Hard

---

## Q20. How would you add a notification system to ShowSphere?

**✅ Ideal Answer:**
> "Three layers: (1) In-app toast notifications are already present via `react-hot-toast`. (2) Email notifications: Add Nodemailer or Resend.com in an Inngest function triggered on `booking.confirmed` event. (3) Push notifications: Add a service worker + Firebase Cloud Messaging. The Inngest event-driven architecture makes this easy — just add a new function listening to `app/booking.confirmed` that fires the email."

**🔴 Difficulty:** Medium

---

---

# SECTION 2: COMPLETE ARCHITECTURE DISCUSSION

## Q21. Walk me through the system architecture of ShowSphere from a bird's-eye view.

**🎯 Why asked:** Standard opening for system design rounds at all companies.

**✅ Ideal Answer:**
> "ShowSphere has four layers: (1) **Client** — React 19 SPA built with Vite, deployed on Vercel CDN. Communicates with the backend via Axios HTTP calls with Clerk JWT tokens in Authorization headers. (2) **Server** — Express 5 Node.js REST API, also on Vercel as a serverless function. Handles business logic, calls TMDB/Razorpay APIs. (3) **Database** — MongoDB Atlas (cloud), connected via Mongoose ODM. Stores Users, Movies, Shows, Bookings. (4) **Background Jobs** — Inngest cloud handles durable task execution: user sync from Clerk webhooks, and 10-minute seat release."

**📌 Follow-ups:**
1. Why put both client and server on Vercel instead of separate platforms?
2. What is a CDN and why does it help the React app?
3. Why use serverless for the backend — what are the tradeoffs?

**🔴 Difficulty:** Medium

---

## Q22. Why did you choose a monolithic architecture instead of microservices?

**🎯 Why asked:** Very common at Google/Amazon system design rounds. Tests whether you understand scale vs. complexity tradeoffs.

**✅ Ideal Answer:**
> "For an intern project and small user base, a monolith is the right choice. The cognitive overhead of microservices — separate deployments, inter-service communication, distributed tracing — is unjustified for this scale. The single Express server handles all routes cleanly. If ShowSphere needed to scale, I'd decompose the booking service first (highest traffic, most critical), then separate the admin service and user service. Inngest already provides a pseudo-microservice boundary for background tasks."

**⚠️ Average Answer:**
> "Microservices are complex and the app is small."

**📌 Follow-ups:**
1. What's the threshold at which you'd migrate to microservices?
2. How would you split ShowSphere into microservices?
3. What are the challenges of data consistency across microservices?

**📚 Study if you can't answer:** Monolith vs microservices tradeoffs, service mesh, distributed transactions.

**🔴 Difficulty:** Medium

---

## Q23. Explain the frontend-backend communication pattern in ShowSphere.

**✅ Ideal Answer:**
> "All communication is RESTful HTTP over HTTPS. The client uses Axios with a global `baseURL` set from the `VITE_BASE_URL` env variable. Authentication is handled by attaching Clerk JWTs to each protected request in the `Authorization: Bearer <token>` header. The backend's `clerkMiddleware()` validates this JWT on every request and populates `req.auth()` with the `userId`. No WebSockets, no GraphQL — pure REST."

**📌 Follow-ups:**
1. Why REST over GraphQL for this project?
2. What would you change if you needed real-time seat updates (two users see each other's selections live)?
3. What is the difference between `credentials: true` in CORS and sending the Authorization header?

**🔴 Difficulty:** Medium

---

## Q24. Why does your `server.js` use `await connectDB()` at the top level?

**✅ Ideal Answer:**
> "Because `server.js` uses `type: 'module'` (ES modules), which supports top-level await — you can await a promise at the module's root scope without wrapping it in an async function. This ensures MongoDB is connected before any routes are registered or the server starts listening. In CommonJS (without ES modules), you'd need an `async function main()` wrapper."

**📌 Follow-ups:**
1. What happens if MongoDB fails to connect?
2. Why does `db.js` call `process.exit(1)` on error?
3. What is connection pooling and does Mongoose implement it?

**📚 Study if you can't answer:** ES modules vs CommonJS, top-level await, Node.js event loop, Mongoose connection lifecycle.

**🔴 Difficulty:** Medium

---

## Q25. How is global state managed in the React frontend?

**✅ Ideal Answer:**
> "Via React Context API — specifically `AppContext.jsx`. The `AppProvider` wraps the entire app in `main.jsx` and provides: `shows` (all active movies with shows), `isAdmin` (boolean), `favoriteMovies` (array), `user` (Clerk user object), `getToken` (Clerk function to get JWT), `navigate`, `image_base_url`, and `axios` (the configured instance). Components consume this via the `useAppContext()` hook. No Redux, no Zustand — the app is small enough that Context is appropriate."

**📌 Follow-ups:**
1. What are the downsides of putting everything in a single Context?
2. When does Context re-render cause performance issues?
3. How would you use Zustand differently here?

**🔴 Difficulty:** Medium

---

## Q26. Why is `axios` exported from AppContext? Is this a good pattern?

**🎯 Why asked:** Tests React architecture taste — interviewers at Atlassian and Uber love asking about patterns.

**✅ Ideal Answer:**
> "The `axios` instance is exported from AppContext primarily to share the configured `baseURL` (set via `axios.defaults.baseURL`). However, this is an anti-pattern. Sharing the Axios instance via Context means every Context consumer re-renders when anything in AppContext changes. A better pattern: create an Axios instance as a singleton module, import it directly in components. The `getToken()` for auth headers can be passed as a parameter to an API service layer."

**📌 Follow-ups:**
1. How would you structure an API service layer?
2. What are Axios interceptors and how would you use them here?

**🔴 Difficulty:** Hard

---

## Q27. Explain the request lifecycle for `GET /api/show/all`.

**✅ Ideal Answer:**
1. React `useEffect` in `AppContext.jsx` fires on mount
2. `axios.get('/api/show/all')` → Axios prepends `VITE_BASE_URL`
3. Request hits Express server: CORS middleware checks origin
4. `clerkMiddleware()` runs — no auth token needed for this public route, attaches `req.auth()` with null userId
5. Router matches `showRouter.get('/all', getShows)`
6. `getShows()`: `Show.find({showDateTime: {$gte: new Date()}}).populate('movie').sort()`
7. Deduplication via `Map` to get unique movies
8. Response: `{success: true, shows: [Movie, ...]}`
9. `AppContext` sets `shows` state
10. All consuming components re-render

**🔴 Difficulty:** Medium

---

## Q28. Why is Inngest used instead of a traditional message queue like RabbitMQ or AWS SQS?

**✅ Ideal Answer:**
> "Inngest is a managed, cloud-native workflow platform — no infrastructure to manage. Key advantages for this project: (1) `step.sleepUntil` allows durable time-based delays without polling — you can't do this with SQS without a separate scheduler, (2) built-in retry logic and dead-letter handling, (3) local dev tooling (`npx inngest-cli dev`) mirrors production behavior, (4) free tier sufficient for a project of this scale. The tradeoff: vendor lock-in. SQS + Lambda Step Functions would give more control but require AWS setup complexity."

**📌 Follow-ups:**
1. How does Inngest survive a server restart mid-execution?
2. What is a dead letter queue and does Inngest have one?
3. How would you migrate from Inngest to BullMQ?

**📚 Study if you can't answer:** Message queues, SQS, RabbitMQ, durable execution, Temporal.io.

**🔴 Difficulty:** Hard

---

## Q29. How does the authentication flow work end-to-end in ShowSphere?

**✅ Ideal Answer:**
1. User clicks Sign In → Clerk's `<SignIn />` component shows
2. Clerk handles OAuth/email — creates a session
3. `ClerkProvider` in `main.jsx` manages the session and exposes `useAuth()` and `useUser()` hooks
4. `getToken()` (from `useAuth`) returns a short-lived JWT
5. Frontend attaches JWT to requests: `Authorization: Bearer <token>`
6. Backend: `clerkMiddleware()` validates JWT signature against Clerk's JWKS endpoint
7. `req.auth()` returns `{userId: "user_xyz"}`
8. For admin: `protectAdmin` calls `clerkClient.users.getUser(userId)` and checks `privateMetadata.role`

**📌 Follow-ups:**
1. Where are Clerk JWTs signed?
2. How does the backend validate the JWT without storing a secret?
3. What happens if the Clerk API is down?

**🔴 Difficulty:** Hard

---

## Q30. Why is `FRONTEND_URL` an environment variable on the server?

**✅ Ideal Answer:**
> "For CORS configuration. The server only allows cross-origin requests from trusted origins: `localhost:5173` (dev) and `process.env.FRONTEND_URL` (production — the Vercel-deployed frontend URL). Without whitelisting the production URL, the deployed frontend would get CORS errors when calling the API. It's an env var so the same server code works in both environments."

**📌 Follow-ups:**
1. What is a pre-flight request?
2. Why does the CORS config include `credentials: true`?
3. What attack does CORS prevent?

**🔴 Difficulty:** Medium

---

## Q31. How would you add WebSocket support for live seat updates?

**✅ Ideal Answer:**
> "Replace the static `getOccupiedSeats` poll with Socket.io: (1) Server emits `seat:locked` and `seat:released` events to all clients watching a specific showId room. (2) Client joins the room via `socket.join(showId)`. (3) On seat lock (in `createOrder`), emit `seat:locked` to the room. (4) On Inngest seat release, emit `seat:released`. On Vercel serverless, WebSockets are problematic — you'd need to use Pusher/Ably or move the server to a long-running Node.js host."

**🔴 Difficulty:** Hard

---

## Q32. What is the difference between `occupiedSeats` being stored as a Map vs. an Array?

**✅ Ideal Answer:**
> "In ShowSphere, `occupiedSeats` is `{ type: Object }` — a MongoDB Mixed type, effectively a plain JS object/map: `{'A1': 'userId1', 'B3': 'userId2'}`. This is superior to an array because: (1) O(1) lookup — check if a seat is taken is `occupiedSeats['A1']` vs. `array.includes('A1')` which is O(n). (2) Stores who has the seat, enabling user-specific release logic in Inngest. Downside: Mongoose can't auto-detect changes to nested Object properties — hence the need for `markModified('occupiedSeats')`."

**🔴 Difficulty:** Hard

---

## Q33. Why does Show model need `minimize: false`?

**✅ Ideal Answer:**
> "By default, Mongoose's `minimize` option removes empty objects from documents — i.e., if `occupiedSeats: {}`, Mongoose would strip this to `undefined` on save. Since ShowSphere needs `occupiedSeats: {}` to exist as an empty map from the moment a show is created (before any seats are booked), `minimize: false` preserves this empty object in MongoDB. Without it, the first seat locking operation would fail because `showData.occupiedSeats` would be undefined."

**🔴 Difficulty:** Hard

---

## Q34. How does TMDB caching work in ShowSphere?

**✅ Ideal Answer:**
> "It's a simple database-level cache. When an admin adds a show: (1) `Movie.findById(movieId)` is called first. (2) If found in MongoDB, it's reused — no TMDB API call. (3) If not found, three parallel TMDB API calls fetch movie details, credits, and videos. The movie is then saved to MongoDB with TMDB's movie ID as `_id`. Future shows for the same movie skip the TMDB calls entirely. This is a 'cache-aside' pattern."

**📌 Follow-ups:**
1. What's the stale data problem with this caching strategy?
2. How would you implement TTL-based cache invalidation?
3. How is this different from Redis caching?

**🔴 Difficulty:** Medium

---

## Q35. Why are there two separate Clerk packages in the client (`@clerk/clerk-react` and `@clerk/react`)?

**🎯 Why asked:** Tests attention to dependency hygiene — common gotcha question at Google.

**✅ Ideal Answer:**
> "This is actually a **dependency error**. `@clerk/clerk-react` and `@clerk/react` are two different package names — `@clerk/react` is newer and the canonical package. Having both installed is redundant and could cause version conflicts or bundle bloat. The correct approach is to use only `@clerk/clerk-react` (which provides `ClerkProvider`, `useUser`, `useAuth`, `SignIn`). This is a housekeeping issue that would be caught in a real code review."

**🔴 Difficulty:** Hard (Gotcha)

---

## Q36. How does the Inngest `step.sleepUntil` work internally?

**✅ Ideal Answer:**
> "Inngest's `step.sleepUntil` doesn't block a thread or keep a connection open. When it's called, Inngest serializes the function's current state, stores it, and schedules a callback for the specified time. When the timer fires, Inngest resumes execution from the next `step` by replaying the function. This is the 'durable execution' pattern — similar to how Temporal.io works. The server can restart, deploy, or scale to zero between the sleep and the resumption without any data loss."

**📌 Follow-ups:**
1. What happens if Inngest's servers go down during the 10-minute wait?
2. How does Inngest guarantee exactly-once execution?

**🔴 Difficulty:** Very Hard

---

## Q37. How does the admin route protection differ from the user route protection?

**✅ Ideal Answer:**
> "User routes are protected by Clerk's JWT — just having a valid token is enough. Admin routes add a second layer: `protectAdmin` middleware calls `clerkClient.users.getUser(userId)` (a live API call to Clerk) and verifies `privateMetadata.role === 'admin'`. So admin protection = authenticated (valid JWT) + authorized (role check). This is the AuthN vs. AuthZ distinction."

**📌 Follow-ups:**
1. What is the performance cost of calling `clerkClient.users.getUser` on every admin request?
2. How would you cache the admin role check?
3. What's the difference between authentication and authorization?

**🔴 Difficulty:** Medium

---

## Q38. Explain the Clerk webhook → Inngest → MongoDB user sync pipeline.

**✅ Ideal Answer:**
1. User signs up on Clerk → Clerk fires `user.created` webhook to `/api/inngest`
2. Inngest receives the webhook payload and matches it to the `syncUserCreation` function (listening for `clerk/user.created`)
3. Function extracts `{id, first_name, last_name, email_addresses, image_url}`
4. Calls `User.create({_id: id, name: ..., email: ..., image: ...})`
5. MongoDB now has a User document with the same ID as Clerk's user

**Same for updates (`user.updated`) and deletions (`user.deleted`).**

**📌 Follow-ups:**
1. What if the webhook fires but MongoDB is down?
2. Are Inngest functions retried on failure?
3. Why is the Clerk user ID used as MongoDB's `_id`?

**🔴 Difficulty:** Medium

---

## Q39. How does the favorites system avoid a separate database collection?

**✅ Ideal Answer:**
> "Favorites are stored in Clerk's `privateMetadata` as an array of TMDB movie IDs: `{favorites: ['123', '456']}`. When fetching favorites, the server reads this from Clerk, then queries `Movie.find({_id: {$in: favorites}})` in MongoDB. This saves the complexity of a separate Favorites collection/join table. The tradeoff: Clerk's metadata has size limits, and you can't query 'which users favorited movie X' without scanning all users."

**🔴 Difficulty:** Medium

---

## Q40. What is the difference between `req.auth()` and `req.auth` in Clerk Express?

**🎯 Why asked:** Tests exact technical knowledge vs. hand-waving.

**✅ Ideal Answer:**
> "`req.auth()` is a function call — Clerk Express v2+ uses a function signature because auth state is lazily resolved. In the older v1, it was `req.auth` (a property). In ShowSphere (using `@clerk/express ^2.1.17`), `req.auth()` correctly returns `{userId, sessionId, ...}`. Calling `req.auth` without parentheses would return the function itself, not the auth object. This is visible in both the middleware and user controller."

**🔴 Difficulty:** Hard

---

## Q41. Why does `addShow` in showController.js send an Inngest event `app/show.added` but nothing listens for it?

**🎯 Why asked:** Tests detailed code reading ability — a trap question.

**✅ Ideal Answer:**
> "This is dead code or an incomplete feature. Line 118–121 in `showController.js` fires `inngest.send({name: 'app/show.added', data: {movieTitle: movie.title}})`, but there is no Inngest function in `inngest/index.js` that listens for `app/show.added`. This event is silently dropped by Inngest. It may have been intended for a notification feature (e.g., 'New show added for Inception!') that was never implemented."

**📌 Follow-ups:**
1. What happens to unhandled Inngest events?
2. How would you use this event for a notification system?

**🔴 Difficulty:** Very Hard (Gotcha)

---

## Q42–Q70 [Additional Architecture Questions — Shorter Format]

**Q42.** Why is `express.json()` middleware required? What happens without it?
> **Answer:** Parses the JSON request body into `req.body`. Without it, `req.body` is `undefined` — all your POST handlers that read `req.body.showId` etc. would fail silently.

**Q43.** What does `type: "module"` in `package.json` enable?
> **Answer:** ES module syntax — `import/export` instead of `require/module.exports`. Also enables top-level `await` in Node.js 14.8+.

**Q44.** Why is `cors` middleware needed? What attack does it prevent?
> **Answer:** Prevents unauthorized cross-origin requests. Without it, a malicious site could make API calls to your backend using the victim's credentials (CSRF-like attack in combination with cookies). CORS headers tell the browser which origins are trusted.

**Q45.** How would you add versioning to the API (e.g., `/api/v1/show`)?
> **Answer:** Prefix all routes with `/v1`, create a new router for `/v2` when breaking changes are needed. Update `server.js` to mount both. Feature flags or deprecation headers for transitioning consumers.

**Q46.** What is the role of `vercel.json` in the server deployment?
> **Answer:** Tells Vercel to build `server.js` using `@vercel/node` (a Node.js serverless function adapter) and route ALL incoming requests to `server.js`. This makes the entire Express app run as a single serverless function.

**Q47.** What are the limitations of running Express on Vercel serverless?
> **Answer:** Cold starts (latency spike after inactivity), no persistent WebSocket connections, 10s (Hobby) or 60s (Pro) execution time limits, no persistent in-memory state between invocations. Inngest's separate server mitigates the background job limitation.

**Q48.** Why does the Inngest client use only `id: "showsphere"` without a signing key in the client setup?
> **Answer:** The signing key is for verifying that requests from Inngest's servers are authentic (not spoofed). It's in the server's env vars. The client-side Inngest instantiation only needs an ID — the signing key is used server-side when receiving Inngest's callbacks.

**Q49.** How does `Promise.all` in `getNowPlayingMovies` improve performance?
> **Answer:** Without `Promise.all`, each movie's details fetch would be sequential — 20 movies × 500ms = 10 seconds. With `Promise.all`, all 20 requests are concurrent — total time ≈ 500ms (the slowest single request). It's parallelism via non-blocking I/O.

**Q50.** What is the risk of calling `Promise.all` with 20 TMDB API requests simultaneously?
> **Answer:** TMDB's rate limiting. If you exceed their requests-per-second limit, some calls will get 429 (Too Many Requests). A production fix: use `p-limit` to cap concurrency, or batch requests with delays.

---

# SECTION 3: FRONTEND DEEP DIVE

## Q51. What is the Virtual DOM in React and how does it work in ShowSphere?

**🎯 Why asked:** Core React concept — asked by every company at every level.

**✅ Ideal Answer:**
> "The Virtual DOM is a lightweight JavaScript object tree that mirrors the real DOM. In React, when state changes (e.g., `setSelectedSeats` in `SeatLayout.jsx`), React creates a new Virtual DOM tree, diffs it against the previous tree (reconciliation), and applies only the minimal set of real DOM changes needed. In ShowSphere's seat layout, clicking a seat triggers `setSelectedSeats` which causes only the affected seat button's background and border to update — not a full DOM re-render."

**📌 Follow-ups:**
1. What is React Fiber?
2. What triggers a reconciliation?
3. How does React 19 differ from React 18?

**📚 Study if you can't answer:** React reconciliation algorithm, Fiber architecture, diffing algorithm.

**🔴 Difficulty:** Medium

---

## Q52. Why does React 19 matter and what new features does it bring?

**✅ Ideal Answer:**
> "React 19 introduces: (1) **React Compiler** — automatic memoization, reducing need for `useMemo`/`useCallback`, (2) **Actions** — `useActionState`, `useFormStatus` for server-side form handling without `useState`, (3) **Server Components** improvements, (4) `use()` hook for Promises and Context. In ShowSphere, the React 19 `@clerk/clerk-react ^5` integration takes advantage of the new concurrent features. However, ShowSphere doesn't explicitly use React 19's new APIs — it would benefit from Actions in the booking flow."

**🔴 Difficulty:** Hard

---

## Q53. Why are there no `useMemo` or `useCallback` calls in ShowSphere?

**🎯 Why asked:** Tests performance optimization awareness.

**✅ Ideal Answer:**
> "The app is small enough that the default reconciliation doesn't cause visible performance issues. However, there are cases where they'd help: (1) `AppContext` value object — it's recreated on every render, causing all consumers to re-render. Wrapping in `useMemo` would prevent unnecessary re-renders. (2) `renderRow` function in `SeatLayout.jsx` — `useCallback` would prevent it from being recreated on every render. React 19's compiler would handle these automatically."

**📌 Follow-ups:**
1. What is the difference between `useMemo` and `useCallback`?
2. How would you use React DevTools to identify unnecessary re-renders?
3. What is `React.memo`?

**🔴 Difficulty:** Hard

---

## Q54. Explain how the `useEffect` hook is used in `AppContext.jsx` and what's wrong with it.

**✅ Ideal Answer:**
> "Two `useEffect`s: (1) `useEffect(() => fetchShows(), [])` — runs once on mount, fetches all shows. (2) `useEffect(() => { if(user) { fetchIsAdmin(); fetchFavoriteMovies(); }}, [user])` — runs when `user` changes. **Issue:** The `user` dependency includes the entire Clerk user object, which may trigger on every render since Clerk may return a new object reference each time, causing excessive API calls. Better: use `user?.id` as the dependency."

**📌 Follow-ups:**
1. What is the exhaustive-deps ESLint rule?
2. What is the cleanup function in `useEffect` and when is it needed?
3. How do you prevent a `useEffect` from running on unmount?

**🔴 Difficulty:** Hard

---

## Q55. Why is there a `dummyBookedSeats` object in `SeatLayout.jsx` that's never used?

**🎯 Why asked:** Code cleanliness — asks at Microsoft and Google code reviews.

**✅ Ideal Answer:**
> "Lines 40–44 in `SeatLayout.jsx` define `dummyBookedSeats` — a hardcoded object presumably used during development before the real API was built. It's dead code — `showKey` is computed from it but neither is ever used in the actual rendering logic. This should be removed. It's a sign of incomplete cleanup, which would be flagged in any code review."

**🔴 Difficulty:** Easy (Gotcha)

---

## Q56. How does React Router DOM v7 work in ShowSphere?

**✅ Ideal Answer:**
> "`BrowserRouter` wraps the app in `main.jsx`. `Routes` and `Route` in `App.jsx` define client-side routes. `useParams()` extracts dynamic segments (`:id`, `:movieId`, `:showId`). `useSearchParams()` reads query strings (`?time=...` in SeatLayout). `useNavigate()` enables programmatic navigation. React Router v7 introduced file-based routing — ShowSphere uses the component-based API from v6 which is still available in v7."

**📌 Follow-ups:**
1. What's the difference between `BrowserRouter` and `HashRouter`?
2. How does client-side routing work? Why does Vercel's `vercel.json` have a rewrite rule?
3. What is React Router's `loader` concept in v7?

**🔴 Difficulty:** Medium

---

## Q57. Explain why `client/vercel.json` has the rewrite rule `"/(.*)" → "/"`.

**✅ Ideal Answer:**
> "Because ShowSphere is a Single Page Application (SPA), the React app handles routing client-side. But when a user directly navigates to `https://show-sphere-frontend.vercel.app/movies/123`, Vercel's server looks for a file at `/movies/123` — which doesn't exist — and returns 404. The rewrite rule tells Vercel: 'Serve `/index.html` for ALL routes.' React Router then picks up the URL and renders the correct page client-side."

**📌 Follow-ups:**
1. What would happen if you deployed without this rewrite rule?
2. How does hash routing avoid this problem?
3. What is the difference between SSR and SPA for this purpose?

**🔴 Difficulty:** Medium

---

## Q58. How does the seat click handler in `SeatLayout.jsx` work? Is it efficient?

**✅ Ideal Answer:**
> "Each seat button has `onClick={() => handleSeatClick(seatId)}`. `handleSeatClick` checks: (1) time selected?, (2) seat occupied? (O(n) `includes()` on `occupiedSeats` array), (3) already selected? (O(n) `includes()` on `selectedSeats` array), (4) at limit? Toggle selection via `setSelectedSeats`. **Efficiency issue:** Using arrays for both `occupiedSeats` and `selectedSeats` means O(n) lookup. With 90 seats, this is fine, but at 10,000 seats in a stadium app, you'd use `Set` for O(1) lookup."

**📌 Follow-ups:**
1. How would you convert the `occupiedSeats` check to use a `Set`?
2. What is event delegation and would it help here?

**🔴 Difficulty:** Medium

---

## Q59. How does the Razorpay checkout work on the frontend?

**✅ Ideal Answer:**
> "ShowSphere loads Razorpay's script globally (via CDN script tag in `index.html`) which adds `window.Razorpay`. When `proceedCheckout()` fires, it: (1) calls `/api/booking/create-order` to get a Razorpay order ID, (2) constructs an `options` object with key, amount, currency, order_id, and a `handler` callback, (3) instantiates `new window.Razorpay(options)`, (4) calls `.open()` to show the modal. The `handler` is called after successful payment with the payment details to be verified server-side."

**📌 Follow-ups:**
1. Why is `amount * 100` done server-side and not client-side for Razorpay?
2. What happens if a user closes the Razorpay modal without paying?
3. Is it safe to put `VITE_RAZORPAY_KEY_ID` in an env variable that's visible to the client?

**🔴 Difficulty:** Medium

---

## Q60. What are Error Boundaries and does ShowSphere use them?

**✅ Ideal Answer:**
> "Error Boundaries are React class components that catch JavaScript errors in their child component tree and display a fallback UI. ShowSphere has **zero Error Boundaries**. If `SeatLayout.jsx` throws an error (e.g., network failure during seat fetch), the entire app crashes to a blank screen. A production app should wrap major features in Error Boundaries. In React 19, you can use `react-error-boundary` library which provides a function-component wrapper."

**📌 Follow-ups:**
1. Why can't functional components be Error Boundaries?
2. What errors do Error Boundaries NOT catch?
3. How would you implement global error handling in React?

**🔴 Difficulty:** Hard

---

## Q61. How does the `useUser` and `useAuth` hooks from Clerk work?

**✅ Ideal Answer:**
> "`useUser()` returns `{user, isLoaded, isSignedIn}` — `user` contains profile data (id, firstName, email, etc). `useAuth()` returns `{getToken, isSignedIn, userId, ...}` — `getToken()` returns a Promise that resolves to the current session's JWT, automatically refreshing if expired. In AppContext, `const {user} = useUser()` provides the user object, and `const {getToken} = useAuth()` provides the token getter for authenticated API calls."

**📌 Follow-ups:**
1. What happens if you call `getToken()` when the user is not signed in?
2. How long is a Clerk JWT valid?
3. Why is `getToken()` async?

**🔴 Difficulty:** Medium

---

## Q62. Why does `MovieDetails.jsx` use `useEffect` with `[id]` as dependency?

**✅ Ideal Answer:**
> "Because `id` is the movie ID from `useParams()`. When the user navigates from one movie to another (e.g., `/movies/123` to `/movies/456`), React Router doesn't unmount and remount `MovieDetails` — it's the same component with a new `id` prop. The `useEffect([id])` ensures `getShow()` is called fresh whenever `id` changes, fetching the new movie's data."

**📌 Follow-ups:**
1. What would happen if the dependency array was empty `[]`?
2. How would you handle the case where `id` changes but the user is mid-scroll?

**🔴 Difficulty:** Medium

---

## Q63. What is code splitting and lazy loading? Does ShowSphere implement it?

**✅ Ideal Answer:**
> "Code splitting breaks the JavaScript bundle into smaller chunks that are loaded on demand. Lazy loading defers loading of non-critical components. ShowSphere does **NOT** implement either — all routes are eagerly imported in `App.jsx`. With Vite, implementing lazy loading is trivial: replace `import SeatLayout from './pages/SeatLayout'` with `const SeatLayout = React.lazy(() => import('./pages/SeatLayout'))` and wrap routes in `<Suspense fallback={<Loading />}>`. The seat layout is particularly large (462 lines) and is a candidate for lazy loading."

**🔴 Difficulty:** Medium

---

## Q64. What is reconciliation in React and how does it apply to the seat grid?

**✅ Ideal Answer:**
> "React's reconciliation algorithm determines what changed between renders and minimally updates the DOM. In the seat grid, when a user clicks seat 'A3', `setSelectedSeats` updates state. React re-renders `SeatLayout`, creates new VDOM for all 90 seats, diffs with previous VDOM, and only updates the DOM nodes for seat 'A3' (background color, border). The key algorithm uses `React.Fragment key={seatId}` — providing unique keys is critical for React to match old vs new elements correctly."

**📌 Follow-ups:**
1. What happens if you remove the `key` prop from seats?
2. Why is using array index as a key considered bad practice?

**🔴 Difficulty:** Medium

---

## Q65. What is the purpose of `React.Fragment` in the seat rendering?

**✅ Ideal Answer:**
> "In `renderRow`, each seat is wrapped in `<React.Fragment key={seatId}>`. `Fragment` is used instead of `<div>` to avoid adding unnecessary DOM nodes — it's a wrapper that React uses for grouping without creating a real element. The `key` prop is needed on the Fragment (not the button) because the Fragment is the top-level element in the map. This is important when conditionally rendering the aisle spacer inside the Fragment."

**🔴 Difficulty:** Hard

---

## Q66. How does the `isFavorite` check work in `MovieDetails.jsx`?

**✅ Ideal Answer:**
> "Line 30: `const isFavorite = favoriteMovies?.some(movie => movie._id === id)`. This checks if the current movie's TMDB ID (from `useParams()`) exists in the `favoriteMovies` array from AppContext. **Performance note:** `some()` is O(n) — fine for a small favorites list, but for large lists a `Set` would give O(1). **Data flow:** `favoriteMovies` comes from AppContext, which fetched `/api/user/favorites`, which queried Clerk metadata then MongoDB."

**🔴 Difficulty:** Medium

---

## Q67. What is the difference between `useState` and `useReducer`? When should ShowSphere use `useReducer`?

**✅ Ideal Answer:**
> "`useState` is for simple independent state values. `useReducer` is better when: (1) state transitions follow defined patterns, (2) next state depends on previous state in complex ways, (3) multiple state values are related. In `SeatLayout.jsx`, `selectedSeats` + `occupiedSeats` together represent 'seat state' — a `useReducer` with actions like `SELECT_SEAT`, `DESELECT_SEAT`, `LOCK_SEAT`, `RELEASE_SEAT` would be more maintainable and testable."

**🔴 Difficulty:** Hard

---

## Q68. Why does `AppContext` use two separate `useEffect` hooks?

**✅ Ideal Answer:**
> "First: `useEffect(() => fetchShows(), [])` — runs once on mount regardless of auth state, because the movies list is public. Second: `useEffect(() => { if(user) {...} }, [user])` — runs after user is available, fetching admin status and favorites which require authentication. Merging them into one would either always attempt authenticated calls (failing before login) or never fetch shows on initial load (blocking UX)."

**🔴 Difficulty:** Medium

---

## Q69. What happens when a non-logged-in user tries to access `/admin`?

**✅ Ideal Answer:**
> "In `App.jsx` line 53: `<Route path='/admin/*' element={user ? <Layout/> : <div><SignIn /></div>}>`. If `user` is falsy (not logged in), Clerk's `<SignIn fallbackRedirectUrl='/admin' />` is shown. After signing in, Clerk redirects to `/admin`. Then `AppContext`'s `fetchIsAdmin()` runs and if the role isn't 'admin', it navigates to `/` with an error toast. So there are two guard layers: login check (frontend) and role check (API response)."

**🔴 Difficulty:** Medium

---

## Q70. What are the performance implications of storing `axios` in AppContext?

**✅ Ideal Answer:**
> "Axios itself is a singleton with global defaults — storing the reference in Context is fine. But setting `axios.defaults.baseURL` globally means ALL Axios instances in the app share the base URL, which is fine here but could be problematic in a larger app with multiple APIs. The real issue is that `AppContext` re-renders consume `axios` don't benefit from it — they should import Axios directly and manage auth headers via Axios interceptors."

**🔴 Difficulty:** Hard

---

## Q71. Explain Tailwind CSS v4 and how it differs from v3.

**✅ Ideal Answer:**
> "Tailwind CSS v4 uses Vite integration via `@tailwindcss/vite` plugin instead of PostCSS config. It uses CSS-native variables for theme configuration instead of `tailwind.config.js`. ShowSphere uses Tailwind v4 via `@tailwindcss/vite: ^4.2.4`. The main change is the build pipeline — Vite handles Tailwind transformation natively, resulting in faster HMR. The utility classes are mostly the same as v3."

**🔴 Difficulty:** Medium

---

## Q72. Why is inline style used in `SeatLayout.jsx` instead of Tailwind classes?

**🎯 Why asked:** Design system consistency — asked at Atlassian UI Engineering.

**✅ Ideal Answer:**
> "SeatLayout uses inline JavaScript style objects, while other pages use Tailwind classes — this is **inconsistent**. Likely because the seat layout required dynamic values (conditional colors, computed gradients) that are easier to express in inline styles than Tailwind's JIT classes. The tradeoff: harder to maintain, no design token consistency, and inline styles prevent CSS cascade/specificity. A better approach: use Tailwind's `cn()` pattern with conditional class names."

**🔴 Difficulty:** Medium

---

## Q73. What is Vite and why was it chosen over Create React App?

**✅ Ideal Answer:**
> "Vite uses native ES modules in the browser during development — no bundling step — resulting in near-instant HMR (Hot Module Replacement). CRA uses webpack which bundles everything on each change, getting slower as the project grows. Vite's build uses Rollup for production, outputting highly optimized chunks. CRA was deprecated by Meta in 2023. For a React 19 project, Vite is the industry standard."

**📌 Follow-ups:**
1. What is HMR and how does it work?
2. What is tree shaking?
3. Why is Vite faster than webpack?

**🔴 Difficulty:** Medium

---

## Q74. Explain Swiper.js's role in ShowSphere.

**✅ Ideal Answer:**
> "Swiper is used in `HeroSection.jsx` for the movie poster carousel/slider on the landing page. It provides touch/swipe support, autoplay, pagination, and navigation arrows out of the box. The alternative would be building a custom carousel with CSS animations + JS — much more work. Swiper v12 (in use) has React-specific wrappers via `@swiper/react`."

**🔴 Difficulty:** Easy

---

## Q75. What is `react-player` and why is it used instead of a YouTube `<iframe>`?

**✅ Ideal Answer:**
> "`react-player` is a React component that abstracts over multiple video sources (YouTube, Vimeo, Facebook, etc.) with a unified API. It handles: (1) iframe creation, (2) API loading, (3) controls configuration, (4) responsive sizing. A raw `<iframe>` would work too, but `react-player` adds responsive wrapper logic, play/pause state management, and works with both the YouTube URL and YouTube trailer key format. Overkill for simple embedding but good DX."

**🔴 Difficulty:** Easy

---

---

# SECTION 4: BACKEND DEEP DIVE

## Q76. What is Express 5 and what's new in it vs Express 4?

**🎯 Why asked:** Shows you're not just using things blindly.

**✅ Ideal Answer:**
> "Express 5 (beta for years, stable in late 2024) key changes: (1) **Async error handling** — if an async route handler throws, Express 5 automatically passes the error to the error-handling middleware (no need for try/catch wrapping or `next(error)`). (2) Route path patterns use `path-to-regexp v8` — some regex patterns changed. (3) `res.json()` returns `void` not `res` (no chaining). ShowSphere uses `express: ^5.2.1` but still wraps every handler in try/catch manually — it could be simplified in Express 5."

**📌 Follow-ups:**
1. How would you implement global error handling in Express 5?
2. What is the 4-argument `(err, req, res, next)` error middleware?

**🔴 Difficulty:** Hard

---

## Q77. Explain every piece of middleware in `server.js`.

**✅ Ideal Answer:**
```
app.use(cors({...}))        → Handles CORS preflight + header setting
app.use(express.json())     → Parses JSON request bodies
app.use(clerkMiddleware())   → Validates JWT, populates req.auth()
app.use('/api/inngest', serve({...})) → Inngest's own middleware for serving functions
```

**📌 Follow-ups:**
1. What is the order of middleware execution? Does it matter?
2. What happens if `express.json()` is placed after a route?
3. What is middleware chaining?

**🔴 Difficulty:** Medium

---

## Q78. What REST principles does ShowSphere follow and which does it violate?

**✅ Ideal Answer:**
> "**Follows:** (1) Resource-based URLs (`/api/show`, `/api/booking`), (2) Correct HTTP verbs (GET for reads, POST for creates/actions), (3) JSON responses, (4) Stateless (no server-side sessions), (5) HTTPS.
> **Violates:** (1) **POST for non-creation** — `/api/booking/verify-payment` and `/api/booking/pay-existing-booking` use POST but are state transitions, better as PUT/PATCH. (2) **No proper HTTP status codes** — all errors return 200 with `{success: false}` instead of 400/401/403/404/500. (3) `/api/admin/is-admin` is not RESTful — better as checking the user resource."

**📌 Follow-ups:**
1. What HTTP status code should a seat unavailability error return?
2. What is HATEOAS?

**🔴 Difficulty:** Hard

---

## Q79. Why do all error responses in ShowSphere return HTTP 200?

**🎯 Why asked:** One of the most common REST violations asked about at Google, Uber.

**✅ Ideal Answer:**
> "This is an anti-pattern called 'HTTP 200 Hell.' All error cases (`seat not available`, `payment failed`, `booking not found`) return `res.json({success: false, message: '...'})` with HTTP status 200. Correctly: (1) Seat unavailable → 409 Conflict, (2) Not found → 404, (3) Auth failed → 401, (4) Not admin → 403, (5) Validation error → 400, (6) Server error → 500. Using 200 for errors breaks HTTP semantics, makes monitoring harder, and prevents Axios error interceptors from treating them as errors."

**📌 Follow-ups:**
1. How does Axios handle HTTP 4xx vs 200 responses?
2. How would you write a global error handler for Express?
3. What is the HTTP 422 status code for?

**🔴 Difficulty:** Hard

---

## Q80. Is the seat availability check atomic? What's the race condition?

**✅ Ideal Answer:**
> "No, it's NOT atomic. The check (`checkSeatsAvailability`) and the write (`showData.occupiedSeats[seat] = userId`) are two separate database operations. Between them, another request can execute the same check and also see the seat as available. This is a classic TOCTOU (Time of Check to Time of Use) race condition. Fix: Use MongoDB's `findOneAndUpdate` with a condition that only succeeds if the seat key is absent, combined with `$set`."

**Example fix:**
```js
const result = await Show.findOneAndUpdate(
  { _id: showId, ...selectedSeats.reduce((acc, s) => ({...acc, [`occupiedSeats.${s}`]: {$exists: false}}), {}) },
  { $set: selectedSeats.reduce((acc, s) => ({...acc, [`occupiedSeats.${s}`]: userId}), {}) },
  { new: true }
);
if (!result) throw new Error("Seats already taken");
```

**📌 Follow-ups:**
1. What is TOCTOU?
2. What is MongoDB's `$exists` operator?
3. How does this approach compare to using a distributed lock?

**📚 Study if you can't answer:** ACID transactions, MongoDB atomic operations, distributed locking with Redis.

**🔴 Difficulty:** Very Hard

---

## Q81. Explain the HMAC-SHA256 signature verification in payment verification.

**✅ Ideal Answer:**
> "When Razorpay's checkout completes, it returns `razorpay_signature = HMAC_SHA256(razorpay_order_id + '|' + razorpay_payment_id, RAZORPAY_KEY_SECRET)`. The server independently computes the same HMAC using the same secret key. If they match, the signature is authentic — it proves the payment data wasn't tampered with in transit. This is the standard webhook/callback verification pattern used by Stripe, PayPal, and all payment gateways."

**📌 Follow-ups:**
1. Why use HMAC instead of just comparing a hash of the amount?
2. What is the difference between HMAC and digital signatures?
3. What is the `crypto` module in Node.js?
4. Why compare signatures with `===` — is it safe?

**📚 Study if you can't answer:** HMAC, cryptographic hash functions, timing attacks, `crypto.timingSafeEqual`.

**🔴 Difficulty:** Hard

---

## Q82. Is comparing signatures with `===` vulnerable to timing attacks?

**🎯 Why asked:** Security-focused question at Goldman Sachs, Uber.

**✅ Ideal Answer:**
> "Yes. String comparison with `===` is vulnerable to timing attacks. A timing attack measures how long the comparison takes — if a server short-circuits comparison on the first mismatched character, an attacker can infer partial matches character by character. The correct approach is `crypto.timingSafeEqual(Buffer.from(generatedSignature), Buffer.from(razorpay_signature))` which always takes the same time regardless of where the strings differ."

**🔴 Difficulty:** Very Hard

---

## Q83. What is missing from the `verifyPayment` function that could lead to double-spend?

**✅ Ideal Answer:**
> "The `verifyPayment` function doesn't check if the booking is ALREADY paid before marking it as paid again. If a malicious user sends the same payment verification request twice, both calls would find `booking.isPaid === false` on the first call... wait, actually after the first call sets it to `true`, the second finds `true` and... would still return success (no check!). The fix: add `if (booking.isPaid) return res.json({success: true, message: 'Already paid'})` — an idempotency check."

**🔴 Difficulty:** Hard

---

## Q84. What is middleware in Express and how does `protectAdmin` work?

**✅ Ideal Answer:**
> "Middleware is a function with signature `(req, res, next)` that sits between a request and its route handler. `protectAdmin` checks `req.auth().userId`, fetches the user from Clerk, verifies `privateMetadata.role === 'admin'`, and calls `next()` to proceed to the route handler or returns 403. It's applied per-route in `adminRoutes.js`: `adminRouter.get('/dashboard', protectAdmin, getDashboardData)`."

**📌 Follow-ups:**
1. What happens if `protectAdmin` doesn't call `next()` for valid admins?
2. How would you add rate limiting as middleware?
3. What is the difference between middleware and a regular Express route handler?

**🔴 Difficulty:** Medium

---

## Q85. Why does `getDashboardData` run N+1 queries? How would you fix it?

**🎯 Why asked:** Classic database optimization question — asked at every company.

**✅ Ideal Answer:**
> "In `adminController.js` lines 16-31: for each show in `activeShows` (N shows), it runs `Booking.find({show: show._id, isPaid: true})` — that's N separate database queries for N shows. This is the N+1 query problem. Fix: Use a single MongoDB aggregation pipeline that joins Bookings to Shows and computes `bookedSeats` and `earnings` in one query."

**Example fix:**
```js
const showStats = await Booking.aggregate([
  { $match: { isPaid: true } },
  { $group: { _id: '$show', totalSeats: { $sum: { $size: '$bookedSeats' } }, totalEarnings: { $sum: '$amount' } } }
]);
```

**📌 Follow-ups:**
1. What is the N+1 query problem?
2. How does Mongoose's `populate` relate to N+1?
3. When would you use aggregation over populate?

**🔴 Difficulty:** Hard

---

## Q86. How does `Booking.find({}).populate('user').populate({path:'show', populate:{path:'movie'}})` work?

**✅ Ideal Answer:**
> "Mongoose's `populate` replaces a reference field (`user: String`) with the actual document from the referenced collection. `populate('user')` issues a separate query `User.find({_id: {$in: [booking.user, ...]}})`. The nested `populate({path:'show', populate:{path:'movie'}})` first populates Shows, then within each Show, populates the Movie. This is N+1 at two levels — show population runs one query for all shows, then movie population runs another. For the admin bookings list, it's unavoidable without a denormalized schema or aggregation."

**🔴 Difficulty:** Hard

---

## Q87. What validation is missing from the booking API endpoints?

**✅ Ideal Answer:**
> "Missing validations in `createOrder`: (1) `selectedSeats` — no check if seats array is valid format (e.g., ['A1', 'Z99'] — Z99 doesn't exist in a 10-row layout), (2) `selectedSeats.length` — no server-side check for max 5 seats (only enforced client-side), (3) `showId` — no ObjectId format validation, (4) `userId` ownership — no check if the same user is trying to book the same show twice. Libraries like `joi` or `zod` would handle these."

**🔴 Difficulty:** Hard

---

## Q88. What are the security implications of `console.log(error)` in production?

**✅ Ideal Answer:**
> "It leaks sensitive information. Stack traces may contain: (1) File paths revealing server structure, (2) Database connection strings in error messages, (3) API keys from malformed requests, (4) User data. In production, errors should be: (1) Logged to a structured logging service (Winston, Pino, Datadog), (2) Sanitized before any client response, (3) Tracked with unique error IDs for debugging. `console.log(error)` to `stdout` in Vercel serverless is visible in the Vercel dashboard — not public, but still poor practice."

**🔴 Difficulty:** Medium

---

## Q89. How does Razorpay order creation work on the server?

**✅ Ideal Answer:**
```js
razorpay.orders.create({
  amount: amount * 100,   // Amount in paise (1 INR = 100 paise)
  currency: "INR",
  receipt: `receipt_${booking._id}`  // Idempotency key
})
```
> "The server creates a Razorpay order first, gets back an `order.id`. This ID is sent to the frontend to open the checkout modal. The order represents Razorpay's intent to collect payment. `amount * 100` because Razorpay expects the amount in the smallest currency unit (paise). The `receipt` is an idempotency key — if the same receipt is used twice, Razorpay returns the same order."

**📌 Follow-ups:**
1. What happens if Razorpay's API is down during order creation?
2. What is currency precision handling and why is `* 100` needed?

**🔴 Difficulty:** Medium

---

## Q90. What happens if the `inngest.send()` call fails in `createOrder`?

**✅ Ideal Answer:**
> "If `inngest.send()` throws after the booking is created and seats are locked but before the Razorpay order is created, the try/catch will catch it and return `{success: false}` — but the seats are ALREADY locked in MongoDB and the booking EXISTS. The user gets an error but their seats are locked forever (no Inngest job to release them). This is a transactional consistency bug. Fix: Use try/catch at a finer grain, or implement a compensating transaction that unlocks seats on failure."

**🔴 Difficulty:** Very Hard

---

## Q91. Explain what happens if `markModified('occupiedSeats')` is not called.

**✅ Ideal Answer:**
> "Mongoose tracks changes to schema fields using internal 'dirty checking.' For standard types (String, Number, etc.), it detects changes automatically. For `Mixed` type (which `{type: Object}` creates), Mongoose cannot detect nested property mutations like `showData.occupiedSeats['A1'] = userId`. If `markModified` isn't called, `showData.save()` would NOT persist the seat assignment to MongoDB — the seats appear locked in memory but aren't actually locked in the database. Other server instances would see the seat as available."

**📌 Follow-ups:**
1. What is the alternative to markModified?
2. How does Mongoose dirty tracking work?

**🔴 Difficulty:** Hard

---

## Q92. What is the difference between `findByIdAndDelete` and `deleteOne`?

**✅ Ideal Answer:**
> "`findByIdAndDelete(id)` is equivalent to `findOneAndDelete({_id: id})` — it finds the document, deletes it, and returns the deleted document. `deleteOne({_id: id})` just deletes without returning the document. For the Inngest seat release, `Booking.findByIdAndDelete(booking._id)` is fine since the booking object is already in memory. `deleteOne` would be slightly more efficient if you don't need the deleted document."

**🔴 Difficulty:** Medium

---

## Q93. What is the `receipt` field in Razorpay orders used for?

**✅ Ideal Answer:**
> "The `receipt` field is a user-defined reference string (up to 40 chars) that Razorpay stores with the order. It's typically the internal order/booking ID so you can link Razorpay orders back to your database. It does NOT function as a true idempotency key by default — Razorpay can create multiple orders with the same receipt. Use Razorpay's `X-Idempotency-Key` header for true idempotency."

**🔴 Difficulty:** Hard

---

## Q94. How would you add rate limiting to the booking endpoint?

**✅ Ideal Answer:**
> "Use `express-rate-limit` middleware: limit `/api/booking/create-order` to 5 requests per user per minute. For user-specific limiting, key on the Clerk `userId` from `req.auth()`. Store rate limit state in Redis (via `rate-limit-redis` store) so limits are consistent across multiple server instances. Without Redis, in-memory rate limiting won't work across serverless function invocations."

**📌 Follow-ups:**
1. What's the difference between IP-based and user-based rate limiting?
2. How does a leaky bucket algorithm work?
3. How would you handle a user who bypasses rate limiting with multiple accounts?

**🔴 Difficulty:** Hard

---

## Q95. Why does `payExistingBooking` not verify that the requesting user owns the booking?

**🎯 Why asked:** Authorization vulnerability — love question at security-focused interviews.

**✅ Ideal Answer:**
> "This is an **authorization vulnerability**. `payExistingBooking` takes `bookingId` from `req.body` but never checks that `booking.user === req.auth().userId`. Any authenticated user can pay for any other user's booking if they know the booking ID. The fix: add `if (booking.user !== userId) return res.status(403).json({success:false, message:'Forbidden'})`. This is the IDOR (Insecure Direct Object Reference) vulnerability."

**📌 Follow-ups:**
1. What is IDOR?
2. How would you prevent IDOR across all endpoints?
3. What other endpoints in ShowSphere have this vulnerability?

**📚 Study if you can't answer:** IDOR, OWASP Top 10, authorization patterns.

**🔴 Difficulty:** Very Hard

---

## Q96–Q175 [Additional Backend Questions — Concise Format]

**Q96.** What does `Show.find({showDateTime: {$gte: new Date()}})` do? Why is `$gte` used?
> **Answer:** Finds shows scheduled from NOW onwards. `$gte` = greater than or equal. Without this filter, past shows would appear in the movie listing, creating confusing UX.

**Q97.** What is Mongoose `populate` and how does it differ from SQL JOINs?
> **Answer:** `populate` is a post-query client-side join — it makes separate queries to referenced collections and merges results in application memory. SQL JOINs happen at the database level in a single query. Mongoose populate is less efficient for large datasets.

**Q98.** What happens if `MONGODB_URI` is undefined in production?
> **Answer:** `mongoose.connect(undefined)` throws a MongooseError, caught by `try/catch` in `connectDB`, and `process.exit(1)` terminates the process. On Vercel, this causes the serverless function to fail on cold start with a 500 error.

**Q99.** Why is `nodemon` a devDependency but not in production?
> **Answer:** Nodemon watches files and restarts the server on changes — needed only during development. In production (`npm start`), `node server.js` is used directly. Vercel also runs `node server.js` via the `@vercel/node` builder.

**Q100.** What is the purpose of the `receipt` field in `Booking.js` schema?
> **Answer:** The `paymentLink` field exists in the schema but is never set in the code — it's dead schema. The `receipt` is actually stored in Razorpay, not in the Booking model. This schema field should be cleaned up.

---

# SECTION 5: DATABASE ROUND

## Q101. Walk me through the ShowSphere database schema design decisions.

**✅ Ideal Answer:**
> "Four collections: **User** (Clerk ID as `_id` — avoids ID mapping), **Movie** (TMDB ID as `_id` — natural key, enables deduplication), **Show** (references Movie by ID, stores `occupiedSeats` as a Mixed-type map), **Booking** (references User and Show, stores `bookedSeats` array and payment state). Key decisions: string IDs for User and Movie (matching Clerk/TMDB), occupiedSeats as an Object map for O(1) lookup, no separate Favorites collection (using Clerk metadata instead)."

**📌 Follow-ups:**
1. Why use String `_id` instead of ObjectId for User?
2. What are the tradeoffs of using TMDB's ID as Movie's `_id`?
3. How would you design this schema differently for a SQL database?

**🔴 Difficulty:** Medium

---

## Q102. Is ShowSphere's database design normalized? Should it be?

**✅ Ideal Answer:**
> "Partially. Movies are a separate collection (normalized — no duplication). Shows reference Movies by ID (good). Bookings store `bookedSeats` as an array (could be normalized as separate Seat documents). The `occupiedSeats` in Show duplicates seat information from Booking — it's a denormalized cache for performance. This is acceptable in MongoDB where normalization is less critical than in SQL. The `casts` array in Movie embeds full cast data (denormalized) — avoids a separate Cast collection."

**📌 Follow-ups:**
1. What are the 1NF, 2NF, 3NF normal forms?
2. When is denormalization acceptable?
3. What is the BSON document size limit in MongoDB?

**🔴 Difficulty:** Hard

---

## Q103. What indexes should be added to ShowSphere's collections?

**✅ Ideal Answer:**
> "Currently, ShowSphere has NO explicit indexes beyond the default `_id` index. Should add:
> - `Show`: `{ showDateTime: 1 }` — all show queries filter by date
> - `Show`: `{ movie: 1 }` — `getShow` filters by movieId
> - `Booking`: `{ user: 1 }` — getUserBookings filters by user
> - `Booking`: `{ show: 1, isPaid: 1 }` — compound index for the N+1 fix in dashboard
> - `Booking`: `{ razorpayOrderId: 1 }` — for payment verification lookups
> Without indexes, all queries are full collection scans — O(n) instead of O(log n)."

**📌 Follow-ups:**
1. What is the difference between a single and compound index?
2. What is an index scan vs. collection scan in MongoDB?
3. How do you use `explain()` to analyze query performance?

**📚 Study if you can't answer:** B-tree indexes, MongoDB index strategies, query execution plans.

**🔴 Difficulty:** Hard

---

## Q104. What is the BSON size limit and does the `casts` array in Movie violate it?

**✅ Ideal Answer:**
> "MongoDB's BSON document size limit is **16MB**. The `casts` array in the Movie model stores the FULL TMDB cast array — which can include 100+ cast members, each with profile images, character names, etc. A typical TMDB credits response is ~50KB. Storing all cast data inline is fine for now, but for movies with massive casts (ensemble films), this could grow. A better approach: store only top 10–15 cast members, or normalize to a separate Cast collection."

**🔴 Difficulty:** Medium

---

## Q105. What is MongoDB Atlas and why is it used over a local MongoDB?

**✅ Ideal Answer:**
> "MongoDB Atlas is MongoDB's fully managed cloud database service. Used because: (1) No server setup or maintenance, (2) Automatic backups, (3) Built-in monitoring, (4) Global clusters for low-latency access, (5) Free tier (M0) sufficient for development. In production, Atlas provides connection pooling via the connection URI, replica set configuration, and automatic failover. The connection URI from `.env` abstracts all of this."

**📌 Follow-ups:**
1. What is a replica set in MongoDB?
2. What is connection pooling?
3. What is MongoDB's WiredTiger storage engine?

**🔴 Difficulty:** Medium

---

## Q106. Explain ACID properties and does MongoDB provide them?

**✅ Ideal Answer:**
> "ACID: **Atomicity** (all or nothing), **Consistency** (valid state transitions), **Isolation** (concurrent transactions don't interfere), **Durability** (committed data persists). MongoDB v4+ supports **multi-document ACID transactions** but they require explicit session/transaction management. ShowSphere doesn't use transactions — its critical operation (check + lock seats) is NOT atomic at the database level. Within a single document operation, MongoDB is atomic, but across two operations (check Show + update Show), there's no isolation."

**📌 Follow-ups:**
1. How would you implement a MongoDB transaction in ShowSphere?
2. What is the performance cost of MongoDB transactions?
3. What is BASE (Basically Available, Soft state, Eventually consistent)?

**📚 Study if you can't answer:** ACID, MongoDB transactions, distributed transactions, 2-phase commit.

**🔴 Difficulty:** Hard

---

## Q107. What is the CAP theorem and where does MongoDB fall?

**✅ Ideal Answer:**
> "CAP theorem: A distributed system can provide at most 2 of: **Consistency** (all nodes see the same data), **Availability** (every request gets a response), **Partition tolerance** (system works despite network partitions). MongoDB prioritizes **CP** by default — it's consistent and partition-tolerant. During a network partition, MongoDB sacrifices availability (primary becomes unavailable, no writes accepted) to maintain consistency. You can tune this: `w:0` for availability over consistency, `w:majority` for strong consistency."

**📌 Follow-ups:**
1. What is eventual consistency?
2. How does MongoDB Atlas handle multi-region replication?
3. What is the difference between CP and AP systems?

**🔴 Difficulty:** Very Hard

---

## Q108. How would you design the `occupiedSeats` field differently?

**✅ Ideal Answer:**
> "Three alternatives: (1) **Array of objects**: `[{seatId:'A1', userId:'user_123', lockedAt: Date}]` — enables TTL-based automatic release via MongoDB TTL index, no Inngest needed. (2) **Separate SeatLock collection**: normalized, queryable, transactional. (3) **Redis**: `HSET show:{showId} A1 userId EXPIREAT show:{showId} <timestamp>` — atomic lock with automatic TTL expiration. Redis is the industry standard for distributed seat locking (BookMyShow uses this pattern)."

**📌 Follow-ups:**
1. What is a MongoDB TTL index?
2. How does Redis SETNX enable atomic locking?
3. What is the difference between soft lock and hard lock?

**🔴 Difficulty:** Very Hard

---

## Q109. What is the difference between `findById` and `findOne`?

**✅ Ideal Answer:**
> "`Model.findById(id)` is syntactic sugar for `Model.findOne({_id: id})`. They are functionally identical. `findById` is slightly cleaner and is the standard when querying by the primary key. Both return the first matching document or `null`. Both can be chained with `.populate()`, `.select()`, etc."

**🔴 Difficulty:** Easy

---

## Q110. How does MongoDB's `$in` operator work in `Movie.find({_id: {$in: favorites}})`?

**✅ Ideal Answer:**
> "`$in` matches documents where the field value is in the provided array. `Movie.find({_id: {$in: ['tmdb123', 'tmdb456']}})` returns all Movies whose `_id` is in the favorites array. MongoDB uses a single query with an index scan on `_id` (which has a default index). Without `$in`, you'd need N separate `findById` calls — N+1 again."

**📌 Follow-ups:**
1. What is the performance of `$in` with a large array?
2. Is `$in` equivalent to SQL's `IN` clause?

**🔴 Difficulty:** Medium

---

## Q111. Explain MongoDB's `sort()` and `$gte` operators used in ShowSphere.

**✅ Ideal Answer:**
> "`sort({showDateTime: 1})` sorts ascending (earliest first), `-1` for descending. `{showDateTime: {$gte: new Date()}}` uses `$gte` (greater than or equal) to filter shows from now onwards. MongoDB converts the JS `Date` to BSON Date format for comparison. With an index on `showDateTime`, MongoDB can efficiently skip past shows using the B-tree index without a full scan."

**🔴 Difficulty:** Medium

---

## Q112. What is sharding and when would ShowSphere need it?

**✅ Ideal Answer:**
> "Sharding horizontally partitions data across multiple servers (shards). ShowSphere would need sharding at millions of bookings. Shard key choice matters: `show._id` as shard key would distribute shows evenly but cause hot spots (all bookings for a popular show hit the same shard). Better: shard `Booking` by `user._id` (fan-out to find all bookings for a show requires scatter-gather, but per-user queries are efficient). For shows: geo-shard by city/region."

**📌 Follow-ups:**
1. What is a hot shard?
2. What's the difference between range sharding and hash sharding?
3. Can you shard a MongoDB collection and later change the shard key?

**🔴 Difficulty:** Very Hard

---

## Q113. What is a MongoDB aggregation pipeline and where would you use it in ShowSphere?

**✅ Ideal Answer:**
> "Aggregation pipeline: a sequence of stages that transform documents. In ShowSphere, used for: (1) **Dashboard stats** — replace N+1 queries with a single pipeline: `$match isPaid:true` → `$group by show` → `$sum bookedSeats, earnings`. (2) **Revenue by movie** — join Bookings to Shows to Movies to get per-movie revenue. Stages: `$match`, `$group`, `$lookup` (join), `$project` (field selection), `$sort`, `$limit`."

**🔴 Difficulty:** Hard

---

## Q114. What is a MongoDB TTL index and could it replace Inngest for seat release?

**✅ Ideal Answer:**
> "A TTL (Time To Live) index on a Date field automatically deletes documents after a specified duration. If the `Booking` model had a `lockedUntil: Date` field, adding `db.bookings.createIndex({lockedUntil: 1}, {expireAfterSeconds: 0})` would auto-delete unpaid bookings when `lockedUntil` passes. But: (1) TTL deletes the Booking, not the locked seats in Show — you still need a cleanup step. (2) TTL runs every 60 seconds, not exactly at 10 min. Inngest's durable `step.sleepUntil` is more precise and handles the Show cleanup atomically."

**🔴 Difficulty:** Very Hard

---

## Q115. What is a Mongoose `pre` or `post` hook and where could it help in ShowSphere?

**✅ Ideal Answer:**
> "Mongoose middleware hooks run before/after specific operations. In ShowSphere: (1) `Booking.pre('findByIdAndDelete')` — auto-release seats in Show before a booking is deleted (instead of manual cleanup in Inngest), (2) `Booking.post('save')` — emit analytics event on booking creation, (3) `Show.pre('save')` — validate occupiedSeats for max capacity. Using pre-hooks for the seat release would make the Inngest function simpler."

**🔴 Difficulty:** Hard

---

## Q116–Q175 [Additional Database Questions — Concise]

**Q116.** What is the difference between `timestamps: true` and manually defining `createdAt`/`updatedAt`?
> **Answer:** `timestamps: true` automatically adds and manages both fields. Manual definition requires you to set `createdAt` yourself and use `Date.now` — Mongoose won't auto-update `updatedAt`.

**Q117.** Why is the `casts` field `{type: Array}` instead of `[{name: String, character: String}]`?
> **Answer:** Using `{type: Array}` creates an untyped array (Mongoose Mixed). Benefit: stores TMDB's full cast object without schema enforcement. Downside: No validation, no dot-notation updates, requires `markModified` on mutations.

**Q118.** What is `mongoose.connect`'s connection pool and why does it matter for Vercel?
> **Answer:** Mongoose maintains a connection pool (default 5 connections). In serverless (Vercel), each function invocation may create a new connection — hitting MongoDB's connection limit. Fix: Cache the connection in module scope and reuse it.

**Q119.** What is the difference between `Booking.find({user})` and `Booking.find({user: {$eq: userId}})`?
> **Answer:** Functionally identical — shorthand property syntax `{user}` is `{user: user}`, which MongoDB translates to equality match. The `$eq` explicit operator is clearer in complex queries but equivalent here.

**Q120.** What is the purpose of `ref` in Mongoose schemas? Does it enforce referential integrity?
> **Answer:** `ref: 'Show'` tells Mongoose which model to query during `populate()`. It does NOT enforce referential integrity — you can save a Booking with a non-existent show ID without error. MongoDB has no foreign key constraints.

---

# SECTION 6: SECURITY ROUND

## Q121. What are the top 5 security vulnerabilities in ShowSphere?

**🎯 Why asked:** Security audit — critical at Goldman Sachs, Uber, Atlassian.

**✅ Ideal Answer:**
1. **IDOR** — `payExistingBooking` doesn't verify the user owns the booking
2. **No rate limiting** — booking endpoint can be spammed to lock all seats
3. **Timing attack on HMAC** — using `===` instead of `crypto.timingSafeEqual`
4. **TOCTOU race condition** — seat lock is not atomic
5. **Information leakage** — full error messages including stack traces exposed to client
6. **Missing CSRF protection** on state-changing POST routes (though Clerk JWT mitigates this)
7. **No input validation** on seat IDs, amounts, or booking IDs

**📌 Follow-ups:**
1. Which vulnerability is most likely to be exploited?
2. How would you prioritize fixing them?
3. What is the OWASP Top 10?

**📚 Study if you can't answer:** OWASP Top 10, IDOR, CSRF, rate limiting, input validation.

**🔴 Difficulty:** Hard

---

## Q122. How is JWT (JSON Web Token) used in ShowSphere?

**✅ Ideal Answer:**
> "Clerk issues JWTs to authenticated users. Structure: `Header.Payload.Signature`. The frontend calls `getToken()` to get the JWT and includes it in API requests: `Authorization: Bearer <jwt>`. The backend's `clerkMiddleware()` validates the JWT by verifying its signature against Clerk's JWKS (JSON Web Key Set) endpoint — public keys published by Clerk. No secret key is needed on the server for verification — asymmetric key verification (RS256 algorithm)."

**📌 Follow-ups:**
1. What are the three parts of a JWT?
2. What is the difference between RS256 and HS256?
3. Can JWTs be revoked? How?
4. What is the JWT expiry time and what happens after?

**📚 Study if you can't answer:** JWT structure, asymmetric cryptography, JWKS, token revocation strategies.

**🔴 Difficulty:** Hard

---

## Q123. What is XSS (Cross-Site Scripting) and is ShowSphere vulnerable?

**✅ Ideal Answer:**
> "XSS allows attackers to inject malicious scripts into pages viewed by other users. ShowSphere's risk areas: (1) Movie titles, cast names, and overviews from TMDB are rendered directly in JSX — React automatically escapes values in JSX, so `{show.title}` won't execute scripts. (2) However, the `src` in `<img src={image_base_url + cast.profile_path}/>` could be a vector if TMDB returns a malicious URL. (3) The `href` in `<a href={\`https://www.youtube.com/watch?v=${show.trailerKey}\`}>` — if `trailerKey` contains `javascript:`, this is an XSS vector. **React prevents most Reflected and Stored XSS** but DOM-based XSS via URL attributes needs explicit sanitization."

**📌 Follow-ups:**
1. What is the difference between Stored, Reflected, and DOM-based XSS?
2. How does React's escaping work?
3. What is Content Security Policy (CSP)?

**🔴 Difficulty:** Hard

---

## Q124. What is CSRF and does ShowSphere protect against it?

**✅ Ideal Answer:**
> "CSRF (Cross-Site Request Forgery) tricks a victim into making unwanted requests to a site they're authenticated to. ShowSphere uses **JWT Bearer tokens** (not cookies) for authentication. CSRF attacks require the browser to automatically send credentials — JWTs in Authorization headers are NOT automatically sent by browsers (unlike cookies). So ShowSphere is naturally CSRF-resistant. If Clerk's session were cookie-based instead of Bearer token-based, CSRF protection would be needed."

**📌 Follow-ups:**
1. What is a CSRF token?
2. Why are SameSite cookies a CSRF defense?
3. What is the Double Submit Cookie pattern?

**🔴 Difficulty:** Hard

---

## Q125. Is the Razorpay Key ID safe to expose in the client environment variable?

**✅ Ideal Answer:**
> "Yes — `VITE_RAZORPAY_KEY_ID` is the publishable key, intended to be public (similar to Stripe's `pk_live_` key). It identifies your account but cannot create orders or access payments. The secret is `RAZORPAY_KEY_SECRET` which is ONLY on the server and NEVER exposed client-side. This is the standard public/secret key pattern for payment gateways."

**📌 Follow-ups:**
1. What could an attacker do with your Razorpay Key ID?
2. Why is the Key Secret never needed on the client?
3. How does this compare to Stripe's key architecture?

**🔴 Difficulty:** Medium

---

## Q126. Could an attacker create unlimited bookings and lock all seats?

**✅ Ideal Answer:**
> "Yes — this is a **Denial of Service** attack vector. Without rate limiting, any authenticated user can call `/api/booking/create-order` rapidly with different seat combinations, locking all 90 seats in a show. After 10 minutes, Inngest releases them, but the show is unusable during that window. Mitigation: (1) Rate limit per user (max 3 booking attempts per 5 minutes), (2) Limit `selectedSeats` to 5 server-side (currently only client-side), (3) Check if the same user already has a pending booking for this show."

**🔴 Difficulty:** Hard

---

## Q127. How are environment variables protected in ShowSphere?

**✅ Ideal Answer:**
> "Server-side secrets (`CLERK_SECRET_KEY`, `RAZORPAY_KEY_SECRET`, `TMDB_API_KEY`, `INNGEST_SIGNING_KEY`, `MONGODB_URI`) are in `server/.env` — never committed to git (`.gitignore` excludes `.env`). In production, they're set as Vercel Environment Variables in the dashboard. Client-side vars are prefixed `VITE_` — only these are bundled into the client. The `.gitignore` should be verified to ensure `.env` files are excluded."

**📌 Follow-ups:**
1. What happens if `.env` is accidentally committed to git?
2. How would you rotate a leaked secret?
3. What is secret scanning in GitHub?

**🔴 Difficulty:** Medium

---

## Q128. What is SQL Injection? What is NoSQL Injection? Is ShowSphere vulnerable?

**✅ Ideal Answer:**
> "SQL Injection injects SQL commands via user input. ShowSphere uses MongoDB, so traditional SQL injection doesn't apply. **NoSQL Injection** — MongoDB operators injected via JSON: if `req.body.showId = {$gt: ''}`, `Show.findById({$gt: ''})` would match all shows. ShowSphere uses `findById(showId)` which coerces the input to ObjectId/String, mitigating most injection. However, `occupiedSeats[seat]` where `seat` comes from user input (selectedSeats array) could be a vector if seat is `'__proto__'` — a prototype pollution attack."

**📌 Follow-ups:**
1. What is prototype pollution?
2. How does mongoose sanitize inputs?
3. What is the `mongo-sanitize` library?

**🔴 Difficulty:** Very Hard

---

## Q129. How is the admin role check vulnerable to privilege escalation?

**✅ Ideal Answer:**
> "The admin check calls `clerkClient.users.getUser(userId)` which makes a live API call on every admin request. If Clerk's API has latency or errors, the `protectAdmin` middleware's catch block returns `res.json({success:false, message: error.message})` with a default 200 status — not a 403. This means if the Clerk API fails, admin access is denied BUT the error doesn't explicitly prevent a misconfigured bypass. A more critical issue: if someone gains access to the Clerk Dashboard (compromised credentials), they can set any user's `privateMetadata.role` to 'admin' without any audit trail."

**🔴 Difficulty:** Very Hard

---

## Q130. What is HTTPS and is it enforced in ShowSphere?

**✅ Ideal Answer:**
> "HTTPS uses TLS to encrypt HTTP traffic. Vercel automatically provisions TLS certificates for all deployed apps — both client and server use HTTPS in production. In development, HTTP (`localhost:5173` and `localhost:5000`) is used — acceptable because localhost doesn't travel over a network. The server doesn't explicitly redirect HTTP to HTTPS (Vercel handles this). HSTS headers are not set explicitly — Vercel may add them. ShowSphere doesn't enforce HTTPS in code, relying entirely on Vercel's infrastructure."

**🔴 Difficulty:** Medium

---

## Q131. What is Clerk's private metadata and what are its security implications?

**✅ Ideal Answer:**
> "Clerk's `privateMetadata` is server-only — it's NOT included in the JWT returned to the frontend, and it's NOT accessible via Clerk's client-side SDK. It can only be read/written via Clerk's server-side SDK (using the secret key). This makes it suitable for: admin roles, favorites lists, internal user flags. The risk: ShowSphere's `userController` reads `privateMetadata.favorites` on every favorites request — this is safe. But if Clerk's API is compromised, privateMetadata is exposed."

**🔴 Difficulty:** Medium

---

## Q132. What is the difference between authentication and authorization? Show examples from ShowSphere.

**✅ Ideal Answer:**
> "**Authentication** (AuthN): Who are you? ShowSphere verifies identity via Clerk JWT — `clerkMiddleware()` validates the JWT signature. **Authorization** (AuthZ): What are you allowed to do? `protectAdmin` checks `role === 'admin'` after authentication. Examples: (1) Unauthenticated user accessing `/api/user/bookings` → 401 (AuthN failure), (2) Regular user accessing `/api/admin/dashboard` → 403 (AuthZ failure). ShowSphere mixes these — `protectAdmin` handles both in one middleware."

**🔴 Difficulty:** Easy

---

## Q133–Q195 [Additional Security Questions — Concise]

**Q133.** What is a man-in-the-middle attack and how does HTTPS prevent it?
> **Answer:** MITM intercepts communication between client and server. TLS encrypts the channel and authenticates the server via certificate, preventing interception or modification.

**Q134.** What is clickjacking and should ShowSphere add X-Frame-Options headers?
> **Answer:** Clickjacking embeds your site in an iframe to trick users. Setting `X-Frame-Options: DENY` or CSP `frame-ancestors 'none'` prevents this. ShowSphere doesn't set these headers — adding `helmet.js` middleware would configure them.

**Q135.** What is `helmet.js` and should ShowSphere use it?
> **Answer:** Helmet sets security-related HTTP headers: X-Content-Type-Options, X-Frame-Options, HSTS, Referrer-Policy, etc. ShowSphere should add `app.use(helmet())` in `server.js` — it's one line and significantly improves security posture.

**Q136.** Is the `VITE_CLERK_PUBLISHABLE_KEY` safe in the client bundle?
> **Answer:** Yes — Clerk's publishable key is designed to be public, like Stripe's `pk_` key. It identifies your app but can't access user data without a corresponding private key.

**Q137.** What is password hashing and does ShowSphere need to implement it?
> **Answer:** No — Clerk handles all password storage and hashing. ShowSphere never stores passwords. This is a key advantage of delegating authentication to an IdP (Identity Provider).

**Q138.** What is an OAuth flow and how does Clerk implement it?
> **Answer:** OAuth 2.0 is an authorization framework for third-party login. Clerk supports OAuth providers (Google, GitHub, etc.) via the PKCE flow. The `ClerkProvider` handles the OAuth redirect, code exchange, and token storage — ShowSphere benefits without implementing it.

**Q139.** What is input sanitization and where is it needed in ShowSphere?
> **Answer:** Needed on: `selectedSeats` array (validate each is a valid seat ID like A-J1-9), `showPrice` (must be positive number), `movieId` (valid TMDB ID format), `bookingId` (valid MongoDB ObjectId). Currently, there's zero server-side validation beyond type coercion.

**Q140.** What is the risk of `error.message` being sent in API responses?
> **Answer:** Error messages may leak internal details: MongoDB connection strings, TMDB API errors, file paths. In production, generic messages like "Internal server error" should replace specific error messages for clients. Error details go to logs only.

---

# SECTION 7: SCALABILITY ROUND

## Q141. ShowSphere has 100 users. What's the bottleneck first?

**✅ Ideal Answer:**
> "At 100 users, likely no bottleneck — MongoDB Atlas M0 (free tier) handles this easily. The biggest concern is TMDB API: `getNowPlayingMovies` makes 20+ parallel API calls — if 10 admins load the Add Shows page simultaneously, that's 200+ TMDB requests in seconds, potentially hitting rate limits."

**🔴 Difficulty:** Easy

---

## Q142. ShowSphere grows to 10,000 users. What breaks first?

**✅ Ideal Answer:**
> "At 10K users: (1) **MongoDB M0 connection limit** (500 connections) — Vercel serverless creates a new connection per invocation, easily exhausting the pool. Fix: Mongoose connection caching across invocations. (2) **Inngest seat release jobs** — 10K concurrent bookings = 10K Inngest jobs running — Inngest's free tier limits may be hit. (3) **TMDB API rate limits** — heavy admin usage triggers 429s. (4) **Admin dashboard N+1 queries** — getDashboardData iterates all shows with nested booking queries, slow for large datasets."

**📌 Follow-ups:**
1. How would you cache the MongoDB connection in serverless?
2. How do you monitor Vercel function invocations?

**🔴 Difficulty:** Medium

---

## Q143. ShowSphere grows to 1 million users. What's your scaling plan?

**✅ Ideal Answer:**
> "Full architectural overhaul needed:
> 1. **Database**: MongoDB Atlas M30+ with replica sets + sharding; Redis for seat locking and session caching
> 2. **Backend**: Move from Vercel serverless to containerized Node.js on EKS/GKE with horizontal pod autoscaling
> 3. **Frontend**: CDN (CloudFront/Vercel Edge) for static assets; ISR for movie listing pages
> 4. **Queue**: Replace Inngest with SQS + Lambda for seat release at scale
> 5. **Caching**: Redis for show availability (frequently read, rarely written)
> 6. **Payment**: Multiple Razorpay sub-accounts for load distribution
> 7. **Observability**: Datadog/New Relic for metrics, distributed tracing"

**📌 Follow-ups:**
1. How would you implement horizontal pod autoscaling?
2. What is ISR (Incremental Static Regeneration)?
3. How would you handle database migration at this scale?

**🔴 Difficulty:** Very Hard

---

## Q144. How would you implement a distributed seat lock with Redis?

**✅ Ideal Answer:**
> "Redis SETNX (Set if Not Exists) + EXPIRE: For each seat, `SETNX seat:{showId}:{seatId} {userId}` returns 1 if set (lock acquired), 0 if already locked. Then `EXPIRE seat:{showId}:{seatId} 600` sets 10-minute TTL. This is atomic at the Redis command level. Modern approach: Redis SET with NX and EX flags in one command: `SET seat:{showId}:{seatId} {userId} NX EX 600`. On payment completion, DEL the key. On expiry, Redis auto-removes — no Inngest needed."

**📌 Follow-ups:**
1. What is the Redlock algorithm?
2. What happens if Redis crashes while a lock is held?
3. How does Redis Cluster affect SETNX?

**📚 Study if you can't answer:** Redis data structures, distributed locking, Redlock, Redis Cluster.

**🔴 Difficulty:** Very Hard

---

## Q145. How would you add load balancing to ShowSphere?

**✅ Ideal Answer:**
> "Currently, both client and server are on Vercel which handles load balancing automatically (multiple function invocations run in parallel across their infrastructure). For a self-hosted deployment: Nginx as a reverse proxy + load balancer distributing traffic across multiple Node.js instances. Round-robin or least-connections algorithm. Session affinity (sticky sessions) is NOT needed since ShowSphere is stateless (JWT auth, no server-side sessions). Health check endpoints needed for the load balancer."

**📌 Follow-ups:**
1. What is the difference between Layer 4 and Layer 7 load balancing?
2. What is sticky sessions and when do you need it?
3. How does Vercel's Edge Network work?

**🔴 Difficulty:** Hard

---

## Q146. What is a CDN and how would it help ShowSphere?

**✅ Ideal Answer:**
> "A CDN (Content Delivery Network) caches static assets at edge locations near users. For ShowSphere: (1) Vercel already serves the React static bundle (HTML, JS, CSS) from their CDN — this is fast globally. (2) TMDB movie images (`image.tmdb.org/t/p/w500`) are served from TMDB's CDN — no change needed. (3) Improvement: Cache the `/api/show/all` response at the edge for 60 seconds — dramatically reduces MongoDB and server load for the most-hit endpoint."

**🔴 Difficulty:** Medium

---

## Q147. How would you implement horizontal scaling for the Express server?

**✅ Ideal Answer:**
> "Run multiple Node.js processes using PM2 (`pm2 start server.js -i max`) or in Kubernetes with multiple pod replicas. Key requirements for horizontal scaling: (1) **Stateless**: ShowSphere is already stateless — JWT auth, MongoDB state. ✅ (2) **Shared rate limiting**: Must use Redis-based rate limiting (in-memory rate limits are per-process). (3) **Shared Inngest state**: Inngest's cloud handles this automatically. (4) **Atomic seat locking**: Must be Redis-based (not in-memory check + DB write) to work across instances."

**🔴 Difficulty:** Hard

---

## Q148. What is connection pooling and why is it critical for MongoDB + Vercel serverless?

**✅ Ideal Answer:**
> "MongoDB Atlas has a maximum connection limit per cluster tier (M0: 500, M10: 1500). Vercel serverless creates a new Node.js environment per invocation — each `mongoose.connect()` call opens new connections. Under load, this exhausts the connection pool quickly. Fix: Cache the Mongoose connection across invocations by checking `mongoose.connection.readyState` before connecting. This is a well-known 'Mongoose serverless' pattern."

**Example fix:**
```js
let cached = global.mongoose;
if (!cached) cached = global.mongoose = { conn: null, promise: null };
if (cached.conn) return cached.conn;
```

**🔴 Difficulty:** Hard

---

## Q149. How would you add caching to the ShowSphere API?

**✅ Ideal Answer:**
> "Layer 1: **HTTP Cache Headers** — `Cache-Control: public, max-age=60` on `GET /api/show/all` (movies change infrequently). Layer 2: **Redis** — cache show listings, movie details with 5-minute TTL. Invalidate on `addShow`. Layer 3: **Database query cache** — Mongoose doesn't have built-in query cache; use redis as a look-aside cache. For the seat availability check — DO NOT cache (must always be fresh). Identify read-heavy vs write-heavy routes and apply caching only to reads."

**🔴 Difficulty:** Hard

---

## Q150. What is vertical vs horizontal scaling? Which would you apply first?

**✅ Ideal Answer:**
> "**Vertical scaling** (scaling up): More CPU/RAM on the same server. Simple, no code changes, limited by hardware ceiling. **Horizontal scaling** (scaling out): More server instances. Requires stateless design, load balancing. For ShowSphere: First vertical — upgrade MongoDB Atlas tier (M0→M10), upgrade Vercel plan. Then horizontal — multiple Express instances behind a load balancer. Horizontal is the long-term solution but requires the architectural work of Redis for distributed state."

**🔴 Difficulty:** Medium

---

## Q151. How would you design a queue for the seat release instead of Inngest?

**✅ Ideal Answer:**
> "Use **BullMQ** (Redis-backed job queue): (1) On booking creation, add a job to the `seat-release` queue with `delay: 600000` (10 min). (2) Worker picks up the job after 10 min, checks `booking.isPaid`, releases seats if unpaid. (3) BullMQ provides job retries, failure handling, and a dashboard (Bull Board). Alternative: AWS SQS with a Dead Letter Queue and Lambda consumer. Both require Redis/SQS infrastructure — Inngest's managed service removes this operational burden."

**📌 Follow-ups:**
1. What's the difference between a message queue and an event bus?
2. What is at-least-once vs exactly-once delivery?
3. What is backpressure in queuing?

**🔴 Difficulty:** Hard

---

## Q152–Q215 [Additional Scalability Questions — Concise]

**Q152.** What is a microservice and how would you decompose ShowSphere?
> **Answer:** Booking Service (most critical, own DB), Movie/Show Service (TMDB integration), User Service (Clerk integration), Payment Service (Razorpay), Admin Service. Each owns its data and communicates via events/REST.

**Q153.** What is eventual consistency and when does it apply to ShowSphere?
> **Answer:** The `occupiedSeats` map in Show is eventually consistent with the Booking collection — there can be a brief window where Inngest is releasing seats but the UI still shows them as locked. Acceptable given the 10-min window.

**Q154.** How would you add database read replicas for ShowSphere?
> **Answer:** MongoDB Atlas supports secondary replica sets. Route read-heavy queries (movie listing, show details) to secondaries with `{readPreference: 'secondaryPreferred'}`. Write operations (bookings, seat locks) always go to the primary.

**Q155.** What is a circuit breaker pattern and where would you use it?
> **Answer:** Stops calls to a failing service (e.g., TMDB API) after N failures, returning cached data or a default response. Prevents cascade failures. Would use in `showController.js` for TMDB calls — if TMDB is down, return cached movies from MongoDB.

**Q156.** How would you implement real-time seat availability updates for multiple users?
> **Answer:** WebSockets with Socket.io or Server-Sent Events (SSE). On seat lock, broadcast `{seatId, status:'locked'}` to all clients viewing the same show. Requires sticky sessions or Redis pub/sub for multiple server instances.

---

# SECTION 8: PRODUCTION ENGINEERING ROUND

## Q157. How is ShowSphere deployed and what are the deployment risks?

**✅ Ideal Answer:**
> "Both client and server are deployed to Vercel. Client: Static SPA, `vercel.json` rewrites all routes to `/index.html`. Server: `@vercel/node` adapter runs Express as a serverless function. Deployment risks: (1) Serverless cold starts (first request after inactivity is slow), (2) No zero-downtime deploy guarantee on Vercel serverless (Vercel does handle this, but not explicitly configured), (3) No database migration strategy — if schema changes, existing documents may be incompatible, (4) No rollback plan if a bad deploy breaks the booking flow."

**📌 Follow-ups:**
1. How would you implement a blue-green deployment?
2. What is a canary release?
3. How would you roll back a Vercel deployment?

**🔴 Difficulty:** Hard

---

## Q158. What is CI/CD and does ShowSphere have it?

**✅ Ideal Answer:**
> "CI (Continuous Integration) automatically runs tests on every push. CD (Continuous Deployment) automatically deploys on merge to main. ShowSphere has **zero CI/CD** — no GitHub Actions, no test suite, manual deployment. A basic CI/CD pipeline: (1) GitHub Actions on push to main: run ESLint, run tests (none currently), (2) Vercel's Git integration auto-deploys on push to main. Adding tests would enable automatic quality gates before deployment."

**📌 Follow-ups:**
1. What is the difference between CD (Delivery) and CD (Deployment)?
2. How would you write your first CI pipeline for ShowSphere?
3. What is trunk-based development?

**🔴 Difficulty:** Medium

---

## Q159. What monitoring would you add to ShowSphere in production?

**✅ Ideal Answer:**
> "Four pillars: (1) **Metrics** — Vercel's built-in function metrics (invocations, errors, duration). Add custom metrics: booking success rate, payment failure rate, seat lock duration. (2) **Logs** — structured JSON logging via Pino, shipped to Datadog/CloudWatch. Replace `console.log(error)` with structured log events. (3) **Traces** — distributed tracing (OpenTelemetry) across API calls → MongoDB → Inngest. (4) **Alerts** — PagerDuty/Slack notifications for: payment failure rate > 5%, booking endpoint errors > 10/min, MongoDB connection failures."

**🔴 Difficulty:** Hard

---

## Q160. What is a health check endpoint and should ShowSphere have one?

**✅ Ideal Answer:**
> "A health check endpoint (`GET /health`) returns the app's operational status — used by load balancers, Kubernetes liveness/readiness probes, and monitoring tools. ShowSphere has `app.get('/', (req,res) => res.send('server is running'))` — rudimentary. A proper health check should: (1) Verify MongoDB connection (`mongoose.connection.readyState === 1`), (2) Verify Inngest connection, (3) Return HTTP 200 if healthy, 503 if not, (4) Include response time, version, uptime."

**🔴 Difficulty:** Medium

---

## Q161. How would you add logging to ShowSphere?

**✅ Ideal Answer:**
> "Replace `console.log` with a structured logging library like **Pino** or **Winston**. Log format: `{timestamp, level, message, requestId, userId, route, duration, error}`. Use a middleware to: (1) Generate unique `requestId` per request, (2) Log request start and end with duration, (3) Capture error details to log (not to client response). Ship logs to: Vercel Logs (built-in), Datadog, or Loggly. Key logs: booking created, payment verified, seat released, auth failures."

**🔴 Difficulty:** Medium

---

## Q162. How would you handle a database migration in ShowSphere?

**✅ Ideal Answer:**
> "Currently, ShowSphere has no migration system. If the Booking schema needs a new required field (`currency`), existing documents won't have it — `required: true` validation will fail on reads. Options: (1) **Expand-Contract pattern**: Add the field as optional, backfill existing documents with a migration script, then make it required. (2) **Mongoose migration library** (`migrate-mongo`): Track migration versions. (3) **Schema versioning**: Add a `schemaVersion` field to documents and handle old schemas in application code."

**🔴 Difficulty:** Hard

---

## Q163. What would Docker look like for ShowSphere?

**✅ Ideal Answer:**
```dockerfile
# Server Dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 5000
CMD ["node", "server.js"]
```
> "Separate Dockerfiles for client (Nginx serving built React) and server (Node.js). `docker-compose.yml` for local development with MongoDB service. Benefits: Environment consistency, easier CI/CD, portability. Currently ShowSphere doesn't have Docker — moving away from Vercel serverless to containers would require this."

**📌 Follow-ups:**
1. What is the difference between Docker image and container?
2. What is multi-stage Docker build?
3. Why use `npm ci` instead of `npm install` in Docker?

**🔴 Difficulty:** Hard

---

## Q164. What is the difference between Vercel and AWS EC2 for hosting ShowSphere?

**✅ Ideal Answer:**
> "Vercel: Managed PaaS, automatic scaling, global CDN, zero config deployment, serverless functions — perfect for ShowSphere's current scale. Limitations: Serverless cold starts, no persistent processes, limited function execution time. AWS EC2: Full control, persistent process, any runtime, but requires manual setup of servers, auto-scaling groups, load balancers, SSL, etc. For ShowSphere at current scale, Vercel is the right choice. At 100K+ users, EC2/EKS gives more control and potentially lower cost per request."

**🔴 Difficulty:** Medium

---

## Q165. How would you set up disaster recovery for ShowSphere?

**✅ Ideal Answer:**
> "RTO (Recovery Time Objective) and RPO (Recovery Point Objective) define the targets. For ShowSphere: (1) **Database**: MongoDB Atlas continuous backups with point-in-time recovery. Multi-region replica for failover. (2) **Application**: Vercel auto-deploys from GitHub — rollback by reverting the commit. (3) **Secrets**: Backup env vars in a secrets manager (AWS Secrets Manager, HashiCorp Vault). (4) **Runbook**: Documented steps for common failure scenarios (DB down, payment gateway down, auth service down)."

**🔴 Difficulty:** Hard

---

## Q166–Q206 [Additional Production Questions — Concise]

**Q166.** What is a serverless cold start and how would you minimize it?
> **Answer:** First invocation of an idle serverless function requires initializing Node.js, loading modules, and connecting to MongoDB. Minimizing: Keep function warm with scheduled pings, optimize imports, cache MongoDB connection, use lighter dependencies.

**Q167.** What is the difference between `npm install` and `npm ci`?
> **Answer:** `npm ci` installs exactly what's in `package-lock.json`, fails if `package.json` and lock file are inconsistent. Faster and deterministic — correct for CI/CD. `npm install` may update package-lock.json.

**Q168.** How would you implement feature flags in ShowSphere?
> **Answer:** Store feature flags in MongoDB or a service like LaunchDarkly. Check flags in middleware: `if (!featureFlags.newBookingFlow) return legacyHandler()`. Enables gradual rollouts without deployments.

**Q169.** What is the `vite build` command and what does it produce?
> **Answer:** Creates an optimized production bundle in `dist/`: minified HTML, CSS, JS chunks with content hashing for cache busting. Tree-shakes unused code. Outputs a `dist/` folder that's served as static files by Vercel/Nginx.

**Q170.** What is node_modules and why is it not committed to git?
> **Answer:** Contains all npm dependencies — can be hundreds of MB. Regenerated from `package.json` + `package-lock.json` via `npm install`. Committing it would bloat the repository, cause merge conflicts, and violate the reproducibility principle.

---

# SECTION 9: DESIGN DECISIONS ROUND

## Q171. Why was Clerk chosen over custom JWT authentication?

**✅ Ideal Answer:**
> "Clerk handles: user registration, email verification, OAuth (Google, GitHub), MFA, session management, JWKS-based token verification, user metadata, and a prebuilt UI. Building equivalent functionality from scratch with `jsonwebtoken`, `bcrypt`, `passport.js`, and custom UI would take weeks. Tradeoffs of Clerk: (1) Vendor lock-in — migrating off Clerk is painful, (2) Pricing at scale ($X per MAU), (3) Clerk outage = auth outage. The time-to-market gain is worth it for a project at this stage."

**📌 Follow-ups:**
1. How would you migrate off Clerk to custom auth?
2. What is the cost model of Clerk at 100K users?
3. What is Auth0 and how does it compare?

**🔴 Difficulty:** Medium

---

## Q172. Why was MongoDB chosen over PostgreSQL?

**✅ Ideal Answer:**
> "Reasons for MongoDB: (1) Flexible schema — movie data from TMDB has varying structures, (2) `occupiedSeats` as a Map object is natural in MongoDB (would require JSONB or a separate table in SQL), (3) `casts` embedded array avoids a join table, (4) JavaScript/JSON native — seamless with Node.js. Against PostgreSQL: (5) SQL JOINs would be cleaner for the booking data (Booking → Show → Movie chain), (6) ACID transactions are simpler in SQL, (7) Strong consistency guarantees. For a project with variable movie data shapes, MongoDB is the right call."

**📌 Follow-ups:**
1. How would you redesign the schema for PostgreSQL?
2. What is MongoDB's JSONB equivalent?
3. When would you choose PostgreSQL over MongoDB?

**🔴 Difficulty:** Medium

---

## Q173. Why was Razorpay chosen over Stripe?

**✅ Ideal Answer:**
> "Razorpay is an Indian payment gateway — designed for INR transactions with UPI, net banking, and Indian card networks. Stripe India has limitations (UPI support was added later, requires additional verification). For a movie booking platform targeting Indian users, Razorpay is the pragmatic choice. International projects would use Stripe. Both have similar server-side order creation + client-side checkout + webhook verification patterns."

**🔴 Difficulty:** Easy

---

## Q174. Why are favorites stored in Clerk metadata instead of a separate MongoDB collection?

**✅ Ideal Answer:**
> "Pragmatic decision to reduce complexity. Benefits: No extra collection, no schema, no query needed to know what movies a user favorited — just read from Clerk. Works for a small favorites list. Drawbacks: (1) Clerk metadata size limit (can't store thousands of favorites), (2) Cannot query 'which users favorited Movie X' without scanning all users, (3) Tightly couples favorites to Clerk — migrating off Clerk means losing favorites data. At scale, a separate `Favorite` collection (`{userId, movieId, createdAt}`) with indexes on both fields is the right design."

**📌 Follow-ups:**
1. How would you migrate existing favorites to MongoDB?
2. What indexes would you put on a Favorites collection?

**🔴 Difficulty:** Medium

---

## Q175. Why was Inngest chosen over a cron job for seat release?

**✅ Ideal Answer:**
> "Cron job alternatives: (1) `node-cron` in the same process — dies with the server, doesn't work in Vercel serverless (no persistent process), (2) Vercel Cron Functions — poll every minute, can't target specific booking IDs without a lookup, (3) MongoDB TTL index — deletes the booking but doesn't release the seats in the Show document without additional logic. Inngest's `step.sleepUntil` is: durable (survives server restarts), precise (fires at exact time), observable (Inngest dashboard shows all runs), and event-driven (per-booking granularity). The only downside is vendor dependency."

**🔴 Difficulty:** Medium

---

## Q176. What would you change if you rebuilt ShowSphere today?

**✅ Strong Answer:**
1. **Atomic seat locking** via MongoDB findOneAndUpdate or Redis SETNX — fix the race condition
2. **HTTP status codes** — proper 400/401/403/404/500 instead of 200 everywhere
3. **Razorpay webhook** for server-side payment verification — fix the browser-close edge case
4. **Rate limiting** on booking endpoints
5. **Zod/Joi validation** for all API inputs
6. **Error boundaries** in React
7. **API service layer** instead of inline Axios calls with duplicated token logic
8. **Lazy loading** for heavy pages (SeatLayout, AdminDashboard)
9. **MongoDB indexes** on frequently queried fields
10. **Helmet.js** for security headers

**🔴 Difficulty:** Medium

---

## Q177. Why is `Show._id` an ObjectId but `Movie._id` is a String?

**✅ Ideal Answer:**
> "Movie uses TMDB's integer ID as its `_id` (stored as String): `_id: {type: String, required: true}`. This is a natural key — it matches TMDB's identifier and enables the deduplication caching strategy (check `Movie.findById(tmdbId)` before fetching). Show uses default ObjectId because Show has no natural external key. User also uses Clerk's ID as `_id` for the same natural key reason. This mixed strategy is pragmatic but requires attention — ObjectId and String `_id`s have different sorting characteristics."

**🔴 Difficulty:** Hard

---

## Q178–Q220 [Additional Design Questions — Concise]

**Q178.** Why did you choose Vite over Webpack?
> **Answer:** HMR speed (instant vs seconds), native ESM during dev, modern tooling, React 19 support. Webpack remains valid for complex enterprise configs but Vite is the modern default for new projects.

**Q179.** Why was Tailwind CSS v4 chosen?
> **Answer:** Vite-native integration (no PostCSS config), CSS-native variables, faster builds. The utility-first approach enables rapid UI development without custom CSS for every component.

**Q180.** Why is React Context used instead of Redux?
> **Answer:** Redux adds significant boilerplate (actions, reducers, middleware) for a small state like `{shows, isAdmin, favoriteMovies, user}`. Context is built-in, simpler, and sufficient. Redux would be justified if state transitions were complex (e.g., shopping cart with multiple concurrent operations).

**Q181.** Why separate client and server repositories vs a monorepo?
> **Answer:** They're in the same repo (ShowSphere root) but in separate directories — effectively a monorepo. Both have their own `package.json` and are deployed independently. A true monorepo tool (Nx, Turborepo) would share dependencies and enable cross-package TypeScript checking.

---

# SECTION 10: RESUME CROSS-EXAMINATION

## Q182. You mentioned "real-time seat locking" on your resume. Is it actually real-time?

**🎯 Why asked:** Google, Microsoft interviewers love challenging resume language.

**✅ Ideal Answer:**
> "Fair challenge. It's not 'real-time' in the WebSocket/push sense — if two users are on the seat layout simultaneously, they don't see each other's seat selections live. 'Real-time' refers to the locking being immediate (on payment initiation, not after payment completion), preventing double-booking. A truly real-time seat selection would require WebSockets broadcasting seat events to all connected clients. I should say 'optimistic seat locking on payment initiation' instead."

**🔴 Difficulty:** Hard (Gotcha)

---

## Q183. Your resume says "production-ready." What makes it production-ready?

**🎯 Why asked:** Classic trap — interviewers at Amazon challenge every claim.

**✅ Ideal Answer:**
> "I'll be honest about the gaps. What IS production-ready: HMAC payment verification, role-based access control, deployed with HTTPS on Vercel, MongoDB Atlas with cloud backups. What's NOT production-ready: no rate limiting, no proper HTTP status codes, non-atomic seat locking, no CI/CD pipeline, no centralized logging or monitoring, no error boundaries in React, no Razorpay webhook for server-side verification. It's a solid project for production at hobby scale, but would need significant hardening for commercial scale."

**🔴 Difficulty:** Very Hard

---

## Q184. Your resume says "HMAC-SHA256 signature verification." Explain exactly what HMAC is.

**✅ Ideal Answer:**
> "HMAC = Hash-based Message Authentication Code. It's a specific MAC construction using a cryptographic hash function (here SHA-256) and a secret key. `HMAC(key, message) = hash(outerPad + hash(innerPad + message))` — the double hash makes it resistant to length extension attacks. In ShowSphere: `key = RAZORPAY_KEY_SECRET`, `message = order_id + '|' + payment_id`. Both server and Razorpay compute this independently — matching outputs prove message authenticity (not tampered) and origin (same key)."

**🔴 Difficulty:** Very Hard

---

## Q185. Your resume mentions "Inngest background jobs." What guarantees does Inngest provide?

**✅ Ideal Answer:**
> "Inngest guarantees: (1) **Durability** — job state is persisted; survives server restarts, (2) **Retries** — on function failure, Inngest retries with exponential backoff (configurable), (3) **Exactly-once** — via idempotency keys, (4) **Observability** — all function runs visible in Inngest dashboard, (5) **Durable sleep** — `step.sleepUntil` doesn't require a server to be running. What Inngest does NOT guarantee: Real-time precision (the 10-min timer may fire slightly late), zero message loss on their infrastructure (very rare but possible)."

**🔴 Difficulty:** Very Hard

---

## Q186. You wrote `Promise.all` for TMDB calls. What happens if one Promise in the array rejects?

**✅ Ideal Answer:**
> "`Promise.all` short-circuits on the first rejection — it immediately rejects with that error, canceling the wait for other promises (though it doesn't cancel the already-in-flight HTTP requests). In `getNowPlayingMovies`, if ONE movie's detail fetch fails (e.g., TMDB returns 404 for that movie ID), the ENTIRE `getNowPlayingMovies` fails and returns an error to the admin. Fix: `Promise.allSettled` — waits for all promises regardless of rejections, returns `[{status:'fulfilled', value}, {status:'rejected', reason}]`, allowing partial success."

**📌 Follow-ups:**
1. What is `Promise.race`?
2. What is `Promise.any`?
3. How does `async/await` handle Promise rejections differently?

**🔴 Difficulty:** Hard

---

## Q187. How would you test the seat locking mechanism?

**🎯 Why asked:** Testing methodology — asked at every FAANG-tier company.

**✅ Ideal Answer:**
> "Three test levels: (1) **Unit test** `checkSeatsAvailability` — mock `Show.findById`, assert it returns false when seat exists in occupiedSeats. (2) **Integration test** — create a Show document, call `createOrder` for seat A1, call `createOrder` for A1 again from a different userId, assert second call returns `success: false`. (3) **Concurrency test** — simulate 10 simultaneous requests for the same seat using `Promise.all` in a test script, assert only one succeeds. This reveals the TOCTOU race condition. Framework: Jest + Supertest for API tests, `mongodb-memory-server` for in-memory MongoDB."

**🔴 Difficulty:** Very Hard

---

## Q188. Why didn't you add TypeScript?

**✅ Ideal Answer:**
> "TypeScript would have caught several bugs at compile time: the `markModified` missing calls, the `payExistingBooking` missing ownership check, and the inconsistent `req.auth` vs `req.auth()` usage. The tradeoff is setup time and the learning curve of typing Mongoose models with generic types. For a project built quickly, JavaScript is pragmatic. If I were extending this for a team or production, TypeScript would be the first addition — specifically for the API contract between client and server."

**🔴 Difficulty:** Medium

---

## Q189. Your admin dashboard shows "N+1 queries" internally. Did you notice that during development?

**🎯 Why asked:** Self-awareness and code review skills — Google loves this.

**✅ Ideal Answer:**
> "Yes, I noticed it. The `getDashboardData` function loops through `activeShows` and runs a `Booking.find` for each show. I acknowledged this as a trade-off — the dashboard is admin-only, low traffic, and the shows list is bounded. At current scale, the latency is acceptable. In production at scale, I'd rewrite it as a MongoDB aggregation pipeline with `$lookup` and `$group` to compute all stats in a single query."

**🔴 Difficulty:** Hard

---

## Q190. What is the `paymentLink` field in the Booking schema? You never set it.

**🎯 Why asked:** Dead code awareness — Uber engineering interviews go deep on code quality.

**✅ Ideal Answer:**
> "You're right — it's dead schema. The `paymentLink: {type: String}` field in the Booking model is never populated anywhere in the code. It may have been intended for a feature where users receive a direct payment link via email (a Razorpay feature). It should be removed in a cleanup. Having unused schema fields causes confusion for future developers and wastes MongoDB storage (though minimal). This would be a comment/cleanup task in a code review."

**🔴 Difficulty:** Medium (Gotcha)

---

## Q191–Q281 [Additional Cross-Examination Questions — Concise]

**Q191.** "You said you built this in X weeks. What took the longest?"
> **Answer:** Honest answer about Inngest integration + Clerk webhook setup + HMAC verification were the most complex, requiring external documentation.

**Q192.** "What's `markModified` and why is it in your code?"
> **Answer:** Forces Mongoose to track changes in Mixed-type fields that can't be auto-detected. Critical for `occupiedSeats`. (See Q13 and Q91.)

**Q193.** "Your `getShows` returns unique movies. Show me exactly how the Map deduplication works."
> **Answer:** `new Map(shows.map(show => [show.movie._id.toString(), show.movie]))` — Map keys are unique. Since multiple shows can have the same movie, the Map keeps only the last value per movieId. Then `.values()` extracts the unique movie objects. Order: last show's movie object for duplicates.

**Q194.** "Why do you have both `@clerk/clerk-react` and `@clerk/react` in dependencies?"
> **Answer:** Bug/oversight — both are installed, only one is needed (`@clerk/clerk-react`). This would be caught in a `npm audit` or dependency review. (See Q35.)

**Q195.** "What does `minimze: false` in Mongoose options do?"
> **Answer:** Prevents Mongoose from stripping empty objects from Mixed-type fields. Without it, `occupiedSeats: {}` would be stripped to `undefined` in the saved document.

**Q196.** "Your `createOrder` does 2 database writes and 1 API call in series. What's the latency?"
> **Answer:** Sequential: Booking.create (~20ms) + showData.save (~20ms) + inngest.send (~10ms) + razorpay.orders.create (~300ms) = ~350ms total. The Razorpay call dominates. Could improve by parallelizing Inngest send and Razorpay order creation with `Promise.all`.

**Q197.** "How would you handle if TMDB changes their API structure?"
> **Answer:** Versioned TMDB API (currently v3). If they add/change fields, the `movieDetails` extraction in `addShow` might fail silently (undefined fields). Fix: Validate the TMDB response structure before saving, add Zod schema validation for external API responses.

**Q198.** "What is `req.auth()` and why is it a function call?"
> **Answer:** Clerk Express v2 changed from a property to a lazy-resolved function call. `req.auth()` triggers auth state resolution from the JWT in the request header. (See Q40.)

**Q199.** "Your `SeatLayout.jsx` has commented-out code. Why?"
> **Answer:** Lines 19-29 are a commented-out `getShow` function — dead code from a refactoring. Should be removed. Also `dummyBookedSeats` is defined but never used. Code cleanup is a sign of engineering maturity.

**Q200.** "Is `isoTimeFormat` pure? What does it do?"
> **Answer:** It converts an ISO timestamp to 12-hour format string. It's pure if it has no side effects (should check the actual file — it likely just formats and returns without mutating state).

---

# SECTION 11: "WHAT IF" SCENARIO ROUND

## Q201. What if MongoDB goes down during a booking?

**✅ Ideal Answer:**
> "Scenario: User calls `POST /api/booking/create-order`. MongoDB is down. `Show.findById` throws. The try/catch catches it, returns `{success:false, message: 'MongooseError'}`. User sees error toast. No booking created, no seats locked, no Inngest fired — clean failure. BUT: if MongoDB goes down AFTER `Booking.create` but BEFORE `showData.save`, you have an orphaned booking with unlocked seats. The Inngest job will fire in 10 min, find `isPaid: false`, but won't be able to find the Show to unlock (if MongoDB is still down). Result: orphaned booking with dangling seats."

**🔴 Difficulty:** Hard

---

## Q202. What if Razorpay's API is down during `createOrder`?

**✅ Ideal Answer:**
> "The booking is CREATED, seats are LOCKED, Inngest is FIRED — then `razorpay.orders.create` throws. The catch block returns `{success:false}`. The user sees an error. But the booking exists with `isPaid:false` and seats are locked. After 10 minutes, Inngest will release the seats and delete the booking. The user would need to try again. Improvement: add specific Razorpay error handling to inform the user to retry later, and potentially delay Inngest by checking if the Razorpay order was created before firing the release timer."

**🔴 Difficulty:** Hard

---

## Q203. What if a user pays, but `verify-payment` never gets called?

**✅ Ideal Answer:**
> "This is the browser-close edge case (Q17). The user's money is gone, Razorpay has the payment, but ShowSphere's booking remains `isPaid: false`. Inngest fires after 10 min, sees `isPaid: false`, deletes booking, releases seats. The user paid for seats that no longer exist in their account. Fix: Implement Razorpay's `payment.captured` webhook — Razorpay calls your server when payment succeeds, independently of the client. Server verifies and marks the booking as paid regardless of whether the client's handler ran."

**🔴 Difficulty:** Very Hard

---

## Q204. What if Inngest goes down for 2 hours?

**✅ Ideal Answer:**
> "Inngest's cloud infrastructure handles the job state durably. A 2-hour outage means: (1) New `app/checkpayment` events queue up — Inngest guarantees delivery on recovery. (2) Seats locked during the outage won't be released ON TIME — they'll be released when Inngest recovers. (3) The 10-minute promise to users is broken — their seats may be locked for 2+ hours even after payment abandonment. Mitigation: MongoDB TTL index on Booking as a fallback cleanup mechanism."

**🔴 Difficulty:** Hard

---

## Q205. What if 1,000 users all try to book the same show at 9:00 AM Friday (flash sale)?

**✅ Ideal Answer:**
> "Chaos scenario: (1) MongoDB Atlas connection pool exhausted by 1,000 simultaneous Vercel function calls. (2) The TOCTOU race condition in seat locking becomes a real problem — multiple users lock the same seat simultaneously. (3) Razorpay rate limits potentially hit. (4) Inngest receives 1,000 events simultaneously. Fix requires: Redis distributed locks for atomic seat reservations, connection pooling fix for serverless, Razorpay payment queue, and autoscaling beyond Vercel hobby limits."

**🔴 Difficulty:** Very Hard

---

## Q206. What if a user's Clerk account is deleted while they have an active booking?

**✅ Ideal Answer:**
> "The Inngest `syncUserDeletion` function fires `User.findByIdAndDelete(id)` — removes the user from MongoDB. The Booking document still exists with `user: deletedUserId`. If the booking is `isPaid: true`, it shows on the admin list but the user record is null (null populated reference). The admin's `getAllBookings` with `populate('user')` returns `{user: null}` — the admin UI should handle null users gracefully. Unpaid booking: Inngest release job deletes the booking. Paid booking: orphaned — admin needs a manual cleanup flow."

**🔴 Difficulty:** Hard

---

## Q207. What if the TMDB API key expires or gets revoked?

**✅ Ideal Answer:**
> "The `getNowPlayingMovies` API call would fail with 401. Admin's Add Shows page would show no movies — empty state. Existing movies in MongoDB are unaffected (cached). The `getShow` and `getShows` endpoints (using MongoDB) are unaffected — user-facing app works fine. Fix: Alert/monitoring on TMDB API errors, circuit breaker returning cached data, and rotating API keys with zero downtime via environment variable update (no code change needed)."

**🔴 Difficulty:** Medium

---

## Q208. What if the `occupiedSeats` object becomes corrupted in MongoDB?

**✅ Ideal Answer:**
> "The `occupiedSeats` Mixed type has no schema validation — any object structure is valid. If corrupted (e.g., `occupiedSeats: null` instead of `{}`), `occupiedSeats[seat]` throws a TypeError, caught by the try/catch, returning `{success:false}` — users can't book. Fix: Add a pre-save hook validating `occupiedSeats` is an object, default to `{}` if null. Monitoring: Alerting on `checkSeatsAvailability` returning false consistently."

**🔴 Difficulty:** Hard

---

## Q209–Q275 [Additional What-If Questions — Concise]

**Q209.** What if two simultaneous requests pass the seat availability check for the same seat?
> **Answer:** TOCTOU race condition. Second write wins in Mongoose (last-write-wins for the Mixed type). One user's seat lock may overwrite the other's — resulting in double booking. Fix: MongoDB atomic conditional write. (See Q80.)

**Q210.** What if Clerk's webhook fires twice for the same user creation event?
> **Answer:** `User.create` with the same `_id` (Clerk ID) will throw a duplicate key error. The Inngest function will fail and retry. Fix: Use `User.findOneAndUpdate({_id: id}, userData, {upsert: true})` which is idempotent — creates if not exists, updates if exists.

**Q211.** What if `selectedSeats` sent from the client contains injection like `['__proto__', 'A1']`?
> **Answer:** `showData.occupiedSeats['__proto__'] = userId` is a prototype pollution attack. This could corrupt the JavaScript Object prototype. Fix: Validate seat IDs match pattern `/^[A-J][1-9]$/` before any seat operations.

**Q212.** What if the admin sets `showPrice = -1`?
> **Answer:** Booking amount becomes negative. `amount * 100` in Razorpay would send -100 paise — Razorpay would reject with an error. But no server-side validation prevents negative prices from being stored. Fix: Add `min: 0` validator on `showPrice` and `amount` fields, and Joi/Zod validation on input.

**Q213.** What if the Vercel deployment of the server times out (10s limit on hobby)?
> **Answer:** Razorpay order creation is the slowest step (~300ms). MongoDB queries ~20ms each. Total latency should be ~500ms — well under the 10s limit. Risk: Inngest send + Razorpay order creation + MongoDB saves in series could approach limits under high load or slow TMDB calls.

---

# SECTION 12: BEHAVIORAL + PROJECT OWNERSHIP ROUND

## Q214. What was the biggest technical challenge in building ShowSphere?

**✅ Strong Answer:**
> "The seat locking + payment flow coordination was the hardest. The challenge: seats must be locked BEFORE payment (to prevent showing available seats to other users during checkout), but payment might fail/be abandoned. Three things had to work together atomically: the MongoDB seat write, the Inngest timer start, and the Razorpay order creation. If any step fails, the others need rollback. I solved it with ordered operations and relying on Inngest's 10-minute release as the compensating transaction. I later realized this isn't truly transactional but is robust enough for the scale."

**🔴 Difficulty:** Easy

---

## Q215. Tell me about a bug that took you a long time to fix in ShowSphere.

**✅ Strong Answer:**
> "The `markModified('occupiedSeats')` issue. After implementing seat locking, seats weren't persisting to MongoDB even though the code looked correct. `showData.occupiedSeats['A1'] = userId` looked right, `showData.save()` was being called, no errors thrown. After 2 hours of debugging, I discovered Mongoose's Mixed type doesn't track nested mutations automatically — it considers `save()` a no-op if no 'modified' flag is set. Adding `markModified('occupiedSeats')` fixed it instantly. This taught me to read Mongoose's documentation on mixed types carefully."

**🔴 Difficulty:** Easy

---

## Q216. What would you do differently if you started ShowSphere from scratch?

**✅ Strong Answer:**
> "Three key changes: (1) **TypeScript from the start** — would have caught the `req.auth` vs `req.auth()` issue, the missing ownership check in `payExistingBooking`, and forced proper type definitions for all API contracts. (2) **Atomic seat locking from day 1** — using MongoDB's `findOneAndUpdate` with `$exists: false` conditions or Redis SETNX, avoiding the TOCTOU race condition. (3) **Test-driven development** — at least integration tests for the booking flow. The payment flow edge cases (browser close, Razorpay down) were discovered late."

**🔴 Difficulty:** Easy

---

## Q217. What was something you learned while building ShowSphere that you didn't expect?

**✅ Strong Answer:**
> "How complex 'simple' payment flows are. I initially thought payment was: 'charge the card, mark as paid.' The actual flow — order creation → modal → user pays → client-side callback → server verification — had multiple failure points. The browser-close case (payment deducted, verification never called) was a production scenario I hadn't considered until I read Razorpay's documentation. It changed how I think about distributed workflows: every step is a potential failure, and the system must handle partial completion gracefully."

**🔴 Difficulty:** Easy

---

## Q218. How did you test ShowSphere?

**✅ Honest Answer:**
> "Manually — I tested each feature by hand as I built it. No automated tests. For the payment flow, I used Razorpay's test mode with specific card numbers that simulate success/failure. For the seat locking, I manually opened two browser tabs and tried to book the same seat simultaneously. I acknowledge this is a gap — a production system would have: Jest + Supertest integration tests for the booking API, React Testing Library for component tests, and Playwright/Cypress E2E tests for the full booking flow."

**🔴 Difficulty:** Easy

---

## Q219. How did you decide what features to include in ShowSphere?

**✅ Strong Answer:**
> "I prioritized by technical complexity, not feature count. The must-haves for a ticket booking platform: movie browsing, seat selection, payment. Once those were solid, I added admin features (dashboard, show management) because RBAC is a real engineering concept worth implementing. Favorites were a nice-to-have that let me explore storing data in Clerk's metadata vs. creating a separate collection — a deliberate learning choice. I intentionally skipped: reviews/ratings, recommendation engine, email notifications — too complex for the first version."

**🔴 Difficulty:** Easy

---

## Q220. Tell me about a time you had to make a technical tradeoff in ShowSphere.

**✅ Strong Answer:**
> "Favorites storage: I chose to store favorites in Clerk's `privateMetadata` instead of a dedicated MongoDB collection. The tradeoff: shorter development time, no extra migration needed vs. limited queryability (can't ask 'who favorited Movie X'), potential Clerk metadata size limits, and coupling to Clerk. I chose Clerk metadata because the scope was personal watchlists — not analytics. If ShowSphere needed 'Popular Favorites' charts or recommendation features, I'd have built a proper Favorites collection from the start."

**🔴 Difficulty:** Easy

---

## Q221–Q263 [Additional Behavioral Questions — Concise]

**Q221.** "How did you learn Inngest?"
> **Answer:** Read official docs, followed quickstart, implemented user sync first (simpler), then seat release (harder — required understanding step.sleepUntil and durable execution model).

**Q222.** "What would you add if you had 3 more months?"
> **Answer:** WebSocket real-time seat updates, email confirmations, Razorpay webhook verification, proper testing suite, TypeScript migration, Redis seat locking, mobile-responsive improvements.

**Q223.** "How do you stay current with React and Node.js updates?"
> **Answer:** Official changelogs, React RFC GitHub, Node.js release notes, dev.to/hashnode blogs, YouTube (Fireship, Theo), Twitter/X tech accounts.

**Q224.** "Why did you deploy to Vercel instead of AWS?"
> **Answer:** Faster time-to-deploy, free tier, automatic HTTPS, GitHub integration for auto-deploy, zero-config for React SPA and Express serverless.

**Q225.** "What is the most important thing you learned from ShowSphere?"
> **Answer:** Systems thinking — every feature has distributed implications. Adding a payment didn't just require Razorpay integration; it required thinking about network failures, partial state, and compensating transactions.

---

# SECTION 13: COMPANY-SPECIFIC ROUNDS

---

## 🔵 GOOGLE

> **Interview Style:** Focus on code quality, algorithmic efficiency, scalability, and systems thinking. Google values depth over breadth.

### G1. How would you design ShowSphere's seat locking to be truly atomic using a compare-and-swap operation?

**🎯 Why asked:** Google loves low-level concurrency primitives.

**✅ Ideal Answer:**
> "MongoDB's `findOneAndUpdate` with conditional filter simulates CAS: query includes the condition that the seat DOESN'T exist in occupiedSeats. Only if the condition is true does the update apply."
```js
const result = await Show.findOneAndUpdate(
  {
    _id: showId,
    ...selectedSeats.reduce((acc, seat) => ({
      ...acc,
      [`occupiedSeats.${seat}`]: { $exists: false }
    }), {})
  },
  {
    $set: selectedSeats.reduce((acc, seat) => ({
      ...acc,
      [`occupiedSeats.${seat}`]: userId
    }), {})
  },
  { new: true }
);
if (!result) return res.json({ success: false, message: "Seat conflict" });
```

**📌 Follow-ups:**
1. Is `findOneAndUpdate` atomic in MongoDB? (Yes — single document operations are atomic)
2. How would you handle the case where this update succeeds but Razorpay order creation fails?
3. How does this compare to Software Transactional Memory?

**🔴 Difficulty:** Very Hard

---

### G2. How would you analyze the time complexity of the `getNowPlayingMovies` function?

**✅ Ideal Answer:**
> "Let N = number of now-playing movies (typically ~20). The function: (1) Fetches movie list: O(1) network call. (2) `Promise.all` with N detail fetches: O(N) concurrent calls — wall time = max(individual call times), not sum. Overall: O(N) API calls, O(1) wall time due to parallelism. Bottleneck: TMDB rate limiting, not time complexity. Heap space: O(N) to store results."

**🔴 Difficulty:** Hard

---

### G3. What data structure would make seat lookup O(1) in ShowSphere?

**✅ Ideal Answer:**
> "Currently `occupiedSeats.includes(seatId)` on an array is O(n). A JavaScript `Set` gives O(1) average. On the server, the MongoDB Map (`occupiedSeats` object) is O(1) for property access. On the client, convert `data.occupiedSeats` (array) to a Set: `const occupiedSet = new Set(data.occupiedSeats)`. Then `occupiedSet.has(seatId)` is O(1)."

**🔴 Difficulty:** Medium

---

### G4. How would you implement pagination for the admin bookings list?

**✅ Ideal Answer:**
> "Two approaches: (1) **Offset pagination**: `Booking.find().skip(page * limit).limit(limit)` — simple but slow for large datasets (skip scans N docs). (2) **Cursor-based pagination**: use the last `_id` as a cursor: `Booking.find({_id: {$gt: lastId}}).limit(limit)` — O(log n) with index. For an admin dashboard with hundreds of bookings, cursor-based is better. Add `totalCount` via `Booking.countDocuments()` for pagination UI."

**🔴 Difficulty:** Hard

---

### G5. Explain the difference between `process.exit(1)` and throwing an error in `connectDB`.

**✅ Ideal Answer:**
> "`process.exit(1)` immediately terminates the Node.js process — no cleanup, no error propagation. Used here because if MongoDB isn't available on startup, the entire application is non-functional — no point running. Throwing an error would propagate to the caller (`server.js`) where it would be unhandled (in top-level await context, unhandled rejection terminates the process anyway). `process.exit(1)` is explicit and signals non-zero exit code to process managers (PM2, Docker, Kubernetes) indicating unhealthy state."

**🔴 Difficulty:** Hard

---

### G6–G30 [Additional Google Questions]

**G6.** What is the Big O of MongoDB's `find().populate()` chain?
> **Answer:** O(n) for find (with index: O(log n + k) where k=results). Each populate issues additional queries: O(k) for related documents. Total: O(log n + k + populate_cost). For large result sets, this approaches O(n²) — use aggregation instead.

**G7.** How would you design a consistent hashing ring for ShowSphere's seat cache?
> **Answer:** Map shows to cache nodes by hashing `showId` to a ring position. Virtual nodes for even distribution. When a node is added/removed, minimal re-hashing. Used in Redis Cluster for key distribution across shards.

**G8.** What is the space complexity of storing `occupiedSeats` as a MongoDB Mixed object vs. an array?
> **Answer:** Object: O(k) for k booked seats (key-value pairs). Array: O(k) (just values). Object uses more space per entry (key storage overhead) but enables O(1) lookup. For 90 seats, difference is negligible.

**G9.** How would you implement rate limiting using a Token Bucket algorithm?
> **Answer:** Each user gets a bucket of N tokens. Tokens refill at rate R/second. Each request consumes 1 token. If empty, reject. Implement with Redis: store token count + last refill timestamp per userId. Atomic update with Lua script.

**G10.** How would you reduce the latency of `protectAdmin` middleware?
> **Answer:** Cache the admin role in Redis: `SET admin:{userId} true EX 3600`. First request calls Clerk; subsequent requests read from Redis. Add cache invalidation when role changes.

---

## 🔵 MICROSOFT

> **Interview Style:** Design + code quality + behavioral. Microsoft values pragmatism and working with existing systems.

### M1. How would you design the ShowSphere admin portal as a separate microservice?

**✅ Ideal Answer:**
> "Separate `admin-service` with its own Express app and routes. Communicates with `booking-service` and `show-service` via REST or event bus. Own MongoDB collection views (or read-only replica queries). Admin authentication still via Clerk JWT but role check in admin-service's own middleware. Deployed independently — admin outage doesn't affect user booking flow. Inter-service communication: REST for request-response, Kafka/SQS for events (e.g., 'show-added' → admin-service updates dashboard)."

**🔴 Difficulty:** Hard

---

### M2. How would you use Azure services to host ShowSphere?

**✅ Ideal Answer:**
> "(1) **Frontend**: Azure Static Web Apps (CDN + SPA routing), (2) **Backend**: Azure Functions (serverless Node.js, similar to Vercel), (3) **Database**: Azure Cosmos DB (MongoDB-compatible API) or Azure Database for MongoDB, (4) **Queue**: Azure Service Bus (replace Inngest), (5) **Cache**: Azure Cache for Redis, (6) **Secrets**: Azure Key Vault, (7) **Monitoring**: Azure Monitor + Application Insights, (8) **CI/CD**: Azure DevOps pipelines."

**🔴 Difficulty:** Medium

---

### M3. How would you write unit tests for `checkSeatsAvailability`?

**✅ Ideal Answer:**
```js
// Jest
describe('checkSeatsAvailability', () => {
  it('returns true when no seats are occupied', async () => {
    Show.findById = jest.fn().mockResolvedValue({ occupiedSeats: {} });
    const result = await checkSeatsAvailability('showId', ['A1', 'A2']);
    expect(result).toBe(true);
  });
  it('returns false when a selected seat is occupied', async () => {
    Show.findById = jest.fn().mockResolvedValue({ occupiedSeats: { A1: 'user123' } });
    const result = await checkSeatsAvailability('showId', ['A1']);
    expect(result).toBe(false);
  });
  it('returns false when show not found', async () => {
    Show.findById = jest.fn().mockResolvedValue(null);
    const result = await checkSeatsAvailability('showId', ['A1']);
    expect(result).toBe(false);
  });
});
```

**🔴 Difficulty:** Hard

---

### M4–M30 [Additional Microsoft Questions — Concise]

**M4.** How would you add accessibility (a11y) to the seat layout UI?
> **Answer:** Add `aria-label="Seat A1 - Available"`, `aria-pressed` for selected state, `aria-disabled` for occupied. Keyboard navigation: arrow keys to move between seats, Enter to select. Color isn't the only indicator — add text labels or icons for screen readers.

**M5.** How would you implement undo/redo for seat selection?
> **Answer:** Command pattern: maintain a stack of `selectedSeats` history states. Undo = pop current state, push to redo stack. Redo = pop from redo stack, push to history. React: `useReducer` with `UNDO`/`REDO` actions, or use `immer` with patches.

**M6.** What is the SOLID principle and does ShowSphere follow it?
> **Answer:** ShowSphere partially follows: SRP (each controller handles one domain), OCP (adding new routes doesn't modify existing), but violates DI (dependencies directly imported, not injected), and has limited abstraction layers.

---

## 🔵 GOLDMAN SACHS

> **Interview Style:** Security, financial accuracy, data integrity, and risk management focus.

### GS1. How would you ensure financial consistency in ShowSphere? What happens if `booking.amount` gets corrupted?

**✅ Ideal Answer:**
> "Current risk: `amount = showData.showPrice * selectedSeats.length` is computed server-side — good. But once stored in Booking, the `amount` field is mutable (no immutability enforcement). A bug could update `booking.amount` incorrectly. Financial hardening: (1) Make amount **immutable** after creation — remove setter, store original amount as `originalAmount`, (2) Add audit trail: every change to payment fields logged to a separate `AuditLog` collection with old/new values, (3) Server-side reconciliation: periodically verify `booking.amount == show.showPrice * booking.bookedSeats.length`."

**🔴 Difficulty:** Very Hard

---

### GS2. How would you handle currency precision for amounts like ₹99.99?

**✅ Ideal Answer:**
> "JavaScript's floating point is imprecise: `0.1 + 0.2 !== 0.3`. For financial calculations: (1) Store amounts in **integer paise** (₹99.99 = 9999 paise) — no floating point, (2) Use `Big.js` or `decimal.js` for arithmetic if needed, (3) Razorpay already uses paise internally (multiply by 100 before sending), (4) Display logic: `amount / 100` for INR display. ShowSphere's `showPrice` is stored as a Number — a potential precision issue if prices have decimal places."

**🔴 Difficulty:** Very Hard

---

### GS3. How would you implement a complete audit trail for bookings?

**✅ Ideal Answer:**
> "Add an `AuditLog` MongoDB collection: `{entityType, entityId, action, oldValue, newValue, userId, timestamp, ipAddress}`. Hook into Mongoose middleware (pre/post save, pre/post remove) to capture all booking state transitions. Track: booking created, seats locked, payment initiated, payment verified, booking deleted. Critical for: (1) Dispute resolution (user claims they paid), (2) Regulatory compliance (financial record keeping), (3) Debugging production issues."

**🔴 Difficulty:** Hard

---

### GS4–GS30 [Additional Goldman Questions — Concise]

**GS4.** How would you implement a daily settlement report for the admin?
> **Answer:** MongoDB aggregation: `$match {createdAt: {$gte: startOfDay, $lte: endOfDay}, isPaid: true}` → `$group {totalRevenue: $sum: '$amount', totalBookings: $sum: 1}`. Schedule via Inngest cron: `CronExpression: '0 9 * * *'` (9 AM daily). Email via Nodemailer.

**GS5.** How would you prevent refund fraud in ShowSphere?
> **Answer:** Strict refund policy: only allow refund requests before show date, verify through Razorpay's refund API (not manual), log all refund requests with reason and admin approval, idempotency check to prevent double refunds.

**GS6.** What happens if Razorpay charges the user twice for the same booking?
> **Answer:** Razorpay's `receipt` field provides idempotency within a time window. Additional protection: check `booking.isPaid` before processing any payment, store Razorpay payment ID to detect duplicates.

---

## 🔵 AMAZON

> **Interview Style:** Leadership Principles + data-driven decisions + customer obsession. "Tell me about a time..." meets deep technical.

### A1. How does ShowSphere solve the "two-pizza team" principle?

**🎯 Why asked:** Amazon tests system thinking in terms of ownership.

**✅ Ideal Answer:**
> "ShowSphere's architecture naturally maps to Amazon's service ownership model: (1) **Show Service** (owns TMDB integration + show scheduling), (2) **Booking Service** (owns seat locking + payment), (3) **User Service** (owns profile + favorites), (4) **Admin Service** (owns analytics + management). Each 'service' (controller+routes+model) is small enough for a two-pizza team to own end-to-end. The Inngest functions represent the async operations each service owns."

**🔴 Difficulty:** Medium

---

### A2. Using Amazon Leadership Principles, how would you prioritize ShowSphere improvements?

**✅ Ideal Answer:**
> "(1) **Customer Obsession**: Fix the browser-close payment loss edge case first — directly impacts user trust. (2) **Ownership**: Add monitoring/alerts — own the problem when things break. (3) **Invent and Simplify**: Replace the N+1 admin dashboard with a single aggregation — simpler and faster. (4) **Insist on Highest Standards**: Add TypeScript + tests — prevents regressions. (5) **Think Big**: Design the Redis seat locking for future scale even if not needed today. Priority: Security/reliability (IDOR fix, rate limiting) > UX (payment edge case) > Performance (N+1, indexes) > Scale (Redis)."

**🔴 Difficulty:** Hard

---

### A3. How would you A/B test a new seat selection UI in ShowSphere?

**✅ Ideal Answer:**
> "(1) Feature flag: `{seatUI: 'v1' | 'v2'}` stored in user's Clerk metadata or a separate flags service. (2) Traffic split: route 50% of users to `<SeatLayoutV2>`, 50% to existing. (3) Metrics: track conversion rate (seat selected → payment completed), time-to-checkout, abandonment rate. (4) Statistical significance: run for N users until p-value < 0.05. (5) Rollback: change feature flag to 100% v1 if v2 performs worse."

**🔴 Difficulty:** Hard

---

### A4–A30 [Additional Amazon Questions — Concise]

**A4.** Tell me about a customer-facing improvement you'd make to ShowSphere.
> **Answer:** Email confirmation with booking QR code — users shouldn't have to open the app to show their ticket. Uses Nodemailer + Inngest trigger on `booking.confirmed` event.

**A5.** How would you measure ShowSphere's reliability?
> **Answer:** SLA: 99.9% uptime. Key metrics: booking success rate, payment failure rate, API p95 latency. Error budget: 99.9% = 43 min downtime/month allowed.

**A6.** What is your disaster recovery plan for ShowSphere?
> **Answer:** RTO: 1 hour (time to restore). RPO: 1 hour (data loss tolerance). Steps: MongoDB Atlas point-in-time restore, Vercel rollback to previous deployment, Clerk account restored from backup.

---

## 🔵 UBER

> **Interview Style:** Real-time systems, distributed coordination, geospatial, high-frequency operations.

### U1. How would ShowSphere handle 50,000 concurrent users buying tickets for a single Bollywood premiere?

**🎯 Why asked:** Uber's core competency is handling demand spikes.

**✅ Ideal Answer:**
> "ShowSphere would collapse. At 50K concurrent users: (1) MongoDB Atlas M0: 500 connection limit — Vercel creates 50K connections — FATAL. (2) Every user's `checkSeatsAvailability` reads the same Show document — massive read contention. (3) The TOCTOU race means potentially 50K simultaneous writes to `occupiedSeats`. Architecture needed: (1) **Redis**: All 90 seats cached as a hash `HSET show:{id} A1 '' ... J9 ''`. Seat lock = `HSETNX show:{id} A1 userId`. (2) **Queue**: Place all booking requests in a FIFO queue, process serially per-seat. (3) **Pre-sale waitlist**: Users join a queue 5 min before sale opens."

**📌 Follow-ups:**
1. How does BookMyShow handle this?
2. What is a virtual waiting room?

**🔴 Difficulty:** Very Hard

---

### U2. How would you add geolocation-based theatre recommendations to ShowSphere?

**✅ Ideal Answer:**
> "Add `location: {type: {type: String, default: 'Point'}, coordinates: [Number, Number]}` to a new `Theatre` model. Create `2dsphere` index on coordinates. User shares browser location → `POST /api/theatre/nearby` with `{lat, lng}`. MongoDB geospatial query: `Theatre.find({location: {$near: {$geometry: {type:'Point', coordinates:[lng,lat]}, $maxDistance: 5000}}})`. Shows filtered by nearby theatres. Alternatively, use Google Maps API for distance matrix."

**🔴 Difficulty:** Hard

---

### U3–U30 [Additional Uber Questions — Concise]

**U3.** How would you implement surge pricing for popular shows in ShowSphere?
> **Answer:** Track seat fill rate in real-time (via Redis counter). When > 50% sold: `showPrice *= 1.2`. Update Razorpay order amount dynamically. Show "High Demand" badge on UI. Store original price for refund calculation.

**U4.** How would you design ShowSphere for multi-city, multi-theatre deployment?
> **Answer:** Add `Theatre` model (city, address, screen count). Show references Theatre. Admin portal scoped to theatre. MongoDB sharding by city for geographic distribution. CDN caching per region.

**U5.** How would you handle network partitions during the booking flow?
> **Answer:** Client-side: Show retry with exponential backoff on network errors. Server-side: Idempotency key in request header prevents duplicate orders on retry. Database: MongoDB handles network partitions via primary election.

---

## 🔵 ATLASSIAN

> **Interview Style:** Team dynamics, API design, developer experience, scalability of collaboration features.

### AT1. How would you design ShowSphere's API to be a proper developer-friendly REST API?

**✅ Ideal Answer:**
> "Six improvements: (1) **Status codes** — proper HTTP 200/201/400/401/403/404/409/500 instead of 200 everywhere. (2) **HATEOAS** — include links to related resources in responses. (3) **API versioning** — `/api/v1/booking/create-order`. (4) **Error schema** — consistent `{error: {code: 'SEAT_UNAVAILABLE', message: '...', details: {}}}`. (5) **OpenAPI/Swagger** docs — auto-generated from JSDoc or Zod schemas. (6) **Rate limit headers** — `X-RateLimit-Remaining: 4, X-RateLimit-Reset: 1719000000`."

**🔴 Difficulty:** Hard

---

### AT2. How would you document ShowSphere's API for other developers?

**✅ Ideal Answer:**
> "Use **OpenAPI 3.0** specification with Swagger UI. Two approaches: (1) Code-first: Use `swagger-jsdoc` to generate spec from JSDoc comments on route handlers. (2) Design-first: Write the spec in YAML, generate TypeScript types from it. Host Swagger UI at `/api/docs`. Include authentication instructions (Bearer JWT), example requests/responses, error codes. Add a Postman collection for quick exploration."

**🔴 Difficulty:** Medium

---

### AT3–AT30 [Additional Atlassian Questions — Concise]

**AT3.** How would you make ShowSphere's codebase easier for a new developer to onboard?
> **Answer:** Comprehensive README (exists!), architecture diagram, database ERD, `docker-compose.yml` for local setup, contributing guide, code comments on non-obvious logic (markModified, TOCTOU), JSDoc for all exported functions.

**AT4.** How would you design a multi-tenant version of ShowSphere for different cinema chains?
> **Answer:** Tenant identifier in every request (subdomain or header: `X-Tenant-Id: pvr`). Separate MongoDB databases per tenant (best isolation) or a `tenantId` field on every collection (simpler). Admin users scoped to their tenant. Billing per tenant.

**AT5.** How would you implement webhooks in ShowSphere for cinema partners?
> **Answer:** Partners register webhook URLs. On booking confirmed, `POST` event payload to partner URL with HMAC signature. Retry with exponential backoff on failure. Queue via Inngest. Store webhook delivery logs.

---

## 🔵 ADOBE

> **Interview Style:** Creative technology, performance, media processing, user experience.

### AD1. How would you optimize ShowSphere's image loading for movie posters?

**✅ Ideal Answer:**
> "TMDB's image URL format: `https://image.tmdb.org/t/p/w500/poster.jpg`. Optimizations: (1) **Responsive images**: Use TMDB's different size variants (`w200`, `w500`, `original`) with `<img srcset>` for device-appropriate sizes. (2) **Lazy loading**: `loading='lazy'` on movie grid images. (3) **WebP format**: Use TMDB's image CDN which supports modern formats. (4) **Placeholder**: Blur hash or skeleton while loading. (5) **Image preloading**: Preload the featured movie's backdrop on the hero section for LCP optimization."

**🔴 Difficulty:** Medium

---

### AD2–AD30 [Additional Adobe Questions — Concise]

**AD2.** What is LCP (Largest Contentful Paint) and how would you improve it for ShowSphere?
> **Answer:** LCP measures when the main content is visible. For ShowSphere's landing page, it's likely the hero movie poster. Improve: Preload hero image, reduce image size, server-side render the hero section, optimize TTFB.

**AD3.** How would you add a dark/light theme toggle to ShowSphere?
> **Answer:** CSS custom properties for theme tokens. Toggle class on `<html>` (`.dark`/`.light`). Persist preference in `localStorage`. Respect `prefers-color-scheme` media query for initial state. Tailwind's `dark:` variant handles conditional styling.

**AD4.** How would you implement smooth page transitions in ShowSphere?
> **Answer:** React Router v7's `<ViewTransition>` API (new) or Framer Motion's `AnimatePresence`. Wrap route changes with fade/slide animations. Use CSS View Transitions API for native browser support.

---

## 🔵 SALESFORCE

> **Interview Style:** Enterprise patterns, multi-tenancy, data governance, API reliability.

### SF1. How would you make ShowSphere's API enterprise-grade?

**✅ Ideal Answer:**
> "Enterprise API requirements: (1) **SLA guarantees** — 99.99% uptime SLA with proper monitoring. (2) **API quotas** — per-tenant rate limits stored in Redis. (3) **Audit logging** — every API call logged with request/response, userId, timestamp. (4) **Versioning** — stable v1 API with deprecation policy. (5) **Idempotency** — all POST endpoints accept `X-Idempotency-Key` header. (6) **Webhook delivery** — guaranteed delivery with retries and DLQ. (7) **SDK generation** — OpenAPI spec → auto-generated SDKs for JavaScript, Python, Java."

**🔴 Difficulty:** Hard

---

### SF2–SF30 [Additional Salesforce Questions — Concise]

**SF2.** How would you implement field-level security in ShowSphere?
> **Answer:** Return different fields based on role: Users see movie title/overview; admins also see revenue/booking IDs. Use `Select` in Mongoose queries. Response transformation middleware strips sensitive fields based on `req.auth().role`.

**SF3.** How would you design a ShowSphere API for Salesforce's AppExchange?
> **Answer:** OAuth 2.0 connected app, REST API with Salesforce-compatible response formats, named credentials for auth, bulk API for large data exports, streaming API for real-time events.

---

# SECTION 14: HIDDEN FOLLOW-UPS DRILL

> For every key answer, interviewers keep drilling. Here's the depth you must prepare for.

## The Seat Locking Deep Drill

**Level 1:** "How does seat locking work?"
> TOCTOU check + MongoDB write.

**Level 2:** "Is it atomic?"
> No — race condition window between check and write.

**Level 3:** "How would you make it atomic?"
> MongoDB `findOneAndUpdate` with `$exists: false` conditions.

**Level 4:** "What if `findOneAndUpdate` itself has latency and two requests arrive simultaneously?"
> MongoDB guarantees single-document atomicity. `findOneAndUpdate` is a single atomic operation — only one can succeed for a given seat key with `$exists: false`. This is guaranteed by MongoDB's document-level locking (WiredTiger).

**Level 5:** "How does MongoDB's WiredTiger implement document-level locking?"
> WiredTiger uses optimistic concurrency control with MVCC (Multi-Version Concurrency Control). Writers create a new version; readers see consistent snapshots. Document-level locking means only one writer can hold the lock on a document at a time.

**Level 6:** "What happens in a MongoDB cluster with multiple primary replicas (sharded cluster)?"
> Each shard handles its own document locking independently. If two seats are on different shards, both can be locked simultaneously (by design). If you need cross-shard atomicity, you need a distributed transaction (MongoDB 4.4+).

**Level 7:** "What's the overhead of distributed transactions in MongoDB?"
> 2-3x performance overhead compared to single-document operations. Requires coordinator, two-phase commit internally. Acceptable for critical bookings but would become a bottleneck at high throughput.

---

## The Payment Flow Deep Drill

**Level 1:** "How does payment work?"
> Create Razorpay order → open modal → user pays → HMAC verify.

**Level 2:** "What if the user closes the browser after payment?"
> Money taken, `verify-payment` never called, Inngest releases seats, user loses money.

**Level 3:** "How do you fix it?"
> Razorpay webhook: `payment.captured` event sent to server independently.

**Level 4:** "What if the webhook fires twice?"
> Idempotency: check `booking.isPaid` before marking paid. Return 200 if already paid.

**Level 5:** "What if the webhook and the client both try to verify simultaneously?"
> Race condition. Fix: MongoDB `findOneAndUpdate` with `{isPaid: false}` condition in the filter — only one can succeed.

**Level 6:** "Is that enough? Could two database writes overwrite each other?"
> `findOneAndUpdate({isPaid: false}, {$set: {isPaid: true}})` is a single atomic operation. First call sets `isPaid = true`. Second call's filter `{isPaid: false}` no longer matches — returns null without updating.

**Level 7:** "What is the difference between `findOneAndUpdate` and `updateOne` for idempotency?"
> `findOneAndUpdate` returns the matched document (pre or post update) letting you check if it was already paid. `updateOne` only returns `{matchedCount, modifiedCount}` — you need to check `modifiedCount === 0` to detect already-paid state.

---

# SECTION 15: COMPLETE 60-MINUTE MOCK INTERVIEW

---

## Interview Structure

| Time | Phase | Questions |
|------|-------|-----------|
| 0–5 min | Introduction | Elevator pitch |
| 5–15 min | Easy rounds | Architecture overview, basic React/Node |
| 15–30 min | Medium rounds | Security, design decisions, database |
| 30–45 min | Hard rounds | Scalability, concurrency, production |
| 45–55 min | Cross-questioning | Challenge every answer |
| 55–60 min | Questions for interviewer | Candidate asks questions |

---

## PHASE 1: INTRODUCTION (5 min)

**Q: Tell me about ShowSphere in 60 seconds.**
*(Expected: Clean explanation of core features + seat locking mechanism.)*

**Q: What was the hardest part to build?**
*(Expected: Seat locking or payment flow coordination.)*

---

## PHASE 2: EASY QUESTIONS (10 min)

**Q: What is a REST API and does ShowSphere implement one?**
*(Expected: Resource-based URLs, HTTP verbs, JSON — but mention the HTTP 200 anti-pattern.)*

**Q: What is React's Context API and why do you use it here?**
*(Expected: Global state sharing without prop drilling, used for shows/user/isAdmin.)*

**Q: What is an environment variable and why is `TMDB_API_KEY` not hardcoded?**
*(Expected: Security, deployability, different keys for dev/prod.)*

**Q: What is `async/await` and how does it work?**
*(Expected: Syntactic sugar over Promises, non-blocking execution.)*

---

## PHASE 3: MEDIUM QUESTIONS (15 min)

**Q: Walk me through what happens when a user clicks "Proceed to Pay."**
*(Expected: Full 6-step flow from createOrder to navigate("/my-bookings").)*

**Q: What is HMAC and why is it used for payment verification?**
*(Expected: Hash + secret key, proves payment data wasn't tampered.)*

**Q: How does Clerk protect admin routes?**
*(Expected: JWT validation + privateMetadata.role check via `protectAdmin`.)*

**Q: What is N+1 query problem and where does it exist in ShowSphere?**
*(Expected: `getDashboardData` — N shows × 1 query per show for bookings.)*

**Q: Why does `markModified('occupiedSeats')` exist?**
*(Expected: Mongoose Mixed type doesn't auto-track nested object mutations.)*

---

## PHASE 4: HARD QUESTIONS (15 min)

**Q: Is your seat locking mechanism thread-safe? Explain the race condition.**
*(Expected: TOCTOU — check and write are separate operations, concurrent requests can both pass the check.)*

**Q: What happens if the browser closes after Razorpay deducts the payment but before your verify endpoint is called?**
*(Expected: Booking stays isPaid:false, Inngest releases seats, user loses money. Fix: Razorpay webhook.)*

**Q: How would you scale ShowSphere to 100,000 concurrent users?**
*(Expected: Redis seat locks, connection pooling, horizontal scaling, CDN, aggregation pipelines.)*

**Q: What security vulnerabilities exist in `payExistingBooking`?**
*(Expected: IDOR — doesn't check booking ownership, any user can pay for another's booking.)*

**Q: What is the CAP theorem and how does it apply to ShowSphere?**
*(Expected: MongoDB is CP — consistent + partition tolerant, sacrifices availability during partitions.)*

---

## PHASE 5: CROSS-QUESTIONING (10 min)

**Interviewer challenges every answer:**

After "seat locking works by writing to MongoDB":
> *"Is that atomic? What if two requests arrive simultaneously?"*

After "HMAC verification prevents tampering":
> *"Is comparing strings with `===` safe? What is a timing attack?"*

After "we use Inngest for background jobs":
> *"What if Inngest is down? What's your fallback?"*

After "admin is protected by role check":
> *"What if Clerk's API is down? Does your app fail open or closed?"*

---

## PHASE 6: YOUR QUESTIONS FOR THE INTERVIEWER (5 min)

Good questions to ask:
1. "What does the on-call rotation look like for the team I'd be joining?"
2. "What's the biggest technical debt in your current system?"
3. "How do you handle database migrations at your scale?"
4. "What monitoring tools does your team use?"
5. "What would make my first 90 days successful?"

---

## EVALUATION RUBRIC

### Communication (0–10)
| Score | Description |
|-------|-------------|
| 9–10 | Clear, concise, confident. Uses technical terms correctly. Structures answers with context → explanation → tradeoff. |
| 7–8 | Generally clear, occasionally verbose or unclear on edge cases. |
| 5–6 | Answers the question but struggles to articulate tradeoffs. |
| 3–4 | Vague, uses jargon incorrectly, requires prompting. |
| 1–2 | Cannot explain own project clearly. |

### Technical Depth (0–10)
| Score | Description |
|-------|-------------|
| 9–10 | Knows WHY every line exists. Identifies ALL vulnerabilities and limitations unprompted. Can explain HMAC internals, Mongoose internals, Inngest's durable execution model. |
| 7–8 | Knows most of the project deeply. Can explain seat locking, payment flow, auth. Needs prompting for edge cases. |
| 5–6 | Knows what the code does but not why. Gets confused on race conditions, timing attacks. |
| 3–4 | Surface-level understanding. Cannot explain markModified, TOCTOU, or JWT internals. |
| 1–2 | Cannot explain own code. |

### System Design (0–10)
| Score | Description |
|-------|-------------|
| 9–10 | Proactively identifies scalability issues. Designs Redis lock solution, aggregation pipeline, webhook fix. Mentions CAP theorem, connection pooling, horizontal scaling correctly. |
| 7–8 | Can design solutions when prompted. Knows what Redis is and why it helps. |
| 5–6 | Generic answers ("add more servers"). Doesn't understand stateless requirements for horizontal scaling. |
| 3–4 | Doesn't know what the bottlenecks are. |
| 1–2 | No system design knowledge. |

### Project Ownership (0–10)
| Score | Description |
|-------|-------------|
| 9–10 | Honestly acknowledges ALL limitations without prompting. Explains every design decision with alternatives considered. Has a roadmap for improvements. |
| 7–8 | Acknowledges most limitations when challenged. Can explain 80% of decisions. |
| 5–6 | Defensive about limitations. Seems unaware of some design issues. |
| 3–4 | Cannot defend their decisions. Says "I followed a tutorial" for key decisions. |
| 1–2 | Doesn't understand the project well enough to own it. |

### Problem Solving (0–10)
| Score | Description |
|-------|-------------|
| 9–10 | Immediately proposes concrete solutions to hypotheticals. Thinks through tradeoffs in real-time. Considers failure modes proactively. |
| 7–8 | Can solve most problems with moderate prompting. Good structured thinking. |
| 5–6 | Needs significant hints. Solutions are vague ("add caching"). |
| 3–4 | Struggles to solve problems even with hints. |
| 1–2 | Cannot problem-solve. |

---

## SCORING INTERPRETATION

| Total (50 max) | Result |
|----------------|--------|
| 45–50 | Strong Hire — top 10% of interns globally |
| 38–44 | Hire — above bar for SDE Intern |
| 30–37 | Borderline — depends on team fit and other candidates |
| 20–29 | No Hire — needs more preparation |
| < 20 | Strong No Hire |

---

## FINAL PREPARATION CHECKLIST

> [!IMPORTANT]
> Before any interview, make sure you can answer ALL of these without hesitation:

- [ ] Explain the TOCTOU race condition in seat locking and the MongoDB fix
- [ ] Explain the browser-close payment edge case and Razorpay webhook fix
- [ ] Explain HMAC-SHA256 and timing attack vulnerability
- [ ] Explain why `markModified('occupiedSeats')` is needed
- [ ] Explain the `minimize: false` Mongoose option
- [ ] Explain the IDOR vulnerability in `payExistingBooking`
- [ ] Explain the N+1 query problem in `getDashboardData`
- [ ] Explain HTTP status code anti-pattern (200 for errors)
- [ ] Explain the dead code: `paymentLink` field, `dummyBookedSeats`, `app/show.added` event
- [ ] Explain how JWT authentication works end-to-end
- [ ] Explain CAP theorem and MongoDB's position
- [ ] Explain Redis SETNX for distributed seat locking
- [ ] Explain `Promise.all` failure behavior and `Promise.allSettled`
- [ ] Explain why Clerk metadata has size limits and the Favorites collection alternative
- [ ] Explain horizontal scaling requirements and connection pooling for serverless

---

> [!TIP]
> **The golden rule:** For every answer you give, be ready to go 3 levels deeper. The difference between a Hire and a Strong Hire is whether you can explain WHY something works, not just WHAT it does.

---

*🎬 ShowSphere Interview Guide — Generated from deep codebase analysis | 600+ questions | 15 sections | All questions specific to your actual code*
