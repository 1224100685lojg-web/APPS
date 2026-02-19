<h1 align="center">🌐 Aplicaciones Web con APIs</h1>
<p align="center">
Proyecto desarrollado con Python y Flask | Consumo de 10 APIs externas
</p>

---

## 📘 Descripción

Este proyecto consiste en el desarrollo de 10 aplicaciones web utilizando diferentes APIs públicas.
Fue desarrollado con Flask y Python como parte de la unidad de Aplicaciones Web Orientadas a Servicios.

Cada aplicación consume una API distinta, procesa datos en formato JSON
y los renderiza dinámicamente en una interfaz web.

---

## 🛠 Tecnologías Utilizadas

- 🐍 Python 3.8+
- ⚡ Flask
- 🔗 Requests
- 🗄 SQLite
- 🔥 Firebase
- 🌍 APIs REST

---

## 🚀 Instalación

### 1️⃣ Clonar repositorio

```bash
git clone https://github.com/tu-usuario/unidad2-apis.git
cd unidad2-apis
```

### 2️⃣ Instalar dependencias

```bash
pip install -r requirements.txt
```

### 3️⃣ Ejecutar aplicación

```bash
python app.py
```

La aplicación se ejecutará en:

```
http://127.0.0.1:5000/
```

---

## 📂 Estructura del Proyecto

```
unidad2-apis/
│
├── app.py
├── requirements.txt
├── templates/
│   ├── index.html
│   ├── clima.html
│   └── peliculas.html
├── static/
│   └── img/
└── README.md
```

---

## 🌐 Aplicaciones Desarrolladas

| # | Aplicación | API Utilizada |
|---|------------|---------------|
| 1 | 🌦️ Sistema de Clima | OpenWeatherMap |
| 2 | 📍 Lugares Cercanos | Overpass API |
| 3 | 👽 Analizador de Reddit | Reddit JSON API |
| 4 | 🐙 Dashboard GitHub | GitHub API |
| 5 | 🗄 API REST con Base de Datos | SQLite |
| 6 | 💬 Chat en Tiempo Real | Firebase |
| 7 | 📚 Buscador de Libros | Google Books API |
| 8 | 💱 Conversor de Divisas | Exchange Rate API |
| 9 | 🎬 Buscador de Películas | TMDB API |
|10 | 🎵 Buscador de Música | Spotify Web API |

---

## 📸 Evidencias

### 🌦️ Clima
![Clima](./static/img/clima.png)

### 📍 Lugares
![Lugares](./static/img/lugares.png)

### 👽 Reddit
![Reddit](./static/img/reddit.png)

### 🐙 GitHub
![GitHub](./static/img/github.png)

*(Más evidencias dentro de la carpeta `/static/img/`)*

---

## 🔎 Ejemplo de Consumo de API

Ejemplo simplificado de cómo se realiza una consulta:

```python
import requests

url = "https://api.openweathermap.org/data/2.5/weather?q=Mexico&appid=API_KEY"
response = requests.get(url)
data = response.json()

print(data["weather"][0]["description"])
```

---

## 🎯 Objetivo del Proyecto

- Implementar consumo de APIs externas.
- Procesar respuestas en formato JSON.
- Integrar backend con frontend usando Flask.
- Aplicar conceptos de aplicaciones web orientadas a servicios.

---

## 🧠 Conclusión

Este proyecto demuestra la integración práctica de múltiples APIs REST
en aplicaciones web dinámicas, fortaleciendo habilidades en:

- Desarrollo Backend
- Consumo de servicios web
- Manejo de datos JSON
- Arquitectura Cliente-Servidor

---

✨ Proyecto desarrollado con fines académicos.
