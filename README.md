# BrowserKit — All-in-One Browser Utility & Productivity Suite

[![Laravel](https://img.shields.io/badge/Laravel-11.x-FF2D20?logo=laravel&logoColor=white)](https://laravel.com/)
[![Next.js](<https://img.shields.io/badge/Next.js-16%2B_(SSR)-000000?logo=next.js&logoColor=white>)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-4.x-38B2AC?logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![JWT](https://img.shields.io/badge/Auth-JWT-111827?logo=jsonwebtokens&logoColor=white)](https://jwt.io/)
[![Agent Skills](https://img.shields.io/badge/Directory-Agent_Skills-4285F4)](#key-features)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**BrowserKit** is a full-stack, server-rendered productivity platform built with **Next.js (SSR)**, **Laravel**, and **JWT Authentication** that brings everyday digital utilities—image conversion, cropping, compression, image-to-PDF, code formatting, and a curated list of Agent Skills—into one fast, clutter-free workspace.

> **Repository Link:** `https://github.com/shakib3164/BrowserKit`

---

## Table of Contents

- [Project Overview](#project-overview)
- [Team Members & Roles](#team-members--roles)
- [Tech Stack & Rendering Method](#tech-stack--rendering-method)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [CRUD Operations](#crud-operations)
- [Approximate API Endpoints Reference](#approximate-api-endpoints-reference)
- [UI Design (Mock UI)](#ui-design-mock-ui)
- [Project Milestones](#project-milestones)

---

## Project Overview

- **Project Title:** BrowserKit
- **Project Category:** **Productivity Systems**
- **Objective:** Developers, students, and everyday power users constantly jump across dozens of ad-heavy, single-purpose websites just to compress an image, merge photos into a PDF, format JSON/code, or find and manage reusable agent skills. **BrowserKit** eliminates tab clutter and repetitive workflows by unifying essential browser-based utilities and a browsable list of reusable agent skills in one clean, fast, and personalized workspace where users can save presets, snippets, and skills.
- **Target Audience:** Software developers, computer science & university students, designers, content creators, and tech enthusiasts who need reliable daily utilities in one place.

---

## Team Members & Roles

| Roll Number    | Name                 | GitHub                                        | Role                    | Core Responsibilities                                                                                                                                                       |
| :------------- | :------------------- | :-------------------------------------------- | :---------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `724105101111` | `Nazmus Shakib`      | [`shakib3164`](https://github.com/shakib3164) | **Lead**                | Manage GitHub issues, PRs, and milestones; organize daily scrum check-ins; oversee architecture and assist across both Next.js frontend and Laravel backend.                |
| `724105101119` | `Shafayat Bin Islam` | [`riann121`](https://github.com/riann121)     | **Back-end Developer**  | Set up Laravel project and relational database; build RESTful API endpoints, server-side validation, JWT authentication & middleware, and backend deployment.               |
| `724105101122` | `Rohan Rahim`        | [`rohan9932`](https://github.com/rohan9932)   | **Front-end Developer** | Build responsive SSR pages and interactive browser tools in Next.js & Tailwind CSS; implement JWT authentication client/SSR flows; integrate frontend UI with Laravel APIs. |

---

## Tech Stack & Rendering Method

- **Backend:** [Laravel](https://laravel.com/) (RESTful API, Eloquent ORM, Request Validation, Job/Rate Limiting)
- **Frontend:** [Next.js](https://nextjs.org/) (App Router, React, Tailwind CSS)
- **Rendering Method:** **Server-Side Rendering (SSR)** — Tool directory pages, shared snippets, public agent skills, and user dashboards are server-rendered via Next.js Server Components for fast initial loads, clean metadata, and SEO, while media/utility canvases hydrate interactively on the client.
- **Authentication:** **JWT (JSON Web Tokens)** — Issued and verified by the Laravel backend and carried via `httpOnly` cookies / `Authorization: Bearer <JWT>` headers for SSR and API requests.
- **Database:** MySQL / PostgreSQL (managed via Laravel Migrations & Eloquent)

---

## Key Features

- **Media & Document Studio (Browser-Based Utilities):**
  - **Image Converter:** Convert between PNG, JPG, WebP, and AVIF formats.
  - **Image Cropper:** Aspect-ratio presets, custom bounding box cropping, and rotation.
  - **Image Compressor:** Adjustable quality slider with instant before/after file-size comparison.
  - **Image to PDF:** Reorder multiple images, configure page margins/orientation, and export a single PDF.
- **Developer Toolkit:**
  - **Code Formatting & Validation Tools:** Beautify, minify, and validate JSON, HTML, CSS, JavaScript, and SQL with saveable snippets.
- **Exclusive Feature — Agent Skills List:**
  - Browse, search, and filter a structured list of reusable **Agent Skills** (`SKILL.md` instructions, markdown templates, and workflows for coding agents) by category or tag.
  - Create, organize, copy, and share custom Agent Skills (public or private) in one centralized library.
- **User Authentication (JWT):**
  - Email/Password login and registration, plus OAuth SSO (GitHub / Google).
  - SSR route protection in Next.js and stateless JWT verification in Laravel middleware.
- **Personalized Workspace:**
  - Pin favorite tools, save reusable tool presets (e.g., default compression ratio or PDF layout), and maintain personal history across devices.

---

## System Architecture

```text
[User Browser (Next.js SSR Pages + Interactive Tool Canvases)]
        │
        ▼  (HTTPS + Authorization: Bearer <JWT> / httpOnly Cookie)
[Laravel REST API Backend (/api/v1/*)]
        ├─► JWT Auth Controller (/api/v1/auth/* — Register, Login, Refresh, Logout)
        ├─► JWT Auth Middleware (Verifies Signed JWT Signature & Claims)
        ├─► CRUD Controllers (Skills, Presets, Snippets, Favorites)
        └─► Eloquent ORM ──► Relational Database (MySQL / PostgreSQL)
```

---

## CRUD Operations

| Resource                    | Create                                                                                       | Read                                                                                                                     | Update                                                                               | Delete                              |
| --------------------------- | -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ----------------------------------- |
| **Agent Skills**            | Create a new custom agent skill (`title`, `category`, `tags`, `instructions`, `visibility`). | Browse public community skills, search/filter by category or tag, view a skill's details, or view personal saved skills. | Edit skill title, category, tags, instructions, or toggle public/private visibility. | Delete user-owned agent skills.     |
| **Tool Presets**            | Save custom tool configurations (e.g., "Blog WebP 80%", "A4 Portrait PDF").                  | List saved presets per tool and auto-load them inside the tool interface.                                                | Modify preset parameters or rename a preset.                                         | Delete unused presets.              |
| **Formatted Code Snippets** | Save a formatted code output (`language`, `title`, `content`) for later reference.           | View personal snippet library or open public read-only snippet links.                                                    | Edit snippet title, language, or formatted content.                                  | Permanently delete saved snippets.  |
| **Pinned / Favorite Tools** | Pin a utility to the user's quick-access dashboard.                                          | Fetch the user's ordered list of pinned tools on SSR load.                                                               | Reorder pinned tools or organize them into custom workspace groups.                  | Unpin/remove a tool from favorites. |

---

## Approximate API Endpoints Reference

All backend routes are served by **Laravel** under `/api/v1` and protected via JWT authentication middleware where required.

| Endpoint                            | Method   | Auth Required | Responsibility                                                                                     |
| ----------------------------------- | -------- | ------------- | -------------------------------------------------------------------------------------------------- |
| `/api/v1/auth/register`             | `POST`   | No            | Registers a new user account and returns a signed JWT.                                             |
| `/api/v1/auth/login`                | `POST`   | No            | Authenticates user credentials and issues a signed JWT access token.                               |
| `/api/v1/auth/refresh`              | `POST`   | Yes           | Refreshes an active JWT before expiration.                                                         |
| `/api/v1/auth/logout`               | `POST`   | Yes           | Invalidates the current JWT and clears the auth session.                                           |
| `/api/v1/auth/me`                   | `GET`    | Yes           | Returns the authenticated user's profile for SSR and client session hydration.                     |
| `/api/v1/tools`                     | `GET`    | No            | Returns the catalog of available BrowserKit utilities, categories, and metadata for SSR rendering. |
| `/api/v1/user/favorites`            | `GET`    | Yes           | Returns the authenticated user's pinned/favorite tools.                                            |
| `/api/v1/user/favorites`            | `POST`   | Yes           | Pins a tool to the user's workspace.                                                               |
| `/api/v1/user/favorites`            | `PUT`    | Yes           | Reorders pinned tools or updates custom workspace groups.                                          |
| `/api/v1/user/favorites/{toolSlug}` | `DELETE` | Yes           | Removes a tool from the user's pinned favorites.                                                   |
| `/api/v1/presets`                   | `GET`    | Yes           | Lists saved tool presets (filterable via `?tool=image-compressor`).                                |
| `/api/v1/presets`                   | `POST`   | Yes           | Creates a new custom preset configuration.                                                         |
| `/api/v1/presets/{id}`              | `PUT`    | Yes (Owner)   | Updates an existing preset's settings or name.                                                     |
| `/api/v1/presets/{id}`              | `DELETE` | Yes (Owner)   | Deletes a saved preset.                                                                            |
| `/api/v1/snippets`                  | `GET`    | Yes           | Lists the authenticated user's saved code snippets.                                                |
| `/api/v1/snippets/{slug}`           | `GET`    | Optional      | Fetches a single snippet by slug (public read-only link or owner access).                          |
| `/api/v1/snippets`                  | `POST`   | Yes           | Saves a formatted code snippet to the database.                                                    |
| `/api/v1/snippets/{id}`             | `PUT`    | Yes (Owner)   | Updates snippet content, language, or title.                                                       |
| `/api/v1/snippets/{id}`             | `DELETE` | Yes (Owner)   | Deletes a saved code snippet.                                                                      |
| `/api/v1/skills`                    | `GET`    | Optional      | Lists public community Agent Skills and (if logged in) the user's private skills.                  |
| `/api/v1/skills/{id}`               | `GET`    | Optional      | Retrieves a single public Agent Skill or a private skill owned by the user.                        |
| `/api/v1/skills`                    | `POST`   | Yes           | Creates a new Agent Skill record.                                                                  |
| `/api/v1/skills/{id}`               | `PUT`    | Yes (Owner)   | Updates an Agent Skill's title, category, tags, instructions, or visibility.                       |
| `/api/v1/skills/{id}`               | `DELETE` | Yes (Owner)   | Deletes an Agent Skill owned by the user.                                                          |

---

## UI Design (Mock UI)

> **Mock UI Prototype Link:** [BrowserKit Figma Design](https://www.figma.com/design/QJquX2kw3CZ7tYieVoHaIa/BrowserKit?node-id=0-1&t=67hIslKo0b2vyCdo-1)
> **Planned Screens:**
>
> - Landing Page & SSR Tool Directory (Search + Category Filters)
> - Interactive Tool Workspace (Image Converter / Compressor / Cropper / PDF Builder)
> - Code Formatter & Snippet Library
> - Agent Skills List & Skill Editor
> - Authentication Pages (JWT Sign In / Sign Up)

---

## Project Milestones

### Milestone 1: Foundation, Architecture & Authentication

- Initialize the **Laravel** backend repository/project, database schema, and migrations.
- Initialize the **Next.js (SSR)** frontend with Tailwind CSS and core layout shell (Navbar, Sidebar, Tool Directory).
- Implement **JWT Authentication** in Laravel (register, login, refresh, logout, and JWT auth middleware) and wire up Next.js SSR route protection and auth flows.
- Finalize Mock UI wireframes and establish the core `/api/v1/tools` and `/api/v1/user/favorites` endpoints.

### Milestone 2: Core Browser Utilities & Full CRUD Implementation

- Build and integrate the **Media & Document Studio** tools: Image Converter, Image Cropper, Image Compressor, and Image-to-PDF generator.
- Build the **Code Formatting Tools** (JSON/HTML/CSS/JS/SQL) interface.
- Implement full Laravel **CRUD APIs** and database persistence for Tool Presets and Saved Code Snippets.
- Connect SSR pages and protected user dashboards to live Laravel endpoints with proper form validation and error handling.

### Milestone 3: Exclusive Agent Skills List, Polish & Deployment

- Implement full CRUD for the **Agent Skills List** (browsable public directory with search/tag filters + personal saved skills).
- Optimize SSR performance, SEO metadata, responsive layouts across desktop and mobile viewports, and API rate limiting.
- Conduct end-to-end testing across all CRUD flows and browser tools, finalize documentation, and deploy both the Laravel API and Next.js SSR application.
