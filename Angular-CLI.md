<p align="center">
	<img width="200px" src="https://camo.githubusercontent.com/4a5cf2737f476f3f0ffcc918fc5bb36c7f9236dab7961401dd8b0642616fc3cd/68747470733a2f2f616e67756c61722e696f2f67656e6572617465642f696d616765732f6d61726b6574696e672f636f6e636570742d69636f6e732f636c692e706e67" />
</p>

**Angular CLI** is a **command line interface** for creating, building, managing and testing projects written in Angular. It is a part of **Angular DevKit** - collection of tools and libraries intended for Angular developers. Codebase and more detailed instructions can be found on project's [Github repository](https://github.com/angular/angular-cli).

## Installation

**Angular CLI** can be installed using package manager like `yarn` or `npm`:

`$ yarn add @angular/cli` \
`$ npm install -g @angular/cli`

> **Note**: Angular CLI requires Node.js in order to run!

## Usage
After installing CLI globally, it can be run from the terminal using `ng` command, for example:

`$ ng help`

will display list of all available commands. Moreover, `--help` flag can be used after any command to display options related to it.

### Setting up new project
To create and start new blank Angular project, it is sufficient to enter:

`$ ng new [PROJECT_NAME]`

We can add bunch of useful flags to the `ng new` command including:

   - `--inline-template` (or `-t`) - for including HTML template directly in component TS file instead of separate file,
   - `--inline-styles` (or `-s`) - for adding styles also to TS file, instead of creating external stylesheet,
   - `--dry-run` - for starting the process without creating actual files (to check the logs and decide if setup was correct),
   - `--prefix` (or `-p`) - prefix added to all newly created component's selectors (`app` by default),
   - `--skip-tests` - omit creation of `spec.ts` file for testing purposes,
   - `--strict` - whether to use strict mode of TypeScript compiler,
   - `--style` - file extension/preprocessor used for styling.

Now tool will ask several question regarding the project's specifications and required features, namely:
	- Would you like to add Angular routing? (y/N)
	- Which stylesheet format would you like to use? (CSS, SCSS, Sass, Less, Stylus)

After answering these questions, CLI should start generating new project.

### Serving new project

After project is generated, we can move to newly created directory and run the development server hosting it:

`$ cd [PROJECT_NAME]` \
`$ ng serve`

`ng serve` is a command for build and serving application with automatic rebuilds on file changes. This is the perfect solution for development purposes. It can be customized with optional flags, including:

   - `--port` - to specify port to serve app (default is `:4200`),
   - `--open` - automatically open the application.

When the process finish, newly built site shall be available under `http://localhost:4200`. That's the best and most common way of generating Angular projects.

<p align="center">
	<img width="700px" src="https://angular.io/generated/images/guide/setup-local/app-works.png" />
</p>

### Generating new building blocks

We can generate new **Angular** building blocks by using the following command:

`ng generate <block-type> <name>`

Set of things we can generate includes:

   - **components** - `ng generate component`
   - **directives** - `ng generate directive`
   - **pipes** - `ng generate pipe`
   - **services** - `ng generate service`
   - **modules** - `ng generate module`
   - **guards** - `ng generate guard`
   - **interfaces** - `ng generate interface`

And others, less frequently utilized parts.

### Adding support for external libraries

Some libraries will require more than installing via `npm` to work correctly within **Angular** application. In such cases, we can use `ng add` command to enable support for thrid party libraries. For example, running this command:

`ng add @angular/material`

will install all packages required by **Angular Material** component library, and update project's configuration in order to enable this library support.

### Updating project dependencies

When new version of **Angular** framework is released, there may be a need to update it in existing project. We can do it smoothly with `ng update` command that will try to include all dependencies in newest version and will point out any problems or conflicts that occur along the way.

### Automatic deployment

**Angular CLI** offers a way to automate deployment process to some popular hosting services, including:

   - Azure
   - Firebase
   - Netlify
   - GitHub Pages

To enable this feature, we must first add support library for selected hosting (according to [this list](https://next.angular.io/guide/deployment#automatic-deployment-with-the-cli)) and then simply run `ng deploy`. **Angular** will automatically take deployment process schema installed together with the library and perform all the steps, resulting in app successfully deployed to selected server.