## Requirements
[Node >= 8](https://nodejs.org/en/download/) and [yarn >= 1.6.0](https://yarnpkg.com/en/docs/install) are required for both PatternFly 3 and PatternFly 4. [nvm](https://github.com/nvm-sh/nvm) and [yvm](https://yvm.js.org/docs/overview) are good tools to manage different versions of these tools.

## Learning React
We highly recommend [React's Documentation](https://reactjs.org/docs/hello-world.html). This contains up to date information on React from the project's core maintainers at Facebook.

Our team has also put together some resources for learning React!
* [Notes for React Beginners](https://docs.google.com/document/d/1O773jB-t8NgirkIA5pnPWjmZRRy9iZ02HS35I7EEYOw/edit) by Mike Turley (@mturley)
* [Getting Started w/ React](https://gist.github.com/priley86/770aaf64ccca5bdfdb4beee208956f7b) by Patrick Riley (@priley86)
* [React.Children cloning and mapping](https://mxstbr.blog/2017/02/react-children-deepdive/)

## Docs

First, build our entire project:

```sh
yarn install && yarn build
```

### PatternFly 3
PatternFly 3 uses React Storybook to demonstrate React UI components and patterns. You can read more about Storybook UI Development in its [README](https://github.com/patternfly/patternfly-react/tree/master/packages/patternfly-3/patternfly-react#storybook-ui-development).

You can run PatternFly 3 docs locally using:
```
yarn start:pf3
```

Then http://localhost:6006 should automatically open.

When you create a PR our CircleCI job will automatically make a storybook for you and upload a preview link.

### PatternFly 4
PatternFly 4 uses Gatsby to demonstrate React UI components and patterns. You can read more about how to write your own docs and how its configuration works in its [README](https://github.com/patternfly/patternfly-react/tree/master/packages/patternfly-4/react-docs#react-docs).

Some things to keep in mind when writing examples:

1. You are unable to use experimental language features like [class properties](https://babeljs.io/docs/en/babel-plugin-proposal-class-properties) as [Buble](https://github.com/bublejs/buble) does not support them.
1. The easiest way to develop your example is by creating an empty code block and then editing it in your browser. Once done, copy the code back to your Markdown file.
1. Keep them simple. It is much easier for a person to understand what is going on.
1. Try not to add extra external dependencies. These will only be approved on a case by case basis.


You can run PatternFly 4 docs locally using:
```
yarn start:pf4
```

Then navigate to http://localhost:8000

When you create a PR our CircleCI job will automatically build our docs for you and upload a preview link. 

## Testing
Both PatternFly 3 and PatternFly 4 use [Jest](https://facebook.github.io/jest/) for running tests. We use Airbnb's [Enzyme](http://airbnb.io/enzyme/) to render components using our own [snapshot-serializer](https://github.com/patternfly/patternfly-react/blob/master/packages/patternfly-4/react-core/scripts/snapshot-serializer.js). 

```
yarn test:pf3
```
or
```
yarn test:pf4
```