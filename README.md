
# AI Nutrition Assistant

**Data & Systems Engineering · ETSIT-UPM**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Generative AI](https://img.shields.io/badge/Generative_AI-8B5CF6?style=flat-square)
![Groq API](https://img.shields.io/badge/Groq_API-F55036?style=flat-square)

## Overview

Collaborative academic project focused on the development of an intelligent web application that integrates Large Language Models (LLMs) to provide personalised nutritional recommendations.

The application uses Python, Flask and the Groq API to generate nutrition plans adapted to each user's lifestyle, physical activity and dietary preferences.

## Project workflow

### 01 — User Data Collection

Interactive web interface designed to collect relevant user information:

- Age.
- Physical activity level.
- Food preferences.
- Dietary restrictions.

`HTML` `CSS` `User Input`

### 02 — Artificial Intelligence Integration

The collected information is processed by the Flask backend and transformed into a structured prompt. The Groq API connects the application to a Large Language Model to generate personalised responses.

`Python` `Groq API` `LLM` `Prompt Engineering`

### 03 — Personalised Nutrition Recommendations

The application generates and displays nutritional suggestions adapted to the user's profile, including:

- Estimated daily calorie requirements.
- Macronutrient distribution.
- Personalised daily meal plans.
- Healthy snack suggestions.
- Alternative food options.
- Recommendations based on physical activity.

`Flask` `Generative AI` `Dynamic Content`

## Project structure

| File | Description |
| --- | --- |
| `app.py` | Backend logic and AI model integration. |
| `templates/index.html` | Web interface and visual design. |
| `requirements.txt` | Required Python dependencies. |
| `README.md` | Project documentation. |

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/alejandracostag/Flask-AI-Nutrition-Assistant.git
cd Flask-AI-Nutrition-Assistant
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate the environment:

**Windows**

```bash
.\venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure the Groq API

Obtain an API key from the [Groq Console](https://console.groq.com/keys).

Create a `.env` file in the root directory:

```env
GROQ_API_KEY=your_api_key_here
```

**Important:** Never share your API key or upload your `.env` file to GitHub.

### 5. Run the application

```bash
python app.py
```

Open the following URL in your browser:

http://127.0.0.1:5000

## Technologies

- **Backend:** Python, Flask.
- **Frontend:** HTML, CSS.
- **Artificial Intelligence:** LLMs, Generative AI.
- **API Integration:** Groq API.
- **Environment Management:** Python-dotenv.

## Learning objectives

- Integration of Large Language Models into web applications.
- Backend development with Python and Flask.
- External API integration.
- Prompt engineering and response generation.
- Development of personalised AI-powered solutions.

---

*Academic project developed for educational purposes at the Universidad Politécnica de Madrid (UPM). AI-generated nutritional recommendations are not a substitute for professional dietary or medical advice.*
