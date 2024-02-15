- Line 1: Importing necessary dependencies from React.
- Line 2: Importing the ToDo component.
- Line 3: Importing functions for API handling.
- Line 4:  Defining the main App component
- Line 5: State for storing todos.
- Line 6: State for input text.
- Line 7:  State for input text.
- Line 8: State for todo ID.
- Line 9 - 11:useEffect hook to fetch all todos when component mounts
- Line 12 - 16: Function to set update mode and populate input field with todo text
- Line 17:  Rendering the component.
- Line 22 - 27: Input field for adding todos.
- Line 30 - 34: Button to add todo.
- Line 35: Conditional rendering to show "Updating" text if isUpdating is true.
- Line 37: Displaying the list of todos.
- Line 50: Exporting the App component as the default export

```javascript
1 import { useEffect, useState } from "react";
2 import ToDo from "./components/ToDo";
3 import { getAllToDo, addToDo, deleteTodo } from "./utils/HandleApi";
4 function App() {
5  const [toDo, setToDo] = useState([]);
6  const [text, setText] = useState("");
7  const [isUpdating, setIsUpdating] = useState(false);
8  const [toDoId, setToDoId] = useState("");
9  useEffect(() => {
10    getAllToDo(setToDo);
11  }, []);
12  function updateMode(_id, text){
13    setIsUpdating(true);
14    setText(text);
15    setToDo(_id);
16  }
17  return (
18    <div className="App">
19      <div className="container">
20        <h1>ToDo App</h1>
21        <div className="top">
22          <input
23            type="text"
24            placeholder="Add Todos"
25            value={text}
26            onChange={(e) => setText(e.target.value)}
27         />
28
29          {/* <div className="add" onClick={()=>addToDo(text, setText, setToDo)} >Add</div> */}
30          <div
31            className="add"
32            onClick={() => addToDo(text, setText, setToDo)}>
33            Add
34          </div>
35          {isUpdating ? "Updating" : ""}
36        </div>
37        <div className="list">
38          {toDo.map((item)=> <ToDo
39          key={item._id} 
40          text={item.text}
41          deleteToDo={()=> deleteTodo(item._id, setToDo)}
42          />)
43          }
44        </div>
45      </div>
46    </div>
47  );
48 }
49
50 export default App;
```