# ♟ LLM Chess Arena

An AI-powered Chess Web Application built using **HTML, CSS, and Vanilla JavaScript** with support for **Gemini AI integration** and a smart fallback chess AI.

## 🚀 Features

* Full playable chess game
* Legal chess move validation using `chess.js`
* Human vs AI gameplay
* Gemini AI integration support
* Fallback AI system when API is unavailable
* Move highlighting
* Check and checkmate detection
* Pawn promotion
* Castling support
* En passant support
* Move history tracking
* Captured pieces display
* Undo move functionality
* Flip board option
* Difficulty modes:

  * Easy
  * Medium
  * Hard
* Responsive dark-themed UI
* Single-file implementation

---

# 🧠 AI System

The application supports two AI modes:

## 1. Gemini AI Mode

If a Gemini API key is provided, the app sends the current board state (FEN notation) to Gemini and requests the best legal move.

Supported Gemini models:

* gemini-2.0-flash
* gemini-1.5-flash
* gemini-1.5-pro

## 2. Fallback AI Mode

If Gemini API is unavailable, the app automatically switches to an internal fallback AI that:

* Generates only legal moves
* Prefers captures and checks
* Supports multiple difficulty levels

---

# 🛠 Technologies Used

* HTML5
* CSS3
* Vanilla JavaScript
* chess.js

---

# 📦 Project Structure

This project is intentionally built inside a **single HTML file** for simplicity and portability.

Main sections:

* Chess board rendering
* Move validation
* AI system
* Gemini API integration
* Move history
* Promotion system
* Captured pieces tracking
* Responsive UI system

---

# ♟ Chess Rules Supported

* Legal piece movement
* Check detection
* Checkmate detection
* Stalemate
* Threefold repetition
* Insufficient material
* Castling
* En passant
* Pawn promotion
* Turn management

---

# 🚀 How to Run

## Option 1 — Open Locally

Simply open the HTML file in your browser.

## Option 2 — Live Server

Run using VS Code Live Server extension for better API handling.

---

# 🔑 Gemini API Setup

1. Get your Gemini API key from Google AI Studio
2. Paste the API key into the app
3. Select your Gemini model
4. Start playing

If no API key is provided, the app automatically uses fallback AI.

---

# 🎮 Controls

| Action     | Description                   |
| ---------- | ----------------------------- |
| New Game   | Starts a fresh game           |
| Undo Move  | Reverts last player + AI move |
| Flip Board | Changes board orientation     |
| Difficulty | Changes fallback AI strength  |

---

# 🌐 GitHub Repository

Repository Link:
https://github.com/Rohan-Magadum-Code/LLM-Chess-Arena

---

# 📚 Learning Outcomes

This project helped in learning:

* AI integration in frontend applications
* Chess engine integration
* Prompt engineering
* State management
* API handling
* Responsive UI development
* Real-time game logic

---

# 🔮 Future Improvements

* Stronger chess engine
* Drag-and-drop movement
* Multiplayer support
* Stockfish integration
* AI move evaluation
* Timers and chess clocks
* Game export/import
* Opening database

---

# 👨‍💻 Author

Rohan Magadum

---

# ⭐ Acknowledgements

* chess.js
* Google Gemini API
* Google Build with AI Workshop
* GeeksforGeeks
