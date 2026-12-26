
# AI Nutrition Assistant

**Data & Systems Engineering · ETSIT-UPM**

![Python](https://img.shields.io/badge/Python-527FA6?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-424B57?style=for-the-badge&logo=flask&logoColor=white)
![Generative AI](https://img.shields.io/badge/Generative_AI-A18BC4?style=for-the-badge)
![Groq API](https://img.shields.io/badge/Groq_API-DB927B?style=for-the-badge)
![HTML5](https://img.shields.io/badge/HTML5-D5A08B?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-7E9DBF?style=for-the-badge&logo=css&logoColor=white)

## Overview

Collaborative academic project focused on the integration of Generative Artificial Intelligence into web applications.

The application uses Python, Flask and the Groq API to generate personalised nutritional recommendations based on the user's age, physical activity, food preferences and dietary restrictions.

The main objective is to explore how Large Language Models (LLMs) can be integrated into web applications to develop intelligent and personalised solutions.

## Application Preview

<p align="center">
  <img src="nutrition-preview.webp" alt="AI Nutrition Assistant Interface" width="800">
</p>

## Project workflow

### 📁 01 — User Profile

Collection of user information through an interactive web interface, including:

- Age.
- Physical activity level.
- Food preferences.
- Dietary restrictions.

![HTML](https://img.shields.io/badge/HTML-B39BC8?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-B39BC8?style=flat-square&logo=css&logoColor=white)
![User Input](https://img.shields.io/badge/User_Input-B39BC8?style=flat-square)

### 📁 02 — AI Integration

The collected information is processed by the Flask backend and transformed into a structured prompt.

The application connects to a Large Language Model through the Groq API to generate nutritional recommendations adapted to the user's profile.

![Python](https://img.shields.io/badge/Python-7E9DBF?style=flat-square&logo=python&logoColor=white)
![Groq API](https://img.shields.io/badge/Groq_API-7E9DBF?style=flat-square)
![LLM](https://img.shields.io/badge/LLM-7E9DBF?style=flat-square)
![Prompt Engineering](https://img.shields.io/badge/Prompt_Engineering-7E9DBF?style=flat-square)

### 📁 03 — Personalised Nutrition Plan

Generation and presentation of personalised nutritional suggestions, including:

- Estimated daily calorie requirements.
- Macronutrient distribution.
- Personalised daily meal plans.
- Dietary alternatives.
- Activity-based recommendations.
- Healthy snack suggestions.

![Flask](https://img.shields.io/badge/Flask-8EAD95?style=flat-square&logo=flask&logoColor=white)
![Generative AI](https://img.shields.io/badge/Generative_AI-8EAD95?style=flat-square)
![Markdown](https://img.shields.io/badge/Markdown-8EAD95?style=flat-square&logo=markdown&logoColor=white)
![Dynamic Content](https://img.shields.io/badge/Dynamic_Content-8EAD95?style=flat-square)

## Project structure

| File | Description |
| --- | --- |
| `app.py` | Backend application and AI integration. |
| `templates/index.html` | User interface and visual design. |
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

Activate the virtual environment:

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

### 4. Configure the API key

Obtain your own API key from the [Groq Console](https://console.groq.com/keys).

Create a `.env` file in the root directory and add your API key:

```env
GROQ_API_KEY=your_api_key_here
```

> Keep your API key private. The `.env` file must never be uploaded to GitHub.

### 5. Run the application

```bash
python app.py
```

Open the application in your browser:

[http://127.0.0.1:5000](http://127.0.0.1:5000)

## Technologies

| Category | Technologies |
| --- | --- |
| Backend | Python · Flask |
| Frontend | HTML · CSS |
| Artificial Intelligence | Generative AI · LLMs |
| API Integration | Groq API |
| AI Interaction | Prompt Engineering |
| Environment Management | Python-dotenv |

## Learning objectives

- Integration of Large Language Models into web applications.
- Backend development using Python and Flask.
- External API integration and management.
- Prompt engineering and AI-generated responses.
- Development of personalised AI-powered solutions.
- Design of interactive web interfaces.

---

**Universidad Politécnica de Madrid · ETSIT**

*Academic project developed for educational purposes. AI-generated nutritional recommendations do not replace professional medical or dietary advice.*
