# PatternFly React [icons](http://patternfly-react.surge.sh/icons)

_Continuation of process started in [PatternFly Core repo](https://github.com/patternfly/patternfly/wiki/PF-Core-icons); consumed & documented on the website through the [PatternFly Org repo](https://github.com/patternfly/patternfly-org/wiki/PatternFly-Org-icons)._

## Workflow overview
- Core icons run through the [react-icons](https://github.com/patternfly/patternfly-react/blob/main/packages/react-icons/README.md) package where they are converted from [JSON objects](https://github.com/patternfly/patternfly/blob/main/src/icons/definitions/pf-icons.json) (with width, height, & svgPathData properties) into react components.

## Workflow detailed breakdown
  - [Src directory](https://github.com/patternfly/patternfly-react/tree/main/packages/react-icons/src) contains [createIcon](https://github.com/patternfly/patternfly-react/tree/main/packages/react-icons/src) function which converts icon data (name, offset, height/width, svgpath) into a react component
  - [Scripts directory](https://github.com/patternfly/patternfly-react/tree/main/packages/react-icons/scripts) processes & exports the icon files
    - [generateIcons](https://github.com/patternfly/patternfly-react/blob/main/packages/react-icons/scripts/generateIcons.js) combines Font Awesome, PatternFly, and a handful of additional custom icons into one object
    - [writeIcons](https://github.com/patternfly/patternfly-react/blob/main/packages/react-icons/scripts/writeIcons.js) exports [files created for each icon](https://unpkg.com/browse/@patternfly/react-icons@4.19.8/dist/js/icons/)
      - contains both the icon data and the react component of the icon made using the createIcon function mentioned above
