# Typing Interfaces
When converting PatternFly components to TypeScript, you'll need to specify a type for the interface as follows:
```
export interface LabelProps extends React.HTMLProps<HTMLSpanElement> {
  children: React.ReactNode;
  className?: string;
  isCompact?: boolean;
}
```

The type you use in `React.HTMLProps<HTMLSpanElement>` should reflect the type of the component you return. In cases where the component can return multiple components with different types, you should use a more generic type like `HTMLElement`.

To see available types, go to `node_modules/typescript/lib/lib.dom.d.ts` in the root PatternFly-React folder after running yarn install.