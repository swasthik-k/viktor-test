# Viktor Test

A [Next.js](https://nextjs.org) project bootstrapped with [Bun](https://bun.sh) and [Drizzle ORM](https://orm.drizzle.team) for PostgreSQL.

## Getting Started

### Prerequisites

- [Bun](https://bun.sh) (v1.0+)
- [PostgreSQL](https://www.postgresql.org/) database

### Installation

```bash
bun install
```

### Environment Setup

Copy the example env file and update the database URL:

```bash
cp .env.example .env
```

Update `DATABASE_URL` in `.env` with your PostgreSQL connection string:

```
DATABASE_URL=postgresql://user:password@localhost:5432/mydb
```

### Database Setup

Generate migrations from the schema:

```bash
bun run db:generate
```

Apply migrations to the database:

```bash
bun run db:migrate
```

Or push schema changes directly (useful during development):

```bash
bun run db:push
```

Open Drizzle Studio to browse your database:

```bash
bun run db:studio
```

### Development Server

```bash
bun run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Build

```bash
bun run build
```

### Production

```bash
bun run start
```

## Project Structure

```
├── src/
│   ├── app/             # Next.js App Router
│   │   ├── layout.tsx   # Root layout
│   │   ├── page.tsx     # Home page
│   │   └── globals.css  # Global styles
│   └── db/
│       ├── index.ts     # Database connection
│       └── schema.ts    # Drizzle schema definitions
├── drizzle/             # Generated migrations
├── drizzle.config.ts    # Drizzle Kit configuration
├── next.config.ts       # Next.js configuration
├── tailwind.config.ts   # Tailwind CSS configuration
└── tsconfig.json        # TypeScript configuration
```

## Tech Stack

- **Framework**: [Next.js](https://nextjs.org) 16 (App Router)
- **Runtime**: [Bun](https://bun.sh)
- **ORM**: [Drizzle ORM](https://orm.drizzle.team) with PostgreSQL
- **Styling**: [Tailwind CSS](https://tailwindcss.com) v4
- **Language**: TypeScript

## Learn More

- [Next.js Documentation](https://nextjs.org/docs)
- [Bun Documentation](https://bun.com/docs)
- [Drizzle ORM Documentation](https://orm.drizzle.team/docs/overview)
