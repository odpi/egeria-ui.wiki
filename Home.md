# Migration towards the Egeria UI Platform

TODO:

- [x] migrate happi-graph component to React
- [x] create egeria-ui-components and egeria-ui-core repositories
- [x] egeria-ui-core
  - [x] implement UI Skeleton
    - [ ] implement breadcrumbs
  - [x] implement routing
  - [ ] user profile
  - [ ] user roles
  - [x] user authentication
- [x] egeria-ui-components
  - [x] extract and implement glossary component
  - [ ] extract, implement and refactor REX component
  - [ ] extract, implement and refactor TEX component
  - [x] extract, implement and refactor `happi-graph` component
  - [x] extract, implement and refactor Asset Lineage
  - [x] extract, implement and refactor Asset Catalog
  - [x] extract, implement and refactor Asset Details

# egeria-ui-components

Following the migration, extracted components should implement default functionality and provide a JavaScript API so that they can be controlled and used from different context on where they are implemented.

## Sample usage of a component

```js

import { RexComponent } from 'egeria-ui-components';
import { CustomFilters } from '../filters'; // custom filters implemented in egeria-ui or egeria-react-ui instance

class EgeriaUI extends React.Component<Props, State> {
  constructor(props: Props) {
    super(props);

    this.state = {
      data: []
    };
  }

  action1() {
    console.log('injected action into the <RexComponent/>');
  }

  render() {
    return (<>
      <RexComponent data={data}
                    action1={() => this.action1()}
                    filters={CustomFilters}/>
    </>);
  }
}
```





