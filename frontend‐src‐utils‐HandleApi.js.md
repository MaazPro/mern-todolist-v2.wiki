- Line 1: Importing Axios for making HTTP requests.
- Line 2: Setting Axios to send requests with credentials.
- Line 3: Base URL for the API.
- Line 5 - 13: Function to fetch all todos from the server.
    - Making a GET request to the server to fetch todos.
    - Destructuring 'data' from the response object.
    - Logging fetched data.
    -  Setting the fetched todos using the provided state setter function.
    -  Handling errors.
- Line 5 - 13: Function to add a new todo to the server
    - Making a POST request to the server to add a new todo.
    -  Sending the text as data in the request body.
    - Handling the response data.
    - Logging the response data.
    - Clearing the input text field.
    -  Refreshing the list of todos after addition
    - Handling errors
- Line 24 - 30: Function to delete a todo from the server.
    -  Making a POST request to the server to delete a todo.
    -  Sending the todo ID as data in the request body.
    -  Handling the response data.
    -  Refreshing the list of todos after deletion.
    -  Handling errors
- Line 42: Exporting the functions for external use.
```javascript
1 import axios from 'axios';
2 axios.defaults.withCredentials = true;
3 const baseUrl = "https://mern-todolist-v2.vercel.app/";
4
5 const getAllToDo = (setToDo)=>{
6    axios
7    .get(baseUrl)
8    .then(({data})=>{
9        console.log('data --->', data);
10        setToDo(data)
11    })
12    .catch((err)=>console.log(err))
13 }
14 const addToDo = (text, setText, setToDo)=>{
15    axios.post(`${baseUrl}/save`, {text})
16    .then((data)=>{
17        console.log(data);
18        setText("");
19        getAllToDo(setToDo);
20    })
21    .catch((err)=>console.log(err))
22 }
23
24 const deleteTodo = (_id, setToDo)=>{
25    axios.post(`${baseUrl}/delete`, {_id})
26    .then((data)=>{
27        getAllToDo(setToDo);
28    })
29    .catch((err)=>console.log(err))
30 }
31
32
33 export {getAllToDo, addToDo, deleteTodo};
```