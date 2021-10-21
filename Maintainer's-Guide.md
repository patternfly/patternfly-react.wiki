# The Monorepo
We use a monorepo because we have many inter-dependencies between our own packages (ex. react-core depends on react-styles). Taken from [babel's monorepo](https://github.com/babel/babel/blob/master/doc/design/monorepo.md):

Pros:
- Single lint, build, test and release process
- Easy to coordinate changes across modules
- Single place to report issues
- Easier to setup a development environment
- Tests across modules are run together which finds bugs that touch multiple modules easier

Cons:
- Codebase looks more intimidating
- Repo is bigger in size
- Can't use `npm install`
- Makes @jeff-phillips-18 upset

## Dependencies
PatternFly uses [yarn workspaces](https://yarnpkg.com/lang/en/docs/workspaces/) to manage our monorepo dependencies and inter-dependencies. [Node module resolution](https://nodejs.org/api/modules.html#requireresolverequest-options) works great, except for `sass` in catalog-view-extension, which we created [an importer](https://github.com/patternfly/patternfly-react/blob/main/packages/react-catalog-view-extension/buildSass.js#L10) for.

Our packages themselves have few dependencies for better maintainability. Since PatternFly is [widely used](https://www.npmjs.com/package/@patternfly/react-core) it's best to keep the dependencies to a minimum so the [bundle size](https://bundlephobia.com/package/@patternfly/react-core) stays small.

## Building
We are a component library which differs from a traditional SPA in distributing our JS and CSS. Rather than using [Webpack](https://webpack.js.org/) for our components to create a bundle of JS, we use [Typescript](https://www.typescriptlang.org/) to convert our source TS files to various module types, including `esm`, `commonjs`, and `umd`. We also publish our `.d.ts` types for our Typescript consumers which is currently about half of all consumers.

### CSS
Our `react-styles` package consumes CSS from our [@patternfly/patternfly](https://github.com/patternfly/patternfly) and extracts the class names to Javascript variables for use in React. `react-styles` also writes `require('component-name.css');` so that bundlers include CSS only for the components that they use. 

### Incremental build
Many of our packages are not updated in-between local or CI builds. We leverage `tsc`s [incremental build option](https://www.typescriptlang.org/tsconfig/#incremental) to track file changes between builds and only rebuild necessary packages.

## Continuous Deployment
We use GitHub Actions to continually test and generate preview links for PRs and create rolling prereleases for pushes to `main`.

Our pipeline looks like this:

![Pipeline](https://i.imgur.com/UDclZru.png)

Only pushes to `main` trigger the `deploy` step which uses [lerna](https://lerna.js.org/) to publish packages. Lerna bumps the versions all changed packages and their dependents, pushes git tags, pushes a git commit to `main`, and then publishes to npm using GH_TOKEN and NPM_TOKEN.

Our GitHub actions config is [here](https://github.com/patternfly/patternfly-react/blob/master/.github/workflows-src), along with our scripts for some of the steps. It's difficult to conditionally check whether the workflow is running in a PR or on the `main` branch so we need two workflow files. Most steps are duplicated between the 2, so in order to keep the pipeline [DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself) there's a simple [templating script](https://github.com/patternfly/patternfly-react/blob/main/.github/generate-workflows.js) to generate the workflow files from the partials.

Some things to note about the config:
- We cache `node_modules` for each sub-project based off the root `yarn.lock`
- We cache `dist` folders and selectively build the projects that have changed based off the contents of their `src` directories