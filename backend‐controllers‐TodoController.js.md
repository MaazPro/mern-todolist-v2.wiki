- Line 2: Importing the TodoModel from the models directory.
- Line 4 - 7:Function to handle GET request to retrieve all todos.
   - Fetch all todos from the database.
   - Send the fetched todos as a response.
- Line 9 - 18: Function to handle POST request to save a new todo.
   - Extracting the 'text' field from the request body.
   - Creating a new todo in the database with the extracted text.
   - Logging success message and the newly created todo.
   - Sending the newly created todo as a response.
- Line 19 - 25:Function to handle POST request to update an existing todo
   - Extracting the '_id' and 'text' fields from the request body
   - Finding the todo by its id and updating its text
- Line 27 - 33: Function to handle POST request to delete a todo.
   - Extracting the '_id' field from the request body.
   - Finding the todo by its id and deleting it

```javascript
1 // This file defines how the data will be saved in db
2 const TodoModel = require('../models/TodoModel');
3
4 module.exports.getTodo = async (req, res)=>{
5    const toDo = await TodoModel.find()
6    res.send(toDo)
7 }
8
9 module.exports.saveTodo = async (req, res)=>{
10    const {text} = await req.body
11    TodoModel
12    .create({text})
13    .then((data)=>{
14        console.log("Added Successfully...");
15        console.log(data);
16        res.send(data);
17    })
18 }
19 module.exports.updateToDo = async (req, res)=>{
20    const {_id, text} = await req.body
21    TodoModel
22    .findByIdAndUpdate(_id, {text})
23    .then(()=> res.send("Updated Successfully..."))
24    .catch((err) => console.log(err))
25 }
26
27 module.exports.deleteToDo = async (req, res)=>{
28    const {_id} = await req.body
29    TodoModel
30    .findByIdAndDelete(_id)
31    .then(()=> res.send("Deleted Successfully..."))
32    .catch((err) => console.log(err))
33 }
```