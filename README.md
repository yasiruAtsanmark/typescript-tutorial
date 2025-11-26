# Express + TypeScript Setup Guide

Setting up a Node.js Express project with TypeScript involves initializing the project, installing dependencies and type definitions, configuring TypeScript, and creating an entry file.

## Step 1: Initialize the Project

Create a new directory for your project and initialize a `package.json` file:

```bash
mkdir my-ts-express-app
cd my-ts-express-app
npm init -y
```

## Step 2: Install Dependencies

Install `express` as a core dependency, and `typescript` along with type definitions (`@types/express`, `@types/node`), `ts-node` (for development), and `nodemon` (for automatic restarts) as development dependencies:

```bash
npm install express
npm install --save-dev typescript @types/express @types/node ts-node nodemon
```

## Step 3: Configure TypeScript

Generate a `tsconfig.json` file to configure the TypeScript compiler, and update it with recommended options:

```bash
npx tsc --init
```

Replace the contents of the generated `tsconfig.json` with the following:

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "include": ["src/**/*.ts"],
  "exclude": ["node_modules"]
}
```

These options specify that source files are in `src`, compiled JavaScript files go to `dist`, and enable strict type checking.

## Step 4: Create an Express Server

Create a `src` directory and an entry file (e.g., `index.ts`) inside it:

```bash
mkdir src
# Create src/index.ts using your preferred editor
```

Add the following basic Express server code to `src/index.ts`:

```typescript
import express, { Request, Response } from 'express';

const app = express();
const PORT = process.env.PORT || 3000;

app.get('/', (req: Request, res: Response) => {
  res.send('🚀 Hello from Express + TypeScript!');
});

app.listen(PORT, () => {
  console.log(`✅ Server running at http://localhost:${PORT}`);
});
```

Using `Request` and `Response` types from the `express` import provides type safety for your request handlers.

## Step 5: Update `package.json` Scripts

Add development and build scripts to your `package.json` file to simplify running the application:

```json
"scripts": {
  "build": "tsc",
  "start": "node dist/index.js",
  "dev": "nodemon src/index.ts"
},
```

The `dev` script uses `nodemon` and `ts-node` (implicitly via nodemon's configuration or explicitly through a `nodemon.json` file) to run your TypeScript code directly and restart the server automatically on changes, while the `build` and `start` scripts are for production.

## Step 6: Run Your App

You can now start your server in development mode:

```bash
npm run dev
```

Visit `http://localhost:3000` in your browser to see your running application. For production, you would first build the project (`npm run build`) and then start it (`npm run start`).