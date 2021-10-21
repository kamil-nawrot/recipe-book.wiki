# Installation & compilation

**TypeScript** can be installed within a specific project using `npm` package manager with command:

`npm install typescript`

**TypeScript** cannot run inside the browser, so it must be compiled to JavaScript in order to work with an application. This is done by **TypeScript compiler**. At this step, all warnings and errors related to wrong types declarations and usage will be raised.

Compiler can be executed with the command:

`npx tsc [FILE_NAME].ts`

Even if compiler will throw some errors, the compilation will be completed and result `.js` files will be generated - this is the default configuration.

## Configuration

Instead of compiling single **TypeScript** files one by one using above-mentioned command, it is possible to specify compiler configuration, where we will store information about files to compile and other compiler options. Running `npx tsc` command from a directory with `ts-config.json` file will compile all specified scripts according to the settings.

In case of generating new Angular project with `ng new` command, **TypeScript** configuration is done automatically by CLI scripts, so in most cases there is no need to modify `ts-config.json` file.

## Worth-noting compiler options

There is a plethora of options we can set within `ts-config.json` however most of them shall be managed by tools and not updated manually.
- `"strict"` - enabling or disabling **strict mode** that will use all strict type-checking options
- `"target"` - target JavaScript version (used for achieving compatibility with older browsers)