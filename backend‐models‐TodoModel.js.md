```javascript
1 const mongoose = require('mongoose')
2
3 const todoSchema = new mongoose.Schema(
4    {
5        text:{
6            type: String,
7            require: true
8        }
9    }
10 )
11
12 module.exports = mongoose.model('ToDo', todoSchema)
```