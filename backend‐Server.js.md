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
1 const express = require("express");
2 const mongoose = require("mongoose");
3 const cors = require("cors");
4 const routes = require("./routes/TodoRoute");
5
6 require("dotenv").config();
7
8 const app = express();
9 const PORT = process.env.port || 5000;
10
11 app.use(express.json());
12 app.use(cors());
13 app.use(
14  cors({
15    origin: ["https://mern-todolist-v2.vercel.app","*"],
16    methods: ["GET", "POST", "PUT", "DELETE"],
17    allowedHeaders: ["Content-Type"],
18  })
19 );
20
21 mongoose
22  .connect(
23    "mongodb+srv://root:1234@cluster0.bvwk0lr.mongodb.net/ToDoApp?retryWrites=true&w=majority"
24  )
25  .then(() => console.log("Connected to MongoDB"))
26  .catch((err) => console.log(err));
27
28 app.use(routes);
29
30 app.listen(PORT, () => console.log(`Listening on ${PORT}`));
```