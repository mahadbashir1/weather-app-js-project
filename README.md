# Weather App

A simple and interactive Weather Application built with HTML, CSS, and Vanilla JavaScript.

## Features

- **Your Weather:** Automatically detects your location (with permission) and displays current weather conditions such as temperature, wind speed, humidity, and cloudiness.
- **Search Weather:** Allows you to search for the weather in any city around the world.
- **Responsive Design:** Clean and appealing user interface.

## How it Works

The application uses the **OpenWeatherMap API** to fetch real-time weather data. 
- It features two main tabs: "Your Weather" and "Search Weather".
- On loading, it checks `sessionStorage` for existing coordinates. If not found, it prompts for Geolocation access.
- When you grant access, it uses the browser's Geolocation API to find your latitude and longitude, fetches the weather data from the API, and displays it.
- In the "Search Weather" tab, it takes the city name from the input field and makes an API call to get weather data for that city.

## Technologies Used

- HTML5
- CSS3
- JavaScript (ES6+ async/await, Fetch API)
- OpenWeatherMap API
