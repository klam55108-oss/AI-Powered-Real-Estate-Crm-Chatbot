# ImobiBotBrasil

Chatbot system for real estate agents provided by Louis Virtual Assistant

## Requirements

- Python 3.8 or higher
- A modern web browser (Chrome, Firefox, Edge, etc.)

## Note!

- First, install Python 3.8 or higher on your computer.

- Install from the following website: https://www.python.org/downloads/
- Before starting the Python installation, select the "Add Python to PATH" option.

- Once the initial setup is complete, create an account on GROQ AI: https://groq.com/
- When generating an API key on GROQ AI, create a `.env` file in the project root.

- Copy the generated API key and paste it into the `.env` file.

- Enter `GROQ_API_KEY=Paste your API key here` on the first line. ## Dependencies

This system uses the following Python libraries: - Flask 3.1.0
- flask-cors 5.0.1
- mysql-connector-python 9.2.0
- python-dotenv 1.0.1
- requests 2.32.3
- and other dependencies listed in the `requirements.txt` file.

## Installing Dependencies

### Windows

1. Clone this repository.

2. Run the `setup.bat` file in the terminal (Enter --> ./setup.bat).

3. In the terminal, type `pip install flask flask-cors`.

4. Also type `pip install openai`.

5. Then type `pip install python-dotenv`.

6. Once the installation is complete, restart your device to ensure everything is working properly. 7. Wait for the dependency installation and database creation to complete.

5. Once the installation is complete, run the server using the command provided at the end of the installation.

###Linux/Mac

1. Clone or download this repository.

2. Run the installation script.

`bash
chmod +x setup.sh ./setup.sh

``

3. Wait for the required dependencies to be installed and the database to be created.

4. Once the installation is complete, start the server using the command provided at the end of the installation.

## System Initialization

First, you must create all properties in the database by running the following command:

```bash
# Windows (project root folder) `python backend\app\database.py`

# Linux/Mac (project root folder) `python backend/app/database.py`

```

Once the installation is complete, you can start the server using the following command:

```bash
# Windows (project root folder)
`python backend\app\main.py`

# Linux/Mac (project root folder)
`python backend/app/main.py`

You can access the system using the following address in a web browser:

http://localhost:8080

## Features

- User-friendly chat interface
- Attribute search using various conditions
- Result pagination
- Intelligent virtual assistant (Louis)

## System Architecture Project

ImobiBotBrazil/
├── backend/
│ ├── chatbot.py
│ ├── database.py
│ ├── imoveis.py
│ ├── main.py
│ └── requirements.txt
├── frontend/
│ ├── assets/
│ │ ├── images/
│ │ └── videos/
│ ├── scripts/
│ ├── styles/
│ └── index.html
├── setup.bat
├── setup.sh
└── README.md

```

## Problems Troubleshooting

If you encounter problems during installation:

1. Verify that Python is installed correctly.

2. Verify that the `requirements.txt` file exists in the `backend/` folder.

3. Verify that you have sufficient permissions to create and modify the file.

4. If you encounter a specific error, check the messages displayed while running the installation script.
