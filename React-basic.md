# React basic

### Download Node.js version
www.nodejs.org
___


### Open Terminal
MK New Folder Projectname -> react-project
> npx creact-react-app react-work1

_installing Process_

> cd react-work1

### Open VScode
> react-work1> code . 

### Run browser
> react-work1> npm start
___

### Code Edit
App.js Edit

    function App() {
      return (
        <div>Hello React</div>
      );
    }
    
    export default App;

index.css Edit
`empty`

index.js Edit
```
import React from 'react';
import ReactDOM from 'react-dom';

import './index.css';
import App from './App';

ReactDOM.render(<App />, document.getElementById('root'));
```

