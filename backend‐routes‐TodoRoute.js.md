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
1 const {Router} = require("express");
2 const { getTodo, saveTodo, updateToDo, deleteToDo } = require("../controllers/TodoController");
3
4 const router = Router();
5
6 router.get('/',getTodo);
7 router.post('/save',saveTodo);
8 router.post('/update',updateToDo);
9 router.post('/delete',deleteToDo);
10
11 module.exports = router;
```