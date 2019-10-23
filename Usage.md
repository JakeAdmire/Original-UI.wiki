## Let's get started with React and Original-UI

First, make sure you've followed the installation instructions [here](https://github.com/JakeAdmire/Original-UI/wiki#installation)

## Quick Start
This quick example is **all you need** to get started! 

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { TextInput } from 'original-ui';

function App() {
  return (
    <TextInput placeholderText='Hello World' />
  );
}

ReactDOM.render(<App />, document.querySelector('#app'));
```

That's it! Just import the component you want to use from `original-ui` and render it!

Read through the [documentation for specific components](https://github.com/JakeAdmire/Original-UI/wiki/Components#everything-in-original-ui-is-a-component) for more detailed examples, instructions, and a list of available parameters.