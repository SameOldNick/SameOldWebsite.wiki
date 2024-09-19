# Front-end building ends prematurely

## Problem

The command ``yarn build`` ends before any assets are produced. You may also get a message: `FATAL ERROR: Ineffective mark-compacts near heap limit Allocation failed - JavaScript heap out of memory`.

## Solution

This is commonly because of insufficient memory space for NodeJS. To fix this, increase the memory limit for NodeJS by appending a command option to the ``NODE_OPTIONS`` environment variable.

### Linux:
```bash
export NODE_OPTIONS="--max-old-space-size=8192"
```

### Windows:
```bat
Set NODE_OPTIONS="--max-old-space-size=8192"
```

If the above does not fix the problem, try reducing the value further (4096, 2048, etc.)

[Source](https://stackoverflow.com/a/59572966/533242)

# Jobs Not Running

## Problem

After checking the configuration is correct and the queue worker is running, jobs aren't being processed. 

## Solution

### Maintenance Mode

As mentioned in the [Laravel documentation](https://laravel.com/docs/11.x/queues#maintenance-mode-queues), jobs won't be run if the app is in maintenance mode. To allow jobs to run when in maintenance mode, the ``--force`` option needs to be passed to the ``queue:work`` command. 

