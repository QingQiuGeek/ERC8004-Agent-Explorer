A demo application for exploring autonomous AI agents registered on the ERC-8004 protocol. Built as a learning resource for developers wanting to integrate with the ERC-8004 agent registry.

## 启动

```bash

npm install

npm run dev

```

## Tech Stack

- **nodejs** - v22.22.0
- **Next.js 15** - App Router, Server Components
- **React 19** - Client components where needed
- **TypeScript** - Full type safety
- **Tailwind CSS 4** - Styling
- **shadcn/ui** - UI components
- **graphql-request** - Subgraph queries
- **The Graph** - Indexed blockchain data

## Project Structure

```
src/
├── app/
│   ├── page.tsx              # Home page with search
│   ├── agents/
│   │   ├── page.tsx          # Agent list with filters
│   │   └── [id]/page.tsx     # Agent detail page
│   └── api/
│       └── agents/
│           ├── route.ts      # List/search agents API
│           └── [id]/route.ts # Single agent API
├── components/
│   ├── ui/                   # shadcn components
│   ├── navbar.tsx
│   ├── theme-provider.tsx
│   └── theme-toggle.tsx
├── lib/
│   ├── subgraph.handler.ts   # GraphQL queries & handlers
│   ├── format.ts             # Display formatters
│   └── utils.ts              # Tailwind utilities
└── types/
    └── agent.ts              # TypeScript interfaces
```

## Data Flow

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Browser   │────▶│  Next.js    │────▶│  The Graph  │
│  (React UI) │◀────│  API Routes │◀────│  Subgraph   │
└─────────────┘     └─────────────┘     └─────────────┘
```

1. UI components fetch from Next.js API routes
2. API routes call `subgraph.handler.ts` functions
3. Handler executes GraphQL queries against The Graph
4. Data flows back through the chain

## Key Files

| File                      | Purpose                                                 |
| ------------------------- | ------------------------------------------------------- |
| `lib/subgraph.handler.ts` | All GraphQL queries and data fetching                   |
| `types/agent.ts`          | TypeScript interfaces matching subgraph schema          |
| `lib/format.ts`           | Address truncation, date formatting, protocol detection |

## Subgraph

This demo uses the ERC-8004 subgraph deployed on The Graph:

```
https://gateway.thegraph.com/api/{API_KEY}/subgraphs/id/6wQRC7geo9XYAhckfmfo8kbMRLeWU8KQd3XsJqFKmZLT
```

Currently indexing **Sepolia testnet**.
