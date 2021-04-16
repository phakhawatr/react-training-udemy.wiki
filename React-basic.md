<style>
H1{color:Blue !important;}
H3{color:DarkOrange !important;}
p{color:Black !important;}
</style>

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

![](https://saasitive.com/blog/django-react-boilerplate-saas/react_start_project.png)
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
![](https://scontent.fbkk5-8.fna.fbcdn.net/v/t1.6435-9/171778255_10217963057657650_142011540343071600_n.jpg?_nc_cat=106&ccb=1-3&_nc_sid=825194&_nc_eui2=AeFEbx6fEW_XBxiGGMZt8Gp2jjk1cY-xujaOOTVxj7G6NsZO7-jJkUFt_-aVAgnMpnc&_nc_ohc=abJteQzPnAEAX-xz93G&_nc_ht=scontent.fbkk5-8.fna&oh=4561243f62ae194b519f90095fb5fdf9&oe=609E9685)
