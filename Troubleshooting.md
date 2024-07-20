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