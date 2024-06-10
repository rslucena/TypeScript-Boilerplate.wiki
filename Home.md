# TypeScript Boilerplate

Welcome to the TypeScript Boilerplate project wiki! Here you'll find comprehensive information about this minimalistic project template/boilerplate designed to kickstart Node.js back-end applications in TypeScript. Explore various technologies, tools, and best practices used in this project to facilitate development, testing, and maintenance.


## Continuous Integration

This project utilizes continuous integration to automate checks and builds:

- [CodeQL](https://github.com/rslucena/Template-Typescript/actions/workflows/check.codeql.yml): Analyzes code for security vulnerabilities.
- [Build and Test CI](https://github.com/rslucena/Template-Typescript/actions/workflows/build.nodejs.yml): Automates build and test processes.

## Project Statistics

- [Commit Activity](https://github.com/rslucena/Template-Typescript/pulse): Track commit activity over time.
- [Last Commit](https://github.com/rslucena/Template-Typescript/graphs/code-frequency): View the most recent commits.
- [Contributors](https://github.com/rslucena/Template-Typescript/graphs/contributors): See who has contributed to this project.

## Technologies Used

| Technology   | Description                                                                                                                                                  |
|--------------|-----------------------------------------------|
| Typescript   | A programming language that adds static typing to JavaScript. Facilitates the development of robust and scalable code.                                      |
| Drizzle-ORM  | An Object-Relational Mapping (ORM) library for TypeScript. Simplifies database interactions.                                                                 |
| Fastify      | A fast and low overhead web framework for Node.js.                                                                                                           |
| Redis        | An in-memory data structure store, widely used as a cache or message broker. Enhances data storage and retrieval efficiency.                                 |
| TSX          | TypeScript extension to support JSX. Ideal for developing user interfaces with React.                                                                        |
| TSUP         | A fast TypeScript bundler tool. Simplifies the build and distribution process.                                                                               |
| Prettier     | Code formatter that maintains consistent style. Automates formatting for better readability.                                                                  |
| ESLint       | Linting tool to identify and fix code issues. Improves code quality and consistency.                                                                          |
| VITest       | Testing framework for Vue.js projects. Facilitates the writing and execution of tests to ensure code quality.                                                  |
| PM2       | Process manager for Node.js applications that simplifies deployment, management, and monitoring of applications in production.
| Status Page | Monitors the availability and performance of online services

## File tree

| Root            | Description                                                               | 
|-----------------|---------------------------------------------------------------------------|
| commands        | Contains the process handlers.                                            |
| domain          | Contains the application's domain logic.                                  |
| providers       | Contains service initializations.                                         |
| infrastructure  | Contains the application's infrastructure, such as databases and configs servers. |
| tests           | Contains the application's tests.                                         |
| env             | Environment file                                                          |


| infrastructure            | Description                                                               |
|-----------------|----------------------------------------------------------------------------|
| cache           | Contains interfaces and functionality from Redis and other cache providers.|
| logs            | Stores application logs.                                                   |
| migrations      | Contains database migration scripts.                                       |
| queues          | Contains interfaces and functionality for communication between different parts of the application.|  
| repositories    | Contains the application's data repositories.                              |
| schemas         | Contains the application's database schemas.                               |
| server          | Contains the application's server.                                         |
| settings        | Contains the application's settings.                                       |
| src             | Contains the application's source code.                                    |
| temp            | Stores temporary files.                                                    |

| Others          | Description                                                               | 
|-----------------|---------------------------------------------------------------------------|
| .docker         | Contains Docker configuration files.                                      |
| .github         | Contains GitHub configuration files.                                      |


### References

- Typescript | https://www.typescriptlang.org
- Drizzle Orm | https://orm.drizzle.team | https://github.com/drizzle-team/drizzle-orm
- Fastify | https://fastify.dev | https://github.com/fastify/fastify
- Redis | https://redis.io 
- TSX | https://tsx.is | https://github.com/privatenumber/tsx
- TSUP | https://tsup.egoist.dev | https://github.com/egoist/tsup
- Prettier | https://prettier.io | https://github.com/prettier/prettier
- Eslint | https://eslint.org | https://github.com/eslint/eslint
- Vitest | https://vitest.dev | https://github.com/vitest-dev/vitest
- PM2 | https://pm2.keymetrics.io | https://github.com/Unitech/pm2
- Status Page | https://github.com/louislam/uptime-kuma


> **Observations:**
>This list of folders is not exhaustive. The project may contain other folders not listed here.  
>The descriptions provided for each folder are brief. For more detailed information about a specific folder, refer to the files within that folder.

