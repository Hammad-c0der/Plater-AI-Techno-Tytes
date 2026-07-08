# 🤖 Plater AI (Techno Tytes 2023)

> A Python-based command-line assistant built for the **Techno Tytes 2023 Competition**.

Plater AI is a scripted virtual assistant developed entirely in Python. It uses predefined commands to perform common tasks such as opening websites, searching Wikipedia, telling jokes, and managing user accounts through a simple authentication system.

> **Note:** Plater AI is a rule-based assistant. It does not use machine learning or large language models.

---

## ✨ Features

* 🔐 User Authentication

  * Sign Up
  * Log In
  * Change Password
  * Delete Account
* 🌐 Open websites directly from the terminal
* ▶️ Open YouTube and perform YouTube searches
* 🔍 Search Wikipedia and display summaries
* 😂 Generate random programming jokes
* 🌡️ Check the outside temperature via Google Search
* 💬 Interactive command-line interface
* 💾 Persistent user data stored in a JSON file

---

## 📂 Project Structure

```text
Plater-AI-Techno-Tytes/
│
├── main.py                  # Main assistant logic
├── log_in_sign_up.py        # User authentication system
├── users.json               # Stores user account data
└── README.md
```

---

## 🛠️ Built With

* Python 3
* JSON
* `webbrowser`
* `wikipedia`
* `pyjokes`
* `time`

---

## 📦 Installation

Clone the repository:

```bash
git clone https://github.com/your-username/Plater-AI-Techno-Tytes.git
```

Navigate to the project directory:

```bash
cd Plater-AI-Techno-Tytes
```

Install the required dependencies:

```bash
pip install wikipedia pyjokes
```

Run the application:

```bash
python main.py
```

> **Important:** Open only the AI project folder in your IDE. The project uses relative file paths to access `users.json`.

---

## 💬 Available Commands

| Command               | Description                           |
| --------------------- | ------------------------------------- |
| `hello`               | Greets the user                       |
| `how are you`         | Displays a response                   |
| `open youtube`        | Opens YouTube                         |
| `open google`         | Opens Google                          |
| `youtube search`      | Searches YouTube                      |
| `wikipedia`           | Searches Wikipedia                    |
| `website`             | Opens any website entered by the user |
| `joke`                | Displays a random programming joke    |
| `temperature outside` | Opens the current temperature search  |
| `instagram`           | Opens Instagram                       |
| `facebook`            | Opens Facebook                        |
| `change password`     | Updates the account password          |
| `delete account`      | Deletes the current account           |
| `bye` / `stop`        | Exits the assistant                   |

---

## 🔐 Authentication

User information is stored locally inside `users.json`.

Supported account operations include:

* Create an account
* Log in
* Change password
* Delete an account

---

## 📚 What I Learned

This project helped strengthen my understanding of:

* Python programming fundamentals
* Modular programming
* Functions
* File handling
* JSON data management
* Exception handling
* Command-line application development
* Working with third-party Python libraries

---





## 🏆 Techno Tytes 2023 Competition

This project was developed as part of the **Techno Tytes 2023 Competition**, showcasing Python programming, modular software design, and the implementation of a simple command-line virtual assistant.
