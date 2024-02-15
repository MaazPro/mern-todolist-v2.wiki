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