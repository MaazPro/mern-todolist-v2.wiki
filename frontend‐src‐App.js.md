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