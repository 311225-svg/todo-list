<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>我的待辦事項</title>
    <style>
        :root {
            --bg-color: #f4f7f6;
            --card-bg: #ffffff;
            --text-color: #333333;
            --primary-color: #5c67f2;
            --primary-hover: #4a54e1;
            --delete-color: #e74c3c;
            --delete-hover: #c0392b;
            --done-color: #aaa;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-color);
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .todo-container {
            background-color: var(--card-bg);
            padding: 30px;
            border-radius: 12px;
            box-shadow: 0 8px 24px rgba(0, 0, 0, 0.1);
            width: 100%;
            max-width: 450px;
        }

        h2 {
            margin-top: 0;
            margin-bottom: 20px;
            color: var(--primary-color);
            text-align: center;
        }

        .input-section {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
        }

        #todo-input {
            flex: 1;
            padding: 12px 16px;
            font-size: 16px;
            border: 2px solid #e0e0e0;
            border-radius: 8px;
            outline: none;
            transition: border-color 0.3s;
        }

        #todo-input:focus {
            border-color: var(--primary-color);
        }

        #add-btn {
            background-color: var(--primary-color);
            color: white;
            border: none;
            padding: 12px 20px;
            font-size: 16px;
            font-weight: bold;
            border-radius: 8px;
            cursor: pointer;
            transition: background-color 0.3s;
        }

        #add-btn:hover {
            background-color: var(--primary-hover);
        }

        .todo-list {
            list-style: none;
            padding: 0;
            margin: 0;
        }

        .todo-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 12px 16px;
            background-color: #f9f9f9;
            border-radius: 8px;
            margin-bottom: 10px;
            border-left: 4px solid var(--primary-color);
            transition: all 0.3s ease;
        }

        .todo-item.completed {
            border-left-color: var(--done-color);
            background-color: #f1f1f1;
        }

        .todo-item.completed .todo-text {
            text-decoration: line-through;
            color: var(--done-color);
        }

        .todo-text {
            flex: 1;
            cursor: pointer;
            word-break: break-all;
            padding-right: 10px;
            user-select: none;
        }

        .delete-btn {
            background-color: transparent;
            color: var(--delete-color);
            border: 1px solid var(--delete-color);
            padding: 6px 12px;
            border-radius: 6px;
            cursor: pointer;
            font-size: 14px;
            transition: all 0.3s;
        }

        .delete-btn:hover {
            background-color: var(--delete-color);
            color: white;
        }

        .empty-message {
            text-align: center;
            color: #999;
            margin-top: 20px;
            font-style: italic;
        }
    </style>
</head>
<body>

    <div class="todo-container">
        <h2>我的待辦事項</h2>
        
        <div class="input-section">
            <input type="text" id="todo-input" placeholder="新增一些任務吧..." autocomplete="off">
            <button id="add-btn">新增</button>
        </div>

        <ul id="todo-list" class="todo-list">
            </ul>
        
        <div id="empty-msg" class="empty-message">目前沒有任何任務！</div>
    </div>

    <script>
        const todoInput = document.getElementById('todo-input');
        const addBtn = document.getElementById('add-btn');
        const todoList = document.getElementById('todo-list');
        const emptyMsg = document.getElementById('empty-msg');

        let todos = JSON.parse(localStorage.getItem('todos')) || [];

        renderTodos();

        addBtn.addEventListener('click', addTodo);
        todoInput.addEventListener('keypress', function(e) {
            if (e.key === 'Enter') addTodo();
        });

        function addTodo() {
            const todoText = todoInput.value.trim();
            if (todoText === '') return alert('請輸入內容！');

            const newTodo = {
                id: Date.now(),
                text: todoText,
                completed: false
            };

            todos.push(newTodo);
            saveAndRender();
            todoInput.value = '';
            todoInput.focus();
        }

        function deleteTodo(id) {
            todos = todos.filter(todo => todo.id !== id);
            saveAndRender();
        }

        function toggleTodo(id) {
            todos = todos.map(todo => {
                if (todo.id === id) return { ...todo, completed: !todo.completed };
                return todo;
            });
            saveAndRender();
        }

        function saveAndRender() {
            localStorage.setItem('todos', JSON.stringify(todos));
            renderTodos();
        }

        function renderTodos() {
            todoList.innerHTML = '';
            if (todos.length === 0) {
                emptyMsg.style.display = 'block';
                return;
            }
            emptyMsg.style.display = 'none';

            todos.forEach(todo => {
                const li = document.createElement('li');
                li.className = `todo-item ${todo.completed ? 'completed' : ''}`;

                const textSpan = document.createElement('span');
                textSpan.className = 'todo-text';
                textSpan.textContent = todo.text;
                textSpan.addEventListener('click', () => toggleTodo(todo.id));

                const deleteBtn = document.createElement('button');
                deleteBtn.className = 'delete-btn';
                deleteBtn.textContent = '刪除';
                deleteBtn.addEventListener('click', () => deleteTodo(todo.id));

                li.appendChild(textSpan);
                li.appendChild(deleteBtn);
                todoList.appendChild(li);
            });
        }
    </script>
</body>
</html>
