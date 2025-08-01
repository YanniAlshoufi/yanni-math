# Tech Stack

## Web App

- NextJS (App Router, TSX)
- tRPC
- Tailwind 4, Iconify Tailwind, Shadcn (add components with `npx shadcn@latest add`)
- Clerk
- Drizzle (PostgreSQL)
- Zod 4, Tanstack Form
- Prettier

## Engine

- Python 3.12.11
- SageMath (using Conda)
- Flask
- Python modules (every folder has a `__init__.py` file)

# Conventions

- Typescript `type`s instead of `interface`s
- DTOs are defined in tRPC routers and used for communication between BE and FE. If necessary, multiple DTOs are used for requests/responses, for PATCHes/POSTs, etc.

# Prompts

- Use `npm run build` to check the build at the end
- Use `npx prettier --write .` to format the code at the end
