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

The `tsx` runner will watch the project files for any changes and automatically restart the process using the environment variables defined in the `.env` file, using the `exec-process.ts` file as the entry point.

**Parameter**
```command
--workers={nameworker}
```

**Detail**

- **tsx**: A fast TypeScript runner and watcher.

- **watch**: Instructs the runner to observe the project files and automatically restart whenever there is a change.

- **env-file**=.env: Specifies the environment file to be used.

- **workers**: Indicates which process should be started (e.g., `api`).

Example:
```command
 bun dev --workers=api
```

### start
_node --env-file=.env dist/commands/exec-process.js_ 
`Returns: Promise void.`

Runs the process in production mode using Node.js and the pre-built files.

**Parameter**
```command
--workers={nameworker}
```

Example:
```command
 bun start --workers=api
 bun start
```

> For the 'start' command to work, you must first carry out the 'build' process:
> ```command
>  bun build
> ```

If the 'workers' parameter is not defined, it will execute each definition listed in the workspace in separate processes.



