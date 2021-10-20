# Installation & compilation

**TypeScript** can be installed within a specific project using `npm` package manager with command:

`npm install typescript`

**TypeScript** cannot run inside the browser, so it must be compiled to JavaScript in order to work with an application. This is done by **TypeScript compiler**. At this step, all warnings and errors related to wrong types declarations and usage will be raised.

Compiler can be executed with the command:

`npx tsc [FILE_NAME].ts`

Even if compiler will throw some errors, the compilation will be completed and result `.js` files will be generated - this is the default configuration.

## Configuration