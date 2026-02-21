# 🌦️ Flask Weather App

Welcome to the **Flask Weather App**! Instantly check the weather for any city, with a beautiful UI and fast responses. Powered by Flask, OpenWeatherMap, and Waitress.

---

## 🚀 Features
- Search weather by city name
- Friendly error handling for unknown cities
- Responsive web UI (custom CSS)
- Powered by OpenWeatherMap API
- Runs with Waitress or Flask dev server

---

## 🛠️ Setup & Run

1. **Clone the repo**
2. **Install dependencies**
	```bash
	pip install -r requirements.txt
	```
3. **Add your OpenWeatherMap API key**
	- Create a `.env` file in the project root:
	  ```env
	  API_KEY=your_openweathermap_api_key
	  ```
4. **Start the server**
	- Recommended (virtualenv):
	  ```bash
	  .venv\Scripts\python.exe server.py
	  ```
	- Or (system Python):
	  ```bash
	  python server.py
	  ```
5. **Open your browser**
	- Go to: [http://127.0.0.1:8081/](http://127.0.0.1:8081/)

---

## 🖼️ Screenshots

![Weather Example](static/screenshots/weather-2026-02-21%20133946.png)
![City Not Found](static/screenshots/city_not_found.png)

---

## 📁 Project Structure
```
flask_learn/
├── server.py
├── weather.py
├── requirements.txt
├── static/
│   └── styles/
│       └── style.css
├── templates/
│   ├── index.html
│   ├── weather.html
│   └── city-not-found.html
└── __pycache__/
```

---

## 💡 Tips
- If you see errors about missing `waitress`, just install it or use Flask's built-in server.
- API key issues? Double-check your `.env` file.
- Want to customize? Edit `style.css` for your own look!

---

## 📝 License
MIT License. Use, modify, and share freely!

---

## ✨ Credits
- [Flask](https://flask.palletsprojects.com/)
- [OpenWeatherMap](https://openweathermap.org/)
- [Waitress](https://docs.pylonsproject.org/projects/waitress/en/latest/)

---

> Made with ❤️ for learning and weather lovers!