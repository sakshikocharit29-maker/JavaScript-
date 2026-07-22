# JavaScript-
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Weather Dashboard</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<div class="container">
    <h1>🌤 Weather Dashboard</h1>

    <div class="search-box">
        <input type="text" id="cityInput" placeholder="Enter City Name">
        <button id="searchBtn">Search</button>
    </div>

    <div id="weatherCard" class="weather-card">
        <h2 id="cityName">City Name</h2>

        <div class="weather-info">
            <p><strong>🌡 Temperature:</strong> <span id="temp">--</span> °C</p>

            <p><strong>💧 Humidity:</strong> <span id="humidity">--</span> %</p>

            <p><strong>🌬 Wind Speed:</strong> <span id="wind">--</span> m/s</p>

            <p><strong>☁ Weather:</strong> <span id="condition">--</span></p>
        </div>

        <p id="error" class="error"></p>
    </div>
</div>

<script src="script.js"></script>

</body>
</html>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, Helvetica, sans-serif;
}

body{
    background:linear-gradient(135deg,#74ebd5,#ACB6E5);
    display:flex;
    justify-content:center;
    align-items:center;
    min-height:100vh;
}

.container{
    width:90%;
    max-width:420px;
    background:#fff;
    padding:25px;
    border-radius:15px;
    box-shadow:0 10px 25px rgba(0,0,0,0.2);
    text-align:center;
}

h1{
    color:#333;
    margin-bottom:20px;
}

.search-box{
    display:flex;
    gap:10px;
    margin-bottom:20px;
}

.search-box input{
    flex:1;
    padding:10px;
    border:2px solid #4CAF50;
    border-radius:8px;
    font-size:16px;
    outline:none;
}

.search-box button{
    padding:10px 15px;
    background:#4CAF50;
    color:white;
    border:none;
    border-radius:8px;
    cursor:pointer;
    transition:0.3s;
}

.search-box button:hover{
    background:#388E3C;
}

.weather-card{
    background:#f8f8f8;
    padding:20px;
    border-radius:10px;
}

.weather-card h2{
    margin-bottom:15px;
    color:#222;
}

.weather-info p{
    margin:10px 0;
    font-size:18px;
}

.error{
    color:red;
    margin-top:15px;
    font-weight:bold;
}

/* Mobile Responsive */
@media(max-width:600px){

.search-box{
    flex-direction:column;
}

.search-box button{
    width:100%;
}

.weather-info p{
    font-size:16px;
}

}
const apiKey = "YOUR_API_KEY";

const cityInput = document.getElementById("cityInput");
const searchBtn = document.getElementById("searchBtn");

const cityName = document.getElementById("cityName");
const temp = document.getElementById("temp");
const humidity = document.getElementById("humidity");
const wind = document.getElementById("wind");
const condition = document.getElementById("condition");
const error = document.getElementById("error");

// Search button
searchBtn.addEventListener("click", getWeather);

// Press Enter to search
cityInput.addEventListener("keypress", function (e) {
    if (e.key === "Enter") {
        getWeather();
    }
});

async function getWeather() {
    const city = cityInput.value.trim();

    if (city === "") {
        showError("Please enter a city name.");
        return;
    }

    error.textContent = "";

    try {
        const response = await fetch(
            `https://api.openweathermap.org/data/2.5/weather?q=${city}&appid=${apiKey}&units=metric`
        );

        if (!response.ok) {
            throw new Error("City not found!");
        }

        const data = await response.json();

        // Update UI
        cityName.textContent = `${data.name}, ${data.sys.country}`;
        temp.textContent = data.main.temp;
        humidity.textContent = data.main.humidity;
        wind.textContent = data.wind.speed;
        condition.textContent = data.weather[0].description;

    } catch (err) {
        showError(err.message);
    }
}

function showError(message) {
    error.textContent = message;

    cityName.textContent = "City Name";
    temp.textContent = "--";
    humidity.textContent = "--";
    wind.textContent = "--";
    condition.textContent = "--";
}
