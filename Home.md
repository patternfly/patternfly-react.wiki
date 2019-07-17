# What is Patternfly-React?

Patternfly-react is a library of React components that use [PatternFly 3](https://github.com/patternfly/patternfly) or [Patternfly 4](https://github.com/patternfly/patternfly-next) CSS.

# How do I use it?

We release our packages on [npm](https://www.npmjs.com/search?q=keywords:patternfly). Just `npm install [package]` or `yarn install [package]`! We welcome extensions into our monorepo, like tables and charts. Here are our packages:

PatternFly 3
- [patternfly-react](https://www.npmjs.com/package/patternfly-react) Core components using PatternFly 3 CSS.
- [patternfly-extensions](https://www.npmjs.com/package/patternfly-extensions) Other components using PatternFly 3 CSS.
- [patternfly-react-wooden-tree](https://www.npmjs.com/package/patternfly-react-wooden-tree) Reexport react-wooden-tree with PatternFly 3 design.
- [@patternfly/react-console](https://www.npmjs.com/package/patternfly-console) Implement browser-based consoles with PatternFly 3 design.

PatternFly 4
- [@patternfly/react-core](https://www.npmjs.com/package/@patternfly/react-core) Core components using PatternFly 4 CSS.
- [@patternfly/react-charts](https://www.npmjs.com/package/@patternfly/react-charts) Victory charts using PatternFly 4 CSS.
- [@patternfly/react-table](https://www.npmjs.com/package/@patternfly/react-table) Reactabular using PatternFly 4 CSS.
- [@patternfly/react-topology](https://www.npmjs.com/package/@patternfly/react-topology) A set of topology components using PatternFly4 CSS.
- [@patternfly/react-virtualized-extension](https://www.npmjs.com/package/@patternfly/react-virtualized-extension) A virtual table for Reactabular.
- [@patternfly/react-inline-edit-extension](https://www.npmjs.com/package/@patternfly/react-inline-edit-extension) Core components using PatternFly 4 CSS.
- [@patternfly/react-icons](https://www.npmjs.com/package/@patternfly/react-icons) FontAwesome icons as React Components.
- [@patternfly/react-styles](https://www.npmjs.com/package/@patternfly/react-styles) Our wrapper of [emotion.sh](emotion.sh) and also a classname generator for use in @patternfly/react-core.


# Release Schedule

The `latest` tag points to our tested and verified latest release. The most recent version is a rolling release that builds off our master branch. We promote our rolling release to `latest` on important feature updates. Docs for these `latest` versions are available at [patternfly.org/v4/documentation/react](https://www.patternfly.org/v4/documentation/react/components/aboutmodal). Documentation for the latest prerelease is available at [patternfly-react.surge.sh](patternfly-react.surge.sh).