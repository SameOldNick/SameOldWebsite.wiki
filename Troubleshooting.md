# Front-end building ends prematurely

## Problem

The command ``yarn build`` ends before any assets are produced. You may also get a message: `FATAL ERROR: Ineffective mark-compacts near heap limit Allocation failed - JavaScript heap out of memory`.

## Solution

This is commonly because of insufficient memory space for NodeJS. To fix this, try changing the memory limit for NodeJS by appending a command option to the ``NODE_OPTIONS`` environment variable. 

### Linux:
```bash
export NODE_OPTIONS="--max-old-space-size=8192"
```

### Windows:
```bat
Set NODE_OPTIONS="--max-old-space-size=8192"
```

The value should be set to 512MB less than your RAM size. For example, if you have 2GB RAM then the value should be ``1536`` (2048MB - 512MB). If that does not fix the problem, try reducing the value further (1024, 512, etc.). If that still does not fix it, you need to download more RAM.

[Source](https://stackoverflow.com/a/59572966/533242)

# Jobs Not Running

## Problem

After checking the configuration is correct and the queue worker is running, jobs aren't being processed. 

## Solution

### Maintenance Mode

As mentioned in the [Laravel documentation](https://laravel.com/docs/11.x/queues#maintenance-mode-queues), jobs won't be run if the app is in maintenance mode. To allow jobs to run when in maintenance mode, the ``--force`` option needs to be passed to the ``queue:work`` command. 

# NodeJS Packages Not Detected

## Problem

NodeJS packages are not being detected in VS Code after installing them with Yarn 2.

## Solution

Yarn 2 has adopted Plug n Play (PnP) as its package installation strategy. Consequently, packages are no longer stored in the `node_modules` directory. IDEs like VS Code need explicit instructions on where to locate these packages. To inform VS Code about the package locations, execute the following command:

```
yarn dlx @yarnpkg/sdks vscode
```

This command can also be utilized for other IDEs:

```
yarn dlx @yarnpkg/sdks -h
```

[Source](https://stackoverflow.com/questions/65328123/how-to-configure-vscode-to-run-yarn-2-with-pnp-powered-typescript)

