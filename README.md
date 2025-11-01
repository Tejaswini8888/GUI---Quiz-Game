# 🧠 GUI Quiz App 

This project is a **Graphical Quiz Application** built using **Python** and **Tkinter**.  
It fetches random True/False questions from the **Open Trivia Database API** and displays them in a GUI.  
Users can answer using buttons, get instant color feedback, and see their score update in real time.

---

## 🚀 Features
- Fetches live questions from the [Open Trivia API](https://opentdb.com/api_config.php)
- Displays questions one by one in a clean Tkinter interface
- Color feedback (✅ Green for correct / ❌ Red for incorrect)
- Live score tracking
- Ends gracefully after all questions
- Demonstrates OOP concepts (multiple classes for logic and UI)

---

## 🧩 Project Structure
📁 quiz-app/\
│\
├── data.py # Fetches question data from the API\
├── question_model.py # Defines the Question class\
├── quiz_brain.py # Handles quiz logic and scoring\
├── ui.py # Tkinter-based GUI\
├── images/\
│ ├── true.png\
│ └── false.png\
└── README.md\



---

## ⚙️ Requirements
Before running, install dependencies:

pip install requests
## ▶️ How to Run
Make sure you have Python 3 installed.

Download or clone this repository.

Open the folder in your terminal or IDE.

Run:

python ui.py\
Enjoy your quiz! 🎉

## 🧠 Concepts Learned
Working with APIs (requests module)

Handling JSON data

Using the html module to unescape HTML entities

Tkinter GUI design with classes

Object-Oriented Programming (OOP)

Type hints and modular coding

## 📸 Output Preview
Displays True/False buttons

Shows score in the corner

Color feedback for each answer

Shows “End of Quiz” message when done

## 👩‍💻 Author

**Tejaswini Madarapu**\
B.Tech AI & ML | Python Enthusiast | Building Fun Projects 🚀\
[GitHub](https://github.com/Tejaswini8888)  
[LinkedIn](https://www.linkedin.com/in/tejaswini-madarapu-586176291/)