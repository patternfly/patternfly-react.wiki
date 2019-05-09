# What is TypeScript?
[TypeScript](http://www.typescriptlang.org/) extends JavaScript with static typing. It can make code easier to understand and maintain by specifying properties and behavior more explicitly. It also improves the developer experience for consumers of our library through providing typings for other TypeScript projects.

Interfaces, classes, and enums allow you to define custom types that describe data structures and behavior. You can also share properties and behavior between different types via inheritance.

Need to learn TypeScript? [Dive into the documentation](http://www.typescriptlang.org/docs/home.html) or the useful links below.

### Useful Links
* [TypeScript Essential Training on LinkedIn Learning](https://www.linkedin.com/learning/typescript-essential-training)
* [Starter Template for TypeScript and React](https://github.com/Microsoft/TypeScript-React-Starter#typescript-react-starter)
* [React TypeScript Cheatsheet](https://github.com/sw-yx/react-typescript-cheatsheet)
* [React Type Definitions](https://github.com/DefinitelyTyped/DefinitelyTyped/blob/master/types/react/index.d.ts)

# Docs
There are common issues with the docs.

## How do I get the TypeScript badge to show on the sidebar of the docs?
Include `typescript: true` in the frontmatter of the markdown.

## Why aren't the props for my new component showing in the docs?
React-docgen cannot parse types outside of your component file. Move all types to that file. To debug prop errors, you can test using this simple script:
```js
const docgen = require('react-docgen');
const props = docgen.parse(`YOUR_COPY_PASTED_COMPONENT_FILE`, null, null, { filename: 'a.tsx' });
console.log(JSON.stringify(props, null, 2));
```