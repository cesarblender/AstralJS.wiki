Welcome to AstralJS Framework Documentation.
In this section you will learn how to create a basic server using AstralJS

## Creating the project

1. Create a NodeJS project
```bash
mkdir my-server && cd my-server
pnpm init
```

2. Install dependencies
```bash
pnpm i @astralstack/astraljs
pnpm i -D ts-node @types/node typescript
```

3. Create project structure

The AstralJS framework follows a simple and organized structure to help you build powerful Node.js applications. Here's an overview of the basic directory structure:

- **src/**
  - **main.ts:** This is the entry point of your server application. In `main.ts`, you'll configure and set up your server, inject global middleware, and establish essential server settings.

  - **models/:** The `models/` folder is where you create and manage your data models. These models define the structure of your data, interact with your database, and provide a structured way to work with your application's data.

  - **router/**
    - **index.ts:** In the `router/` directory, you'll find the `index.ts` file. This file is the central hub for registering controllers.

    - **...your controllers.ts:**  Here you will define all the business logic for your API routes. Here, you connect incoming HTTP requests to the appropriate controllers and actions, handling the core functionality of your application.

## Setup

First, create a `tsconfig.json` file with this config

```json
{
  "compilerOptions": {
    "target": "es2016",
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true,
    "module": "commonjs",
    "esModuleInterop": true,
    "forceConsistentCasingInFileNames": true,
    "strict": true,
    "skipLibCheck": true
  }
}
```

Then, in `main.ts` file, write a basic server config

```typescript
// main.ts
import { Server, type ServerSettings, type ControllerClass } from '@astralstack/astraljs'

import { controllers } from './router'

class MyServer extends Server {
  public getSettings (): Partial<ServerSettings> {
    return {
      /* Write your server settings here */
    }
  }

  public controllers: ControllerClass[] = controllers
}
```

In `router/index.ts` define a controllers variable to register all the controllers of your app

```typescript
// router/index.ts
import { type ControllerClass } from '@astralstack/astraljs'

export const controllers: ControllerClass[] = [/* You will register your controllers here later */]
```

## Create your first controller

First create a file named `router/mycontroller.ts`

```typescript
// router/mycontroller.ts
import { Controller, Get } from '@astralstack/astraljs'

/* '/' is the path of the controller */
@Controller('/')
export class MyController {
  /*
   * Optionally you can define a subroute for the method
   * eg: @Get('/ok')*/
  @Get()
  public index (): string {
    return 'Hello, World, from AstralJS!'
  }
}
```

Then register your new controller into the `router/index.ts` file

```typescript
import { MyController } from './mycontroller'
```

```typescript
export const controllers: ControllerClass[] = [MyController]
```

Add a constructor to the main server class

```typescript
constructor () {
  super()

  this.implementRouter()
}
```

## Starting the server

And there you go, now to start the server, just add this line at the end of your `main.ts` file

```typescript
new MyServer().bootstrap()
```

And then run

```bash
pnpm ts-node ./src/main.ts
```