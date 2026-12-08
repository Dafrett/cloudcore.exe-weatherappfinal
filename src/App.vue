<script setup>
import { ref, watch } from 'vue'
import SearchInput from './components/SearchInput.vue';
import WeatherCard from './components/WeatherCard.vue';
import SettingsPanel from './components/SettingsPanel.vue';

const places = ref([])

// Favorite Weather Stuff

const showFavorites = ref(false)

const favoriteWeather = ref([])

const selectedFavorite = ref(null)

// Saved Favorite Locations
const favorites = ref(JSON.parse(localStorage.getItem('favorites') || '[]'))

// Save Favorites when List Updates
watch(favorites, (newFavorites) => {
  localStorage.setItem('favorites', JSON.stringify(newFavorites))}, { deep: true})

const addPlace = (data) => {
  places.value.push(data)
}

// Add Location to Favorites
const toggleFavorite = (place) => {

  const city = {
    name: place.location.name,
    region: place.location.region,
    country: place.location.country,
    lat: place.location.lat,
    lon: place.location.lon
  }

  //Check if Already in List
  const alreadySaved = isFavorite(place)

  //Save Location Function
  if (alreadySaved) {
    favorites.value =favorites.value.filter((favorite) => favorite.lat !== city.lat || favorite.lon !== city.lon)
  } else {
    favorites.value.push(city)
  }
}

const isFavorite = (place) => {
  return favorites.value.some((favorite) => favorite.lat === place.location.lat && favorite.lon === place.location.lon)
}

const deletePlace = (name) => {
  if (confirm('Are you sure?')){
    places.value = places.value.filter((p) => p.location.name !== name)
  }
 
}

const selectFavorite = (city) => {
  selectedFavorite.value = {...city }
}

// Remove Favorite Location

const removeFavorite = (city) => {

  if(confirm('Remove this Location from your Favorites?')) {

  
  favorites.value = favorites.value.filter((p) => p.name !== city.name || p.country !== city.country)

  }
}

const getFavoriteWeather = async () => {
  
  //Clear
  favoriteWeather.value = []

  //Find Weather in Saved Locations
  for (const city of favorites.value) {
    const res = await fetch(`https://api.weatherapi.com/v1/forecast.json?key=70db0f179fd844bfacf15345262711&q=${encodeURIComponent(`${city.lat},${city.lon}`)}`
  )

  const data = await res.json()

  console.log(data.current.condition.icon)

  //Save Fail 
    if (!data.error) {
      favoriteWeather.value.push(data) }
      else {
        console.log(data.error.message)
    }
  }
}

watch([showFavorites, favorites], (newValues) => {
  const isOpen = newValues[0]

  if (isOpen) {
    getFavoriteWeather()
  }
}, {deep: true })

const findFavoriteWeather = (city) => {
  return favoriteWeather.value.find((weather) => weather.location.lat === city.lat && weather.location.lon === city.lon)
}

// Settings
const showSettings = ref(false)

const savedSettings = JSON.parse(localStorage.getItem('settings') || '{}')

const settings = ref({
  temperature: 'c',
  timeFormat: '12',
  theme: 'light',
  fontStyle: 'standard',
  weatherEffects: true,
  ...savedSettings
})

// Save Settings When They Change
watch(settings, (newSettings) => {
  localStorage.setItem('settings', JSON.stringify(newSettings))
}, {deep: true})

function updateSetting(setting, value) {
  settings.value[setting] = value
}

</script>
<template>
  <main :class="[settings.theme === 'dark' ? 'theme-dark' : 'theme-light', settings.fontStyle === 'easy-read' ? 'font-easy-read' : 'font-standard']" class="min-h-screen transition-colors duration-300">
    <!-- Date -->
     <div class="text-center mb-6">
      {{ new Date().toLocaleDateString('en-us', {
        weekday: 'long',
        year: 'numeric',
        month: 'long',
        day: 'numeric'
      })
      }}
     </div>

    <!-- Search NEW: Favorites Button -->
     <div class="flex items-center gap-3">
      <div class="flex-1 min-w-0">
      <SearchInput :selected-favorite="selectedFavorite" @place-data="addPlace"/>
     </div>

     <button @click="showFavorites = !showFavorites" class="app-button text-blue-800 rounded-lg p-3 flex items-center gap-2">
      <i class="fa-solid fa-heart"></i>
      <span>Favorites</span>
     </button>
     </div>

    <!-- Favorites Section/Card -->
     <section v-if="showFavorites" class="app-panel rounded-lg shadow-lg border app-border p-4 my-4">

      <!-- Heading-->
       <div class="flex items-center justify-between mb-4">
       <h2 class="text-xl font-bold">
        <i class="fa-solid fa-heart text-blue-500"></i>
        Favorite Locations
       </h2>

        <!-- Show Favorite Button -->
       <button @click="showFavorites = false" class="app-muted hover:text-indigo-600" title="Close Favorites">
        <i class="fa-solid fa-xmark"></i>
       </button>
       </div>

       <!-- No Favorites -->
        <p v-if="favorites.length === 0" class="text-gray-500">
          No Favorite Locations. Search for a Location and Save it!
        </p>

        <!-- Display Saved Locations -->
         <div class ="flex flex-wrap gap-3">

          <div v-for="(city, idx) in favorites" :key="idx" class="border app-border rounded-lg p-3 flex items-center gap-3">
        
        <!-- Favorite CARD -->
         <button @click="selectFavorite(city); showFavorites = false" class="hover:text-indigo-600 font-medium text-left"> 
          
          <!-- Location Name-->
          <p>{{ city.name }}, {{ city.country }}</p>
        
         <!-- Current Weather Preview -->
          <div v-if="findFavoriteWeather(city)" class="flex items-center gap-2 mt-1">

            <img :src="'https:' + findFavoriteWeather(city).current.condition.icon" alt="Weather Icon" width="40"/>

            <span class="text-xl font-bold"> {{ Math.round(settings.temperature === 'f' ? findFavoriteWeather(city).current.temp_f : findFavoriteWeather(city).current.temp_c) }}&deg;
            </span>

            <span class="text-sm app-muted"> {{ findFavoriteWeather(city).current.condition.text }}
            </span>
          </div>

          <!-- Loading... -->
          <p v-else class ="text-xs text-gray-500 mt-1"> Loading Weather... Please Wait... </p>

        </button>


      
         <!-- Remove Favorite Button -->
          <button @click="removeFavorite(city)" class="text-red-500 hover:text-red-700" title="Remove Favorite">
            <i class="fa-solid fa-trash"></i>
          </button>

          </div>
         </div>
     </section>

     <!-- Settings Button -->
      <button @click="showSettings = !showSettings" class="rounded-xl px-4 py-2 bg-blue-200 text-slate-700">
        {{ showSettings ? 'Close Settings' : 'Settings'}}
      </button>

      <!-- Settings Card -->
       <div v-if="showSettings" class="max-w-xl mx-auto my-6">
        <SettingsPanel :settings="settings" @update-setting="updateSetting"/>
       </div>


     <!-- Weather Cards -->
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
        <div v-for="(place, idx) in places" :key="idx">
       <WeatherCard :place="place" :settings="settings" :is-favorite="isFavorite(place)" @delete-place="deletePlace" @favorite-place="toggleFavorite"/>
      </div>
      </div>
  </main>
</template>
