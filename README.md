# NX Monorepo Setup (Nest API + Next Web)

## 1) Prerequisites

Ensure these are installed:

- **Node.js** (recommended: v24.x)
- **pnpm**
- **npm** (comes with Node)

Example working versions:

- `node -v` → `v24.12.0`
- `pnpm -v` → `10.27.0`
- `npm -v` → `11.4.1`

---

## 2) Create Nx workspace

```bash
npx create-nx-workspace@latest shopkaro --preset=apps --workspaceType=integrated --packageManager=pnpm --nxCloud=skip --interactive=false
cd shopkaro
```

---

## 3) Add Nest and Next plugins

```bash
pnpm nx add @nx/nest
pnpm nx add @nx/next
```

---

## 4) Generate backend and frontend apps

```bash
pnpm nx g @nx/nest:application apps/api
pnpm nx g @nx/next:application apps/web
```

---

## 5) Approve pnpm build scripts (important with pnpm 10)

If install logs show **Ignored build scripts**, run:

```bash
pnpm approve-builds
pnpm install
```

---

## 6) Update `nx.json` plugin config

Set your Next plugin options so `pnpm nx serve web` maps to Next dev:

```json
{
  "plugins": [
    {
      "plugin": "@nx/next/plugin",
      "options": {
        "startTargetName": "start",
        "buildTargetName": "build",
        "devTargetName": "serve",
        "serveStaticTargetName": "serve-static",
        "buildDepsTargetName": "build-deps",
        "watchDepsTargetName": "watch-deps"
      }
    }
  ]
}
```

> Keep your other plugins (`@nx/webpack`, `@nx/eslint`, `@nx/jest`, etc.) unchanged.

---

## 7) Update `apps/web/project.json`

If `targets` is empty, replace with explicit targets:

```json
{
  "name": "web",
  "$schema": "../../node_modules/nx/schemas/project-schema.json",
  "sourceRoot": "apps/web",
  "projectType": "application",
  "tags": [],
  "// targets": "to see all targets run: nx show project web --web",
  "targets": {
    "build": {
      "executor": "@nx/next:build",
      "outputs": ["{options.outputPath}"],
      "defaultConfiguration": "production",
      "options": {
        "outputPath": "dist/apps/web"
      }
    },
    "serve": {
      "executor": "@nx/next:server",
      "defaultConfiguration": "development",
      "options": {
        "buildTarget": "web:build",
        "dev": true
      },
      "configurations": {
        "development": {
          "buildTarget": "web:build",
          "dev": true
        },
        "production": {
          "buildTarget": "web:build",
          "dev": false
        }
      }
    },
    "start": {
      "executor": "@nx/next:server",
      "defaultConfiguration": "production",
      "options": {
        "buildTarget": "web:build",
        "dev": false
      }
    }
  }
}
```

---

## 8) Reset and verify

```bash
pnpm nx reset
pnpm nx show projects
pnpm nx show project api --web
pnpm nx show project web --web
```

---

## 9) Run backend and frontend in separate terminals

### Terminal 1 (Backend)
```bash
pnpm nx serve api
```

### Terminal 2 (Frontend)
```bash
pnpm nx serve web
```

---

## 10) Quick troubleshooting

### Error: `Cannot find configuration for task web:serve`

Run these checks in order:

1. Confirm project exists:
   ```bash
   pnpm nx show projects
   ```
2. Confirm `serve` target exists for web:
   ```bash
   pnpm nx show project web --web
   ```
3. Ensure `nx.json` has:
   - `"devTargetName": "serve"`
4. Ensure `apps/web/project.json` has explicit `serve` target.
5. Reset:
   ```bash
   pnpm nx reset
   ```

If needed, temporary fallback:
```bash
pnpm nx run web:dev
```

---

## 11) Optional useful commands

```bash
pnpm nx graph
pnpm nx run-many -t lint,test,build
```

---

## Done ✅

With this setup, your expected commands work:

- `pnpm nx serve api` → runs Nest backend APIs
- `pnpm nx serve web` → runs Next frontend app
