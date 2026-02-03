# alx-graphql-0x01 — GraphQL Integration with Next.js & Apollo Client

## Project Description

This repository contains the initial setup of a **Next.js application with TypeScript** that is configured to communicate with the Rick and Morty GraphQL API using **Apollo Client**. This is the first step toward building a fully functional, data-driven React application powered by GraphQL.

---

## What Was Done

### 1. Project Bootstrapping
A new Next.js project was created using `create-next-app` with the following options enabled out of the box:
- **TypeScript** — Adds static type checking to the codebase, catching errors at compile time.
- **ESLint** — Enforces consistent code style and flags potential bugs.
- **Tailwind CSS** — Provides utility-first CSS classes for rapid, clean UI styling.

### 2. Apollo Client Installation
The following packages were installed to enable GraphQL communication:
- `@apollo/client` — The main Apollo Client library that handles GraphQL queries, caching, and state management.
- `graphql` — The core GraphQL library required as a peer dependency by Apollo.
- `@types/graphql` — TypeScript type definitions for the GraphQL library.

### 3. Apollo Client Configuration (`graphql/apolloClient.ts`)
An Apollo Client instance was created and configured with:
- An **HttpLink** pointing to the Rick and Morty GraphQL endpoint (`https://rickandmortyapi.com/graphql`).
- An **InMemoryCache** to automatically cache query results locally, reducing redundant network requests.

### 4. GraphQL Query Definition (`graphql/queries.ts`)
A reusable GraphQL query (`GET_EPISODES`) was defined using the `gql` tag from Apollo. This query:
- Accepts optional `page` and `filter` variables for pagination and filtering.
- Fetches episode metadata via the `info` field (`pages`, `next`, `prev`, `count`).
- Fetches the actual episode data via the `results` field (`id`, `name`, `air_date`, `episode`).

### 5. ApolloProvider Setup (`pages/_app.tsx`)
The root `_app.tsx` file was updated to wrap the entire application with `ApolloProvider`. This makes the Apollo Client instance available to every component in the app via React's context API, so any component can run GraphQL queries without needing to pass the client around manually.

---

## Project Structure

```
alx-graphql-0x01/
└── alx-rick-and-morty-app/
    ├── graphql/
    │   ├── apolloClient.ts       # Apollo Client instance & configuration
    │   └── queries.ts            # Reusable GraphQL query definitions
    ├── pages/
    │   ├── _app.tsx              # App entry point wrapped with ApolloProvider
    │   └── index.tsx             # Default Next.js landing page
    ├── public/
    ├── styles/
    │   └── globals.css
    ├── package.json
    ├── tsconfig.json
    ├── next.config.js
    ├── tailwind.config.js
    └── README.md
```

---

## Technologies Used

| Technology | Purpose |
|---|---|
| **Next.js** | React framework — handles routing, SSR, and build optimizations |
| **TypeScript** | Static typing for safer, more maintainable code |
| **Apollo Client** | GraphQL client — executes queries and manages local cache |
| **Tailwind CSS** | Utility-first CSS framework for styling |
| **ESLint** | Linting tool to catch bugs and enforce code style |

---

## How to Run

```bash
cd alx-rick-and-morty-app
npm install
npm run dev
```

Then open `http://localhost:3000` in your browser. At this stage the app will display the default Next.js page — the Apollo wiring is in place and ready for the next phase of development.

---

## API Endpoint

```
https://rickandmortyapi.com/graphql
```

## Author
Silvana Njeru