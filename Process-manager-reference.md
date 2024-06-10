This document describes the functions available for executing and managing processes

## Types
- **Workspace** _Settings for all workers_
- **Worker** _Process settings_


## Worker configs: 
```typescript
export interface worker {
  tsx: string
  node: string
  name: string
  activated: boolean
  uptime: string
  options: Omit<pm2.StartOptions, 'name' | 'script'>
}

const defaultConfigs: pm2.StartOptions = {
  force: true,
  max_restarts: 5,
  exec_mode: 'fork',
  autorestart: true,
  interpreter: 'node',
  max_memory_restart: '100M',
  ignore_watch: ['node_modules'],
}
```

## Methods: 
```typescript
  dev: Promise<void>
  start: Promise<void>
```

### dev 
_tsx watch --env-file=.env -- src/commands/exec-process.ts_ 
`Returns: Promise void.`

The TypeScript compiler will watch the project files for any changes, and if there are any, it will automatically recompile the code using the environment variables defined in the .env file, using the exec-process.ts file in the src/commands directory as the entry point.

**Parameter**
```command
--workers={nameworker}
```

**Detail**

- **tsx**: Indicates that the TypeScript compiler should be used to compile the code.

- **watch**: Is an option of the TypeScript compiler that instructs the compiler to observe the project files and automatically recompile whenever there is a change in the source files.

- **env-file**=.env: This part of the command specifies the environment file to be used.

- **workers**: Indicates which process should be started, previously configured in the workspace list

Exemple:
```command
 npm run dev --workers=http:primary:webserver
```

### start
_node --env-file=.env dist/workers.js_ 
`Returns: Promise void.`

Runs the process in production mode using Node.js itself and process management to handle the application.

**Parameter**
```command
--workers={nameworker}
```

Exemple:
```command
 npm run start --workers=http:primary:webserver
 npm run start
```

> For the 'start' command to work, you must first carry out the 'build' process with the command
> ```command
>  npm run build
> ```

If the 'workers' parameter is not defined, it will execute each definition listed in the workspace in separate processes.



