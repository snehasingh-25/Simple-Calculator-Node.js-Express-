# 🧮 Simple Calculator (Node.js + Express)

A basic calculator web app that performs addition, subtraction, multiplication, and division using an Express.js backend and plain HTML/CSS frontend.

---

## 🚀 Features

- ✅ Add, Subtract, Multiply, and Divide two numbers
- ✅ Simple HTML user interface
- ✅ Backend built using Express.js
- ✅ Frontend served from the `/public` folder

---

## 🧠 How It Works

* `index.html` provides the user interface.

* The JavaScript in `index.html` sends fetch requests to the backend:

  * ➕ `/add?a=5&b=3`
  * ➖ `/subtract?a=5&b=3`
  * ✖️ `/multiply/5/3`
  * ➗ `/divide?a=6&b=2`

* Express handles each route, calculates the result, and sends it back to be displayed in the browser.

---

## 🧑‍💻 Technologies Used

* [Node.js](https://nodejs.org/)
* [Express.js](https://expressjs.com/)
* HTML5
* CSS3
* JavaScript (Fetch API)

---


