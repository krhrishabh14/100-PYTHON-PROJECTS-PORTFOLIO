# 100 Python Projects: From Beginner to Advanced

A curated collection of **100 Python projects** organized into four tiers—from core scripting and automation to hardware/IoT telemetry and AI/systems architecture.

[![Python](https://img.shields.io/badge/Python-100%25-3776AB?logo=python&logoColor=white)](https://github.com/krhrishabh14/100-PYTHON-PROJECTS-PORTFOLIO/search?l=python)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/krhrishabh14/100-PYTHON-PROJECTS-PORTFOLIO/blob/main/LICENSE)

---

> **Note:** these are short practice scripts. Many, especially in the hardware and advanced tiers, are starter outlines that show the idea rather than full implementations.

## Repository Structure

| Folder | Tier | Focus |
| :--- | :--- | :--- |
| [`BEGINEERS/`](https://github.com/krhrishabh14/100-PYTHON-PROJECTS-PORTFOLIO/tree/main/BEGINEERS) | **Beginner (1–25)** | Core syntax, CLI tools, string/file manipulation, standard library |
| [`INTERMEDIATE/`](https://github.com/krhrishabh14/100-PYTHON-PROJECTS-PORTFOLIO/tree/main/INTERMEDIATE) | **Intermediate (26–50)** | APIs, GUIs, scraping, SQLite, automation, FastAPI |
| [`Hardware_IoT/`](https://github.com/krhrishabh14/100-PYTHON-PROJECTS-PORTFOLIO/tree/main/Hardware_IoT) | **Hardware & IoT (51–75)** | Serial/I2C/SPI/CAN buses, BMS telemetry, ESP32/RPi, DAQ & bench tools |
| [`ADVANCED/`](https://github.com/krhrishabh14/100-PYTHON-PROJECTS-PORTFOLIO/tree/main/ADVANCED) | **Advanced (76–100)** | Async/WebSockets, ML/NLP, distributed queues, compilers, security |
| [`.github/workflows/`](https://github.com/krhrishabh14/100-PYTHON-PROJECTS-PORTFOLIO/tree/main/.github/workflows) | **CI** | Automated Python checks (`python-app.yml`) |

---

## Project Tracks

### 🟢 Beginner: Core Mechanics & Scripting (1–25)
1. *Number Guesser* — CLI game with higher/lower hints
2. *Mad Libs Generator* — String formatting & user input
3. *Password Generator* — Secure random generation (`secrets`)
4. *Dice Simulator* — Multi-dice outcomes
5. *Hangman* — Terminal word game
6. *Tic-Tac-Toe* — 2-player 2D array game
7. *To-Do List (CLI)* — Text-file persistence
8. *Unit Converter* — Dictionary-based conversions
9. *Basic Calculator* — Core arithmetic functions
10. *Countdown Timer* — Terminal timer (`time`)
11. *Alarm Clock* — Scheduled alerts
12. *Word Counter* — File frequency counts
13. *Palindrome Checker* — Symmetry checks
14. *Fibonacci Generator* — Recursive & iterative sequences
15. *BMI Calculator* — Weight/height logic
16. *Magic 8-Ball* — Randomized responses
17. *File Renamer* — Batch renaming (`os`)
18. *Directory Scanner* — File types & sizes
19. *Currency Converter* — Exchange-rate HTTP requests
20. *Desktop Notifier* — OS notifications (`plyer`)
21. *QR Code Generator* — Text/URL to image (`qrcode`)
22. *Text-to-Speech Script* — Audio output (`pyttsx3`)
23. *Wikipedia Fetcher* — Article lookup & summary
24. *Rock, Paper, Scissors* — Conditional CLI game
25. *Caesar Cipher* — Basic text cipher

### 🟡 Intermediate: Web, Data & Automation (26–50)
1. *Weather App* — API + Tkinter GUI
2. *Expense Tracker* — CRUD with SQLite
3. *Personal Blog* — Flask or Django routing
4. *URL Shortener* — Hash redirects
5. *Amazon Price Scraper* — Tracking with BeautifulSoup
6. *Automated Emailer* — Reports via `smtplib`
7. *Bulk Image Resizer* — Batch processing (`Pillow`)
8. *Pomodoro Timer* — GUI intervals
9. *Reddit Bot* — Keyword automation (`PRAW`)
10. *Discord Bot* — Commands & moderation (`discord.py`)
11. *PDF Merger* — Combine PDFs (`PyPDF2`)
12. *CSV to JSON Converter* — Ingestion formatting
13. *System Resource Monitor* — CPU/RAM dashboard (`psutil`)
14. *Typing Speed Tester* — WPM terminal/GUI
15. *Password Manager* — Local crypto storage (`cryptography`)
16. *Markdown to HTML Converter* — Structure parsing
17. *Music Player* — Audio GUI (`pygame`)
18. *Flashcard App* — Spaced repetition
19. *Web Crawler* — Static link/text indexing
20. *API Rate Limiter* — Function decorators
21. *Stock Price Dashboard* — Public market data & plots
22. *Automated File Sorter* — Downloads cleanup by extension
23. *Habit Tracker API* — REST endpoints (`FastAPI`)
24. *Sudoku Solver* — Backtracking solver
25. *Maze Generator* — DFS visualization

### 🟠 Hardware, Electronics & IoT (51–75)
1. *Arduino Serial Monitor* — Logging & plotting (`pyserial`)
2. *Battery Charge/Discharge Logger* — BMS voltage/temp parsing
3. *Raspberry Pi Weather Station* — I2C/SPI sensors (e.g., BME280)
4. *MicroPython LED Controller* — Blink & PWM on ESP32
5. *Oscilloscope Waveform Plotter* — PyVISA + Matplotlib
6. *IoT Battery Capacity Estimator* — mAh integration from logs
7. *Automated Multimeter Reader* — SCPI bench commands
8. *Relay Switch Controller* — RPi GPIO automation
9. *Sensor Data Dashboard* — Live Streamlit plots
10. *Motor Control API* — Step/direction stepper commands
11. *Thermal Camera Matrix Fetcher* — I2C arrays (e.g., MLX90640)
12. *Logic Analyzer Parser* — CSV signal anomaly checks
13. *RFID Attendance System* — RC522 + SQLite
14. *Li-ion Voltage Alerter* — Sub-3.0V cell webhooks
15. *MQTT Message Broker Client* — Pub/sub telemetry
16. *Bluetooth LE Device Scanner* — Beacon logging (`bleak`)
17. *I2C EEPROM Flasher* — External memory read/write
18. *CAN Bus Sniffer* — Frame decoding (`python-can`)
19. *PCB Component Tracker* — Lab inventory DB
20. *Automated Test Equipment (ATE)* — Pass/fail board sequencing
21. *Solar Efficiency Tracker* — Lux vs. panel output
22. *PID Controller Simulation* — Thermal tuning visualization
23. *Web-based Oscilloscope* — Serial streaming over WebSockets
24. *Capacitance Meter Script* — RC time constants from DAQ
25. *Hardware Watchdog Daemon* — Ping & relay power-cycle

### 🔴 Advanced: AI, Systems & Architecture (76–100)
1. *Real-Time Chat Server* — WebSockets & `asyncio`
2. *E-Commerce API* — Stripe, auth & cart backend
3. *Microservices Network* — Dockerized Flask + gRPC
4. *Object Tracking Camera* — OpenCV target tracking
5. *Sentiment Classifier* — Review NLP (`scikit-learn`)
6. *Credit Card Fraud Detection* — Anomaly models (`Pandas`)
7. *Distributed Task Queue* — Mini Celery with Redis
8. *Packet Sniffer* — Header/payload inspection (`Scapy`)
9. *Automated Trading Bot* — Indicator-based paper trades
10. *Blockchain Prototype* — PoW & chained hashing
11. *CI/CD Pipeline Script* — Automated lint/test/deploy
12. *Face Recognition System* — `dlib` + OpenCV
13. *Spam Email Filter* — Naive Bayes classifier
14. *Recommendation Engine* — Collaborative filtering
15. *Data Pipeline (ETL)* — Scraping & warehousing (`Apache Airflow`)
16. *Steganography Tool* — Pixel-level payload hiding
17. *Web Application Firewall (WAF)* — SQLi request inspection
18. *Genetic Algorithm* — Evolutionary optimization
19. *Chess Engine* — Minimax + Alpha-Beta pruning
20. *Audio Frequency Visualizer* — WAV spectrograms (`librosa`)
21. *Cryptocurrency Price Predictor* — LSTM (`TensorFlow`/`Keras`)
22. *Custom Language Compiler* — Lexer, parser & interpreter
23. *GraphQL API* — Nested queries (`Graphene`)
24. *Peer-to-Peer File Sharing* — Chunked sockets
25. *AI-Powered Code Reviewer* — Automated PR critique via LLM API

---

## Quick Start

```bash
git clone https://github.com/krhrishabh14/100-PYTHON-PROJECTS-PORTFOLIO.git
cd 100-PYTHON-PROJECTS-PORTFOLIO
python ADVANCED/85_blockchain_prototype.py
```

## Author

* **[Hrishabh Kumar](https://github.com/krhrishabh14)** — [Activity](https://github.com/krhrishabh14/100-PYTHON-PROJECTS-PORTFOLIO/activity) · [MIT License](https://github.com/krhrishabh14/100-PYTHON-PROJECTS-PORTFOLIO/blob/main/LICENSE)
