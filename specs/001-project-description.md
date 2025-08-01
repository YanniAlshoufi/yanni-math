# Project Description

This is a fullstack mathematics CAD application that is built to run on the web. It is built out of three parts, the actual engine (in SageMath and Flask), the math editor (as a bunch of Next.js components), and a tokenizer/parser that takes in the editor's input in some way and then uses the engine to compute the result, which is shown again by the editor.

## Project Structure

The entire project is a python module and a Next.js app at the same time.

This is not the full structure, but the most important parts of it:

### Engine

- /engine/ - Contains the flask app that provides the endpoint that turns a list of sage expressions into a sensible result list. This is in no way linked to the TS part of the project. It only communicates with it using the DTOs that are defined in `/communication/`.

### Web App

- /src/ - The source code of the Next.js app.

- /src/app/ - The app router of the Next.js app. The app contains all the navigational pages and also the editor as a bunch of components.
- /src/app/\_editor/ - Contains the components of the editor and is not linked to a specific page. This is where the editor is built.

- /src/server/api/routers/ - Defines the actual tRPC routers. This is where the actual endpoint definition is done! When I mention "routers", I mostly am talking about the ones in this directory.
- /src/server/api/root.ts - Defines the tRPC AppRouter
- /src/server/api/trpc.ts - Defines the tRPC contexts, procedures, middleware, etc.

- /src/server/db/schema.ts - Defines the Drizzle schema. This schema must NEVER leak to the frontend.

- /src/components/ui/ - Contains all UI components, so components which are not tied to a specific usecase but build the base that the entire app and its design is based on.
- /src/styles/globals.css - Contains the Tailwind configuration and, in VERY RARE CASES, global styles.

- /src/lib/ - Contains vanilla TypeScript helpers that are not linked to a specific page.

- /src/env.js - Defines the environment variables the app has to have defined.

### Tokenizer

- /src/logic/tokenizer/

### Parser

- /src/logic/parser/

### Communication

- /communication/ - Defines all the DTOs used for the communication between the main three parts of the application: the editor, the tokenizer/parser, and the engine. It is a python module and a normal TypeScript directory at the same time and every DTO is defined either only as a single file (e.g. if it only has a TS implementation) or as a directory with all the language implementations in it.

## Data Flow

- The engine is always running in the background.
- The user uses the editor to input some math (Clerk is used for user authentication).
- The editor's content is kept track of as syntax tree that is created by the tokenizer, and a separate map that can assign a part of the tree a place in the editor.
- When the user uses a so-called "symbolic operations" (e.g. telling the editor to solve after a variable), the syntax tree is then parsed by the parser. This could lead to syntax/semantic errors, which are then propagated and displayed accordingly in a nice way in the editor.
- If the parsing succeeds, the parser spits out a list of sage expressions that are then sent to the engine via HTTP (a simple HTTP client is used).
- The engine simply evaluates the expressions and returns a list of results.
- Because the engine will not be available outside of the local network and everything will be hosted on one single server, using HTTP for the communication is fine and the inputs that the engine receives can be assumed to be correctly parsed and safe (sanitized if necessary). No authentication is needed between the engine and the Next.js project.
- The database stores the user's documents including all the mathematical expressions in it (including the map defining where these are found in the document). This means that ONLY the Next.js app ever communicates with the database.
