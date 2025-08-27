<template>
  <v-app>
    <v-container fluid class="background fill-height d-flex align-center justify-center">
      <v-card class="weather-card" elevation="10">
        <v-card-title class="d-flex align-center justify-start pa-3">
          <h3>PAOLO'S WEATHER FORECAST</h3>
          <v-img :src="weatherIcon" max-height="40" max-width="40" class="mr-2" />
          <div>
            <div class="subtitle-2 font-weight-medium">{{ weatherCondition }}</div>
            <div class="caption grey--text">{{ city }}</div>
          </div>
        </v-card-title>

        <v-card-text class="pa-3">
          <div class="text-h4 font-weight-bold">{{ currentTemp }}°C</div>
          <div class="caption grey--text">Feels like: {{ feelsLike }}°C</div>

          <v-row dense class="mt-4">
            <v-col cols="6" class="text-left">
              <div class="caption">Humidity: {{ humidity }}%</div>
              <div class="caption">Wind: {{ windSpeed }} km/h</div>
            </v-col>
            <v-col cols="6" class="text-right">
              <div class="caption">Precip: {{ precipitation }} mm</div>
              <div class="caption">Pressure: {{ pressure }} mb</div>
            </v-col>
          </v-row>

          <v-divider class="my-4" />

          <v-row dense class="text-center">
            <v-col v-for="(day, index) in forecast" :key="index" cols="2">
              <div class="caption">{{ day.date }}</div>
              <v-img :src="getDayIcon(day.condition)" max-height="30" max-width="30" class="mx-auto" />
              <div class="caption">{{ day.temp }}°C</div>
            </v-col>
          </v-row>
        </v-card-text>
      </v-card>
    </v-container>
  </v-app>
</template>

<script>
import axios from 'axios';

export default {
  data() {
    return {
      weatherData: null,
      city: 'Manila',
      weatherCondition: 'Partly cloudy',
      weatherIcon: '//cdn.weatherapi.com/weather/64x64/day/116.png',
      currentTemp: 29.4,
      feelsLike: 34.1,
      humidity: 84,
      windSpeed: 8.3,
      precipitation: 0.3,
      pressure: 1005.0,
      forecast: [
        { date: 'Thu', temp: 26.5, condition: { icon: '//cdn.weatherapi.com/weather/64x64/day/113.png' } },
        { date: 'Fri', temp: 25.8, condition: { icon: '//cdn.weatherapi.com/weather/64x64/day/116.png' } },
        { date: 'Sat', temp: 25.9, condition: { icon: '//cdn.weatherapi.com/weather/64x64/day/116.png' } },
        { date: 'Sun', temp: 25.4, condition: { icon: '//cdn.weatherapi.com/weather/64x64/day/119.png' } },
        { date: 'Mon', temp: 25.9, condition: { icon: '//cdn.weatherapi.com/weather/64x64/day/1000.png' } },
      ]
    };
  },
  mounted() {
    this.fetchWeatherData();
  },
  methods: {
    fetchWeatherData() {
      axios
        .get('http://api.weatherapi.com/v1/current.json?key=57f33a34c9d74d14ac843214251908&q=Philippines&aqi=no')
        .then(response => {
          const data = response.data;
          this.city = data.location.name;
          this.weatherCondition = data.current.condition.text;
          this.weatherIcon = `https:${data.current.condition.icon}`;
          this.currentTemp = data.current.temp_c;
          this.feelsLike = data.current.feelslike_c;
          this.humidity = data.current.humidity;
          this.windSpeed = data.current.wind_kph;
          this.precipitation = data.current.precip_mm;
          this.pressure = data.current.pressure_mb;
        })
        .catch(error => {
          console.error("Error fetching weather data:", error);
        });
    },
    getDayIcon(condition) {
      return condition.icon || "//cdn.weatherapi.com/weather/64x64/day/116.png";
    }
  }
};
</script>

<style scoped>
.background {
  background-color: #87CEEB; /* light sky blue */
}

.weather-card {
  background-color: #FAD1D1; /* light pink */
  width: 100%;
  max-width: 360px;
  border-radius: 16px;
}
</style>
