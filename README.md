# apex-internship-task--2
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Internship Task Project</title>

<style>
/* ---------- GLOBAL STYLE ---------- */
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f4f6f9;
}

header {
    background: #2c3e50;
    color: white;
    padding: 15px;
    text-align: center;
}

/* ---------- FLEXBOX NAVIGATION ---------- */
nav {
    display: flex;
    justify-content: center;
    background: #34495e;
}

nav a {
    color: white;
    padding: 14px 20px;
    text-decoration: none;
}

nav a:hover {
    background: #1abc9c;
}

/* ---------- GRID LAYOUT ---------- */
.container {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 20px;
    padding: 20px;
}

/* ---------- CARD STYLE ---------- */
.card {
    background: white;
    padding: 20px;
    border-radius: 8px;
    box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}

/* ---------- FORM STYLE ---------- */
input, button {
    width: 100%;
    padding: 10px;
    margin: 8px 0;
}

button {
    background: #1abc9c;
    color: white;
    border: none;
    cursor: pointer;
}

button:hover {
    background: #16a085;
}

.error {
    color: red;
    font-size: 14px;
}

/* ---------- TODO LIST ---------- */
ul {
    list-style: none;
    padding: 0;
}

li {
    padding: 8px;
    background: #ecf0f1;
    margin-top: 5px;
    display: flex;
    justify-content: space-between;
}

/* ---------- RESPONSIVE ---------- */
@media (max-width: 768px) {
    .container {
        grid-template-columns: 1fr;
    }
}
</style>
</head>
<body>

<header>
    <h1>Web Development Internship Project</h1>
</header>

<nav>
    <a href="#">Home</a>
    <a href="#">Contact</a>
    <a href="#">To-Do</a>
</nav>

<div class="container">

    <!-- CONTACT FORM -->
    <div class="card">
        <h2>Contact Form</h2>
        <form id="contactForm">
            <input type="text" id="name" placeholder="Enter Name">
            <input type="email" id="email" placeholder="Enter Email">
            <button type="submit">Submit</button>
            <p id="formError" class="error"></p>
        </form>
    </div>

    <!-- TODO LIST -->
    <div class="card">
        <h2>To-Do List</h2>
        <input type="text" id="taskInput" placeholder="Enter Task">
        <button onclick="addTask()">Add Task</button>
        <ul id="taskList"></ul>
    </div>

</div>

<script>
// ---------- FORM VALIDATION ----------
document.getElementById("contactForm").addEventListener("submit", function(e) {
    e.preventDefault();

    let name = document.getElementById("name").value.trim();
    let email = document.getElementById("email").value.trim();
    let error = document.getElementById("formError");

    if (name === "" || email === "") {
        error.textContent = "All fields are required!";
        return;
    }

    let emailPattern = /^[^ ]+@[^ ]+\.[a-z]{2,3}$/;
    if (!email.match(emailPattern)) {
        error.textContent = "Enter a valid email!";
        return;
    }

    error.style.color = "green";
    error.textContent = "Form submitted successfully!";
});

// ---------- TODO LIST ----------
function addTask() {
    let taskInput = document.getElementById("taskInput");
    let taskValue = taskInput.value.trim();

    if (taskValue === "") return;

    let li = document.createElement("li");
    li.textContent = taskValue;

    let removeBtn = document.createElement("button");
    removeBtn.textContent = "X";
    removeBtn.style.width = "40px";
    removeBtn.onclick = function() {
        li.remove();
    };

    li.appendChild(removeBtn);
    document.getElementById("taskList").appendChild(li);

    taskInput.value = "";
}
</script>

</body>
</html>
