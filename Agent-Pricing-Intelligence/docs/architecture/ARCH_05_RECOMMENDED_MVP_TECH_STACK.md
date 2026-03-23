# **ARCHITECTURE**

## **Recommended MVP Tech Stack**

### **Purpose**

This document defines the recommended technology stack for building the MVP of Agent Pricing Intelligence.

Its purpose is to ensure that the selected stack:

* supports a modular monolith architecture

* is suitable for stateful workflow orchestration

* is friendly to structured domain modeling

* supports strong validation and auditability

* is efficient for a solo founder or small early team

* can evolve into a more sophisticated platform later without unnecessary rewrites

This document is focused on the MVP, not the final long-term enterprise architecture.

---

### **Tech Stack Selection Principles**

The stack should be chosen according to the following principles.

#### **1\. Type safety matters**

This product depends on structured state, domain entities, and workflow correctness. Strong typing reduces errors.

#### **2\. Validation must be first-class**

Because the system depends on approved state transitions and structured inputs, runtime validation is essential.

#### **3\. Simplicity beats theoretical perfection**

The MVP should be easy to build, debug, and extend.

#### **4\. Auditable workflow support is more important than flashy infrastructure**

This is not a social app or content app. It is a stateful decision-support system.

#### **5\. LLM integration should be cleanly isolated**

The product should not be architected around prompting. Prompting is a downstream capability, not the backbone.

---

## **Recommended MVP Stack Overview**

### **Frontend**

* **Next.js**

* **React**

* **TypeScript**

* **Tailwind CSS**

* Optional: **shadcn/ui** for component primitives

### **Backend**

* **Next.js server routes** for earliest MVP, or

* **Node.js \+ TypeScript** within the same repo if you want clearer separation

### **Validation and Schemas**

* **Zod**

### **Database**

* **PostgreSQL**

### **ORM / Database Access**

* **Prisma**

### **Authentication**

* **Clerk** or **NextAuth/Auth.js**

* For simplest controlled MVP, either is acceptable

### **File / Export Storage**

* **Supabase Storage** or **AWS S3**

* For MVP, Supabase Storage is simpler

### **LLM Integration**

* OpenAI API through a dedicated `llm` module

### **Testing**

* **Vitest** for unit and module testing

* Optional: **Playwright** later for end-to-end tests

### **Forms**

* **React Hook Form** with Zod resolvers

### **State Management**

* Local component state \+ server-driven state initially

* Optional lightweight client store only if needed, such as Zustand

### **Logging / Observability**

* application logs \+ audit event tables first

* optional structured logging library later

### **Package Manager**

* **pnpm**

---

## **Recommended Frontend Stack**

### **Next.js**

#### **Why**

Next.js is a strong fit because it gives you:

* React-based UI

* server-side routes if needed

* one-repo development simplicity

* straightforward deployment paths

* flexibility to keep the MVP as a modular monolith

#### **Role in the system**

Use Next.js for:

* agent-facing session UI

* subject property intake forms

* comp review screens

* recommendation review screens

* seller-output preview screens

#### **Recommendation**

Use the App Router if you are comfortable with it.  
 If not, do not overcomplicate the MVP. Use the version you can implement confidently.

---

### **React \+ TypeScript**

#### **Why**

This product needs:

* structured component contracts

* safe props

* predictable UI composition

* shared types with backend/domain logic where appropriate

TypeScript is strongly recommended because the product logic is stateful and domain-heavy.

---

### **Tailwind CSS**

#### **Why**

Tailwind is fast for MVP UI building and makes it easier to create clean workflow screens without spending too much time on styling systems.

#### **Use it for**

* layout

* form spacing

* approval banners

* state indicators

* confidence highlighting

* review panels

---

### **shadcn/ui (Optional but recommended)**

#### **Why**

It provides a good set of composable UI components without locking you into a heavy design system too early.

Useful for:

* form inputs

* dialogs

* tables

* cards

* badges

* tabs

* dropdown actions

This is a good speed/quality compromise.

---

## **Recommended Backend Stack**

### **Option A — Next.js full-stack MVP**

Use Next.js as both frontend and application backend for the first version.

#### **Why**

This is best if you want:

* one codebase

* fast setup

* minimal deployment overhead

* faster end-to-end iteration

#### **Good fit for MVP if**

* you are building solo

* the orchestration logic is still manageable

* you keep module boundaries strong inside the repo

---

### **Option B — Separate Node application inside same repo**

Use a dedicated backend app or server package if you want clearer separation early.

#### **Why**

This is best if you want:

* stronger backend architecture discipline

* clearer application/service layering

* easier future extraction

#### **Tradeoff**

Slightly more setup and coordination overhead.

---

### **Recommendation**

For your MVP, I recommend:

**Next.js \+ strong internal module boundaries**

This keeps development speed high while preserving the architecture we’ve defined.

---

## **Recommended Database**

### **PostgreSQL**

#### **Why**

Postgres is a strong fit because the system needs:

* relational data

* versioned records

* audit logs

* structured entities

* reliable transactions

* future analytics support

This is much better than a document database for this product.

#### **Good fit for storing**

* sessions

* subject properties

* comparable properties

* recommendation versions

* confidence versions

* review records

* audit events

* output artifacts

---

## **Recommended ORM / Data Access**

### **Prisma**

#### **Why**

Prisma gives you:

* good TypeScript integration

* clear schema definitions

* migration tooling

* productive developer experience

* readable database access

#### **Use it for**

* entity persistence

* recommendation version storage

* event storage

* relationships between domain models

#### **Important note**

Do not put business logic inside Prisma calls.  
 Keep Prisma in the persistence layer only.

---

## **Recommended Validation Layer**

### **Zod**

#### **Why**

Zod is a very strong fit for this product because it supports:

* runtime validation

* TypeScript inference

* input contracts

* API request validation

* domain schema portability

This is especially important for:

* subject property inputs

* comparable normalization

* output payload validation

* LLM prompt payload contracts

#### **Recommendation**

Use Zod as the canonical validation layer wherever practical.

---

## **Recommended Auth**

### **Clerk or Auth.js / NextAuth**

#### **MVP requirement**

You likely only need basic authenticated agent access at first.

#### **Clerk**

Pros:

* fast setup

* polished auth flows

* easier for solo founder speed

Cons:

* extra dependency on third-party auth product

#### **Auth.js / NextAuth**

Pros:

* flexible

* ecosystem-friendly

* good if you want closer control

Cons:

* sometimes a bit more setup friction

### **Recommendation**

For fast MVP, choose the one you will implement fastest.  
 If speed is the main concern, Clerk is often easier.

---

## **Recommended Storage**

### **Supabase Storage or S3**

You may need storage for:

* exported reports

* generated PDFs later

* uploaded comp sheets or input docs later

### **Recommendation**

For MVP simplicity:

* use **Supabase Storage** if you want easy setup

* use **S3** if you already prefer AWS patterns

If export files are not needed immediately, do not overbuild this yet.

---

## **Recommended LLM Integration**

### **Dedicated LLM module**

The product should call the LLM only through a dedicated module.

#### **Responsibilities**

* build prompt payloads

* apply prompt versioning

* call model provider

* return raw output

* run validation against output policy

#### **Recommendation**

Do not call the LLM directly from:

* UI components

* pricing engine

* confidence engine

* ad hoc utility files

Keep all LLM behavior in a controlled `llm` module.

---

## **Recommended Testing Stack**

### **Vitest**

#### **Why**

Vitest is fast, TypeScript-friendly, and a good fit for modular unit testing.

#### **Use it for**

* subject validation tests

* comp scoring tests

* pricing engine tests

* confidence engine tests

* review workflow tests

* output validation tests

---

### **Playwright (Later)**

#### **Why**

Useful for end-to-end workflow testing once the UI matures.

#### **Use later for**

* complete pricing session flow

* review and override flow

* seller output approval flow

Not required on day one.

---

## **Recommended Form Stack**

### **React Hook Form \+ Zod Resolver**

#### **Why**

The subject property intake and review workflows are form-heavy.

This stack gives:

* efficient forms

* validation integration

* good TypeScript support

* reduced boilerplate

Use it for:

* subject property intake

* comp manual entry

* override forms

* review approval forms

---

## **Recommended State Management**

### **MVP recommendation**

Start with:

* server state in the backend/database

* local component state where needed

* no heavy global client state unless clearly necessary

This product is workflow-state-heavy, but most important truth should live on the server.

### **Optional**

If local UI complexity grows, use:

* **Zustand** for lightweight client state

Avoid starting with Redux unless you truly need it.

---

## **Recommended Logging and Audit Strategy**

For MVP, separate:

### **Application logging**

For debugging runtime issues.

### **Audit events**

For reconstructing business workflow actions.

These are not the same thing.

Audit event examples:

* session created

* comp set approved

* recommendation generated

* override applied

* seller output approved

This should be stored in the database as structured records.

---

## **Recommended Monorepo / Project Shape**

For MVP, keep one repo with:

agent-pricing-intelligence/  
 docs/  
 src/  
 tests/

If needed later, you can evolve to:

apps/  
packages/

But do not start there unless you already know you need it.

---

## **Recommended Environment Configuration**

Create environment variables for:

* database connection

* auth provider keys

* LLM provider keys

* storage provider config

* app URL

* logging mode

Use:

* `.env.local` for local dev

* `.env.example` for shared reference

Never hardcode provider secrets.

---

## **Recommended Deployment Path**

For MVP, choose the deployment path with the least friction.

### **Good options**

* **Vercel** for Next.js app hosting

* **Supabase** or managed Postgres provider for database

* optional storage provider as needed

This gives a fast path to a working private MVP.

---

## **Suggested MVP Stack Summary**

### **Recommended default stack**

* Next.js

* React

* TypeScript

* Tailwind CSS

* shadcn/ui

* PostgreSQL

* Prisma

* Zod

* React Hook Form

* OpenAI API via dedicated LLM module

* Vitest

* pnpm

* Vercel

* Supabase/Postgres

This is a very strong stack for your product.

---

## **Why This Stack Fits This Product**

This product is:

* structured

* stateful

* workflow-heavy

* trust-sensitive

* validation-heavy

* explanation-enabled

The recommended stack supports that by giving you:

* strong types

* strong validation

* reliable relational storage

* clean full-stack development

* controlled LLM usage

* a fast path to MVP

---

## **What to Avoid for MVP**

Do not start with:

* microservices

* event buses

* distributed workflow engines

* vector databases as core infrastructure

* overly complex multi-model orchestration

* document databases as primary source of truth

* frontend-heavy business logic

These will slow you down before the product proves itself.

---

## **Suggested Initial Build Sequence from This Stack**

1. initialize Next.js \+ TypeScript project

2. add Tailwind and component primitives

3. add Prisma \+ Postgres

4. add Zod and domain schemas

5. implement session \+ subject modules

6. implement comparable module

7. implement pricing module

8. implement confidence module

9. implement review and output modules

10. add LLM module last for narrative generation

This order matters because the system must establish structured truth before it starts generating language.

---

## **Summary**

The MVP should be built on a stack that favors:

* speed

* correctness

* auditability

* schema discipline

* modular clarity

The recommended stack is deliberately practical and strong enough to support the product’s core needs without introducing unnecessary infrastructure complexity.

