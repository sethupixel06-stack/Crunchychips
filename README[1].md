# CRUNCHY BITE – Snack Store Website

A modern snack-store website for **CRUNCHY BITE**, built with Next.js, React, and TypeScript. The project includes a product catalogue and server-side API routes for orders and contact messages.

## Features

- Snack product catalogue with five flavours:
  - Spicy Masala
  - Cheese Delight
  - Cream & Onion
  - Classic Salted
  - Tomato Twist
- Product prices and descriptions managed in `src/lib/catalog.ts`.
- Shopping/cart and ordering interface.
- Order submission API with customer and item validation.
- Contact form API for customer messages.
- Business contact and social links configured in `src/lib/site-config.ts`.
- PostgreSQL database access through Drizzle ORM.
- Health-check API endpoint for checking database connectivity.
- Responsive styling and animated UI components.

## Tech Stack

- Next.js 16
- React 19
- TypeScript
- PostgreSQL
- Drizzle ORM
- GSAP
- Tailwind CSS 4
- Lucide React

## Project Structure

```text
.
├── src/
│   ├── app/
│   │   ├── api/
│   │   │   ├── contact/route.ts
│   │   │   ├── health/route.ts
│   │   │   └── orders/route.ts
│   │   ├── globals.css
│   │   ├── layout.tsx
│   │   └── page.tsx
│   ├── components/
│   │   ├── crunchy-bite-site.tsx
│   │   └── product-pack.tsx
│   ├── db/
│   │   ├── index.ts
│   │   └── schema.ts
│   └── lib/
│       ├── catalog.ts
│       └── site-config.ts
├── package.json
├── next.config.ts
├── drizzle.config.json
└── tsconfig.json
```

## Getting Started

### 1. Install Node.js

Install a current supported LTS version of Node.js.

### 2. Extract the project

Extract the ZIP file and open the extracted project folder in a terminal.

### 3. Install dependencies

```bash
npm install
```

### 4. Configure environment variables

Create a file named `.env.local` in the project root. Add your PostgreSQL connection string and the public business details:

```env
DATABASE_URL="your_postgresql_connection_string"

NEXT_PUBLIC_BUSINESS_EMAIL="hello@yourdomain.com"
NEXT_PUBLIC_BUSINESS_PHONE_DISPLAY="+91 98765 43210"
NEXT_PUBLIC_BUSINESS_PHONE_NUMBER="+919876543210"
NEXT_PUBLIC_INSTAGRAM_URL="https://www.instagram.com/your-account/"
NEXT_PUBLIC_FACEBOOK_URL="https://www.facebook.com/your-page/"
```

Replace the example values with your real details. Keep database credentials private; do not commit `.env.local` to GitHub.

### 5. Set up the database

The application uses PostgreSQL and Drizzle ORM. Configure a PostgreSQL database, then use the project's Drizzle configuration and schema to generate/apply the required database migrations. The database schema is in `src/db/schema.ts`.

### 6. Run the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the local development server |
| `npm run build` | Create a production build |
| `npm run start` | Start the production server |
| `npm run lint` | Run ESLint |
| `npm run typecheck` | Check TypeScript types |

## API Routes

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/api/orders` | Validate and save a customer order |
| `POST` | `/api/contact` | Validate and save a contact message |
| `GET` | `/api/health` | Check database connectivity |

The health endpoint requires a working database connection.

## Customisation

- **Products and prices:** edit `src/lib/catalog.ts`.
- **Business name, email, phone, and social links:** edit `src/lib/site-config.ts` or set the matching environment variables.
- **Main page and UI:** edit files in `src/components/` and `src/app/`.
- **Global styles:** edit `src/app/globals.css`.

## Deployment Notes

Deploy this as a **Next.js application** on a host that supports server-side Next.js routes and configure the production environment variables, including `DATABASE_URL`. Provision PostgreSQL and apply the Drizzle database migrations before using order and contact submission.

A static-only host such as basic GitHub Pages cannot run the server-side API routes or connect to PostgreSQL. Use a Next.js-compatible hosting platform for the complete website.

## Important

- Replace the sample business email, phone number, and social profile URLs before publishing.
- Confirm that the product images referenced in the catalogue are included in the project's public assets.
- Test product ordering and the contact form in the deployed environment.
- Never publish database passwords or other private secrets.

---

Created for the CRUNCHY BITE website project.
