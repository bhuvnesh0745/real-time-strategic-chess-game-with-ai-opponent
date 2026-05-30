Real-Time Strategic Chess Game
===============================

A full-stack web-based chess game built with Django and JavaScript, featuring an AI opponent powered by the Minimax algorithm with Alpha-Beta Pruning.


FEATURES
---------
- Play on 1 Device — Two players on the same device
- Play with Friend — Multiplayer mode
- Play with Bot — Challenge an AI opponent
- Multiple Game Modes — Blitz, Bullet, and Rapid with real-time countdown timers
- Smart AI — Minimax algorithm with Alpha-Beta Pruning for intelligent move decisions
- Complete Chess Rules — Castling, En Passant, Pawn Promotion, and Stalemate detection
- Clean UI — Responsive design with a sidebar navigation


TECH STACK
-----------
Backend       : Python, Django
Frontend      : HTML, CSS, JavaScript
Database      : SQLite
AI Algorithm  : Minimax + Alpha-Beta Pruning
Auth          : Django Allauth


GETTING STARTED
----------------

Prerequisites:
  - Python 3.8+
  - Git

Installation:

  1. Clone the repository
     git clone https://github.com/your-username/Real-Time-Strategic-Chess-Game.git
     cd Real-Time-Strategic-Chess-Game

  2. Create and activate a virtual environment
     python -m venv .venv

     Windows:   .venv\Scripts\activate
     Mac/Linux: source .venv/bin/activate

  3. Install dependencies
     pip install django django-allauth channels

  4. Run migrations
     python manage.py migrate

  5. Start the server
     python manage.py runserver

  6. Open in browser
     Go to http://127.0.0.1:8000


PROJECT STRUCTURE
------------------
Real-Time-Strategic-Chess-Game/
|
|-- chess/           Django project config (urls, settings, wsgi)
|-- chess_game/      Main Django app (views, models, urls)
|   |-- templates/   HTML templates
|   |-- views.py     Page routing logic
|   |-- models.py    Database models
|   |-- urls.py      App URL patterns
|
|-- static/          Static files
|   |-- script.js    Homepage interaction logic
|   |-- bot.js       AI (Minimax + Alpha-Beta Pruning)
|   |-- evaluation.js Board evaluation for AI
|   |-- app2.js      2-player game logic
|   |-- blitz.js     Blitz mode logic
|   |-- bullet.js    Bullet mode logic
|   |-- styles.css   Main stylesheet
|
|-- manage.py        Django management script
|-- db.sqlite3       SQLite database


HOW THE AI WORKS
-----------------
The bot uses the Minimax Algorithm with Alpha-Beta Pruning:

  - Minimax: Simulates all possible moves and picks the best one by assuming
    both players play optimally.

  - Alpha-Beta Pruning: Skips branches that won't affect the final decision,
    making the AI faster and more efficient.

  - Board Evaluation: Scores each board position based on piece values
    and positions.

The AI logic is in static/bot.js and static/evaluation.js.


LICENSE
--------
This project is licensed under the MIT License. See the LICENSE file for details.


CONTRIBUTING
-------------
Pull requests are welcome! Feel free to open an issue for any bugs or feature suggestions.
