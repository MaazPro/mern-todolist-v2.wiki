- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
```javascript
1 import React from "react";
2 import { BiEdit } from "react-icons/bi";
3 import {AiFillDelete } from "react-icons/ai";
4 const ToDo = ({ text, updateMode, deleteToDo }) => {
5  return (
6    <div className="todo">
7      <div className="text">{text}</div>
8      <div className="icons">
9      {/* <BiEdit className = "icon" onClick = {updateMode} /> */}
10      <AiFillDelete className ='icon' onClick = {deleteToDo} />
11      </div>
12    </div>
13  );
14 };
15
16 export default ToDo;
```