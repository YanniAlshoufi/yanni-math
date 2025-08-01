# yanni-math: Fullstack Mathematics CAD Application

Welcome to **yanni-math**, a web-based Computer-Aided Design (CAD) application for mathematics. This project combines a powerful SageMath engine, with a good-looking, state-of-the-art editor on the web.

## Tech Stack

- Next.js (App Router)
- tRPC for type-safe APIs
- Tailwind CSS for styling
- Shadcn UI components
- Clerk for authentication
- Python Flask & SageMath for computational engine
- Drizzle ORM for database schema

## Project Structure

Here are the most important parts of the project structure:

```
├── engine/               # SageMath + Flask computational engine
├── communication/        # Shared DTOs (Python & TypeScript)
├── specs/                # Project specifications and documentation
├── src/                  # Next.js application
│   ├── app/              # Pages & editor components
│   ├── server/           # tRPC routers & database schema
│   ├── components/ui/    # Common UI elements
│   ├── logic/            # Tokenizer & parser
│   └── lib/              # Utility functions
```

## Setup & Installation

TODO

## Usage

TODO
