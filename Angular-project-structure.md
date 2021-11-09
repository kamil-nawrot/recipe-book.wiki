# Directory structure

After generating new project with `ng new` command, specified directory will be populated with files that build up initial Angular project.

` | e2e/` - directory for end-to-end testing \
` | node_modules/` - all external dependencies used by the application \
` | src/` - source code of the project \
` |--- app/` - directory of initial **component** \
` |------ app.component.html` - HTML template of the `app` component \
` |------ app.component.css` - styling associated with the `app` component \
` |------ app.component.ts` - TypeScript file with `app` component declaration \
` |------ app.component.spec.ts` - file for writing tests for `app` component \
` |------ app.module.ts` - initial and global module of the application used for assembling \
` |--- assets/` - storage for static resources (like images) \
` |--- environments/` - configuration for different environments (dev/prod) \
` |--- index.html` - main HTML template served to the user \
` |--- main.ts` - application entry point, compiles project and bootstraps main module \
` |--- polyfills.ts` - set of polyfills scripts for older browsers support \
` |--- styles.css` - global styles \
` |--- test.ts` - main entry point for unit tests \
` | .browserslistrc` - list of all supported browsers for build system to adjust JS/CSS output \
` | .editorconfig` - configuration of IDE code formatting \
` | angular.json` - CLI and project configuration, scripts \
` | karma.conf.js` - Karma (testing framework) configuration \
` | package.json` - list of dependencies and `npm` scripts \
` | package-lock.json` - list and version of all modules installed in `node_modules/` \
` | ts-config.json` - base TypeScript configuration \
` | ts-config.app.json` - application-specific TypeScript configuration, compiler options

Exact look of the project structure may be a bit different depending on the Angular and Angular CLI version used in the project.

# Bootstrap Support

To make your project use **Bootstrap** for styling, start with installing required package:

`npm install bootstrap`

And then add information about **Bootstrap** stylesheet location to `angular.json` config file (`architect/build/styles` node):

```json
"styles": [
    "src/styles.css",
    "node_modules/bootstrap/dist/css/bootstrap.min.css"
]
```
