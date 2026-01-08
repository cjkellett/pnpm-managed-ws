# pnpm-managed-ws

A pnpm workspace monorepo containing a Vue 3 application and shared utility packages.

## Structure

```
pnpm-managed-ws/
├── app/                    # Vue 3 + TypeScript + Vite application
├── packages/
│   └── utils/              # Shared utility functions
├── package.json            # Root workspace configuration
└── pnpm-workspace.yaml     # Workspace definitions
```

## Getting Started

```bash
# Install pnpm globally (if not already installed)
npm install -g pnpm

# Install all dependencies
pnpm install

# Start the development server
pnpm dev

# Build the application
pnpm build

# Run ESLint
pnpm lint
```

## Workspaces

- **`app`** - Main Vue 3 application (`@pnpm-managed-ws/app`)
- **`packages/utils`** - Shared utility functions (`@pnpm-managed-ws/utils`)

## Adding New Packages

1. Create a new directory under `packages/` or `app/`
2. Add a `package.json` with a scoped name (e.g., `@pnpm-managed-ws/package-name`)
3. Update `pnpm-workspace.yaml` if needed (already includes `packages/*`)
4. Install dependencies: `pnpm install`
5. Import in other packages using the workspace protocol: `"@pnpm-managed-ws/package-name": "workspace:*"`

## Commands

All commands can be run from the root:

- `pnpm dev` - Start dev server for app
- `pnpm build` - Build app
- `pnpm lint` - Lint all workspaces
- `pnpm lint:app` - Lint app workspace only
- `pnpm lint:fix` - Auto-fix linting issues
