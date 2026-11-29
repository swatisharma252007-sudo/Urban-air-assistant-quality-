
Urban-air-assistant-
It' s related to urban air quality...

<title>Urban Air Quality Assistant | Challenge 6</title> <script src="https://cdn.tailwindcss.com"></script>
🌫️ Urban Air Quality Assistant
Live AQI + AI Health Advice

Check AQI
--
PM2.5

-
PM10

-
NO2

-
🤖 AI Health Assistant
AI advice yaha aayega...

Ask AI
Data: OpenWeather Air Pollution API | AI: Gemini API

<script> const API_KEY = "PASTE_YOUR_OPENWEATHER_API_KEY"; const GEMINI_KEY = "PASTE_YOUR_GEMINI_API_KEY"; let currentData = null; async function getAQI(){ const city = document.getElementById('city').value; const geo = await fetch(`https://api.openweathermap.org/geo/1.0/direct?q=${city}&limit=1&appid=${API_KEY}`).then(r=>r.json()); if(!geo[0]){ alert("City not found"); return; } const {lat,lon,name} = geo[0]; const data = await fetch(`https://api.openweathermap.org/data/2.5/air_pollution?lat=${lat}&lon=${lon}&appid=${API_KEY}`).then(r=>r.json()); const d = data.list[0]; currentData = d; document.getElementById('result').classList.remove('hidden'); document.getElementById('cityName').innerText = name; const aqi = d.main.aqi; const labels = ["","Good","Fair","Moderate","Poor","Very Poor"]; const colors = ["","bg-green-500","bg-yellow-400","bg-orange-500","bg-red-500","bg-purple-600"]; const box = document.getElementById('aqiBox'); box.className = `w-24 h-24 rounded-2xl flex flex-col items-center justify-center font-bold text-2xl ${colors[aqi]}`; box.innerText = aqi; document.getElementById('aqiLabel').innerText = labels[aqi] + " Air Quality"; document.getElementById('pm25').innerText = d.components.pm2_5; document.getElementById('pm10').innerText = d.components.pm10; document.getElementById('no2').innerText = d.components.no2; document.getElementById('health').innerText = aqi<=2 ? "Safe for outdoor activities." : aqi==3 ? "Sensitive people should wear mask." : "Avoid outdoor exercise, wear N95 mask."; getAIAdvice(aqi, d.components); } async function getAIAdvice(aqi, comp){ const prompt = `User is in city with AQI ${aqi}, PM2.5 ${comp.pm2_5}, PM10 ${comp.pm10}. Give 3 line personalized health advice in simple Hinglish for general public, kids and asthma patients.`; const res = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent?key=${GEMINI_KEY}`, { method:"POST", headers:{"Content-Type":"application/json"}, body: JSON.stringify({contents:[{parts:[{text:prompt}]}]}) }).then(r=>r.json()); document.getElementById('aiAdvice').innerText = res.candidates?.[0]?.content?.parts?.[0]?.text || "AI advice load nahi hua, API key check karo."; } async function askAI(){ const q = document.getElementById('userQ').value; if(!q) return; document.getElementById('aiAdvice').innerText = "AI soch raha hai..."; getAIAdvice(currentData?.main?.aqi || 3, currentData?.components || {}); } </script># Urban-air-assistant-quality-
it' s very beneficial for urban society ...
