# Todd Vanover

AI Software Engineering Student at Maestro College (4.0 GPA) | Full-Stack & Python Developer

Building practical AI systems, REST APIs, and automation tools with Python, Flask, SQLAlchemy, PostgreSQL, Docker, HTML/CSS, and JavaScript.

---

### Completed & Featured Projects

* **[ai101-ticket-triage](https://github.com/toddvanover/ai101-ticket-triage)** — Hybrid ticket-routing system (Rule-based router `router.py` + Naive Bayes classifier `classifier.py` + human-in-the-loop escalation at 0.4 cutoff in `compare_models.py`), held-out test evaluation (`n=60`), web vs. mobile fairness audit (`audit_compare.py`), PII privacy scan, and responsible-use impact audit (`IMPACT.md`, `RESULTS.md`, `SUMMARY.md`). Final review: **100/100**.
* **AI Music Empire API (BE106 Capstone)** — Full-stack REST API built with Flask, PostgreSQL, Docker Compose, JWT authentication, CRUD with record ownership enforcement, and environment-based config (`os.environ.get()`). Final review appealed and raised **89 → 95**.

---

### Class-by-Class Work & Troubleshooting Logs

#### Python & Software Engineering (`PY101–PY104`)
* **Built:**
  * **PY101:** Ancient Temple text-based game (PIN entry, path selection, weight-balancing puzzles), interactive grocery receipt calculator (float formatting & input validation), and temperature/metric conversion tools.
  * **PY102:** Hero loot challenge (`collections.deque` queues vs. stacks), score-sorting & performance analyzer, dictionary-based warehouse inventory tracker, and algorithmic tournament manager.
  * **PY103:** Modular `GameCharacter` blueprint class (OOP encapsulation & constructors) and Object-Oriented Talent Arena simulation.
  * **PY104:** Relational data manager (students & courses), study-notes parser, recursive cross-platform PDF lesson merger (Windows/macOS paths), and local Git study-group backup sync script.
* **Issues Seen → How I Fixed Them:**
  * `NameError` / typos (`Pyhon`, `calcucate`, uninitialized `result`) → initialized variables properly and corrected spelling.
  * `TypeError` on string/number concatenation → fixed with `int()` casting and f-strings.
  * Boolean operator typo (`adn`) → corrected to `and`.
  * Off-by-one and list aliasing logic bugs → traced state with `print()` and verified with `assert`.
  * PY103 constructor errors → debugged `__init__` parameter setup and object initialization.

#### Frontend Web Development (`FE101–FE102`)
* **Built:**
  * **FE101 (Modern JS & TypeScript):** Python-to-JavaScript transition labs, JS objects/loops, async programming (`Promise` / `async`/`await`), and TypeScript static typing.
  * **FE102 (Interactive UIs with React):** Local web setup, debugging practice app, polished to-do list with item counter, course landing page, JSX function components, props/state, form validation, and `useEffect` data fetching.
* **Issues Seen → How I Fixed Them:**
  * Broken file paths → audited and corrected relative paths so scripts and assets loaded.
  * DOM selector mismatches → inspected elements in DevTools and fixed selector/type mismatches.
  * CSS typos (camelCase/property names) → caught and verified fixes live in browser DevTools Console.

#### Backend & Databases (`BE101–BE106`)
* **Built:**
  * **BE101–BE104:** RESTful routing, input validation, SQLite/PostgreSQL with Flask-SQLAlchemy, migrations, password hashing (`generate_password_hash` / `check_password_hash`), `/register` (`201`/`409`), `/login` (`401` with generic errors), and JWT token decorators with expiry.
  * **BE105:** Split monolith into microservices with service-to-service auth, concurrent async calls (`asyncio` + `httpx`), RBAC, SimpleCache, and rate limiting.
  * **BE106:** Containerized AI Music Empire API (Flask, PostgreSQL, Docker Compose, JWT auth, ownership-enforced CRUD).
* **Issues Seen → How I Fixed Them:**
  * Docker database networking → replaced `localhost` URLs with Docker Compose service names.
  * Production binding → bound Gunicorn to all interfaces (`0.0.0.0`) inside Docker.
  * BE106 grading rubric discrepancy → documented Docker Compose steps, feature branch, and Question 3 route handling to raise score from **89 → 95**.

#### AI Concepts & Math Foundations (`AI101`)
* **Built:** Deterministic rule-based router (`router.py`), BFS maze search, bag-of-words & cosine similarity, Naive Bayes classifier (`classifier.py`), hybrid escalation system (`compare_models.py`), web vs. mobile fairness audit (`audit_compare.py`), PII scan, `IMPACT.md`, and `SUMMARY.md`.
* **Issues Seen → How I Fixed Them:**
  * Missing 240-ticket dataset → cloned official course repo to restore `data/tickets.csv` and `data/test_tickets.csv`.
  * Route coverage & dataset mismatch → refined coverage checks in `router.py` and updated the build dataset.
  * Feature branch requirement → updated README and pushed to `my-work` to match course requirements.

---

### Links
* Portfolio: https://toddvanover.tech
* Contact: toddvanover8633@gmail.com
