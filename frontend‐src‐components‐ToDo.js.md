- Line 1: Importing React library
- Line 2: Importing icons from react-icons library.
- Line 3: Edit icon.
- Line 4: Functional component named ToDo.
- Line 5: Rendering JSX.
- Line 6: Container for a todo. 
- Line 7: Displaying todo text.
- Line 8: Container for icons.
- Line 9: Edit icon.
- Line 10: Delete icon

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