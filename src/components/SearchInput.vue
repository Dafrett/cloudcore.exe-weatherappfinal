<script setup>
import { reactive, watch } from 'vue';

const props = defineProps({
    selectedFavorite: Object
})

const emit = defineEmits(['place-data'])

watch(() => props.selectedFavorite, (city) => {
  if (city) {
    getWeather(`${city.lat},${city.lon}`)
  }
})

const searchTerm = reactive({
    query: '',
    timeout: null,
    results: null
})

const handleSearch = () => {
    clearTimeout(searchTerm.timeout)
    searchTerm.timeout = setTimeout(async () => {
        if (searchTerm.query !== '') {
        const res = await fetch(
            `https://api.weatherapi.com/v1/search.json?key=70db0f179fd844bfacf15345262711&q=${searchTerm.query}`
        )

        const data = await res.json()
        searchTerm.results = data
        } else {
            searchTerm.results = null
        } 
    }, 500)
}
const getWeather = async (query) => {
    const res = await fetch(`https://api.weatherapi.com/v1/forecast.json?key=70db0f179fd844bfacf15345262711&q=${encodeURIComponent(query)}&days=3&aqi=no&alerts=no`)
    
    
    const data = await res.json()
    emit('place-data', data)

    searchTerm.query = ''
    searchTerm.results = null
}
</script>

<template>
  <div>
    <!-- search field -->
    <form>
      <div class="app-panel border app-border rounded-lg shadow-lg flex items-center">
        <i class="fa-solid fa-magnifying-glass p-2 text-indigo-600"></i>
        <input
          type="text"
          placeholder="Search for a place"
          class="rounded-r-lg p-2 border-0 outline-0 focus:ring-2 focus:ring-indigo-600 ring-inset w-full"
          v-model="searchTerm.query"
          @input="handleSearch"
        />
      </div>
    </form>
    <!-- search suggestions -->
    <div class="app-panel my-2 rounded-lg shadow-lg">
    <div v-if="searchTerm.results !== null">
      <div v-for="place in searchTerm.results" :key="place.id">
        <button @click="getWeather(`id:${place.id}`)" class="px-3 my-2 hover:text-indigo-600 hover:font-bold w-full text-left">
            {{ place.name }}, {{ place.region }}, {{ place.country}}
        </button>
      </div> 
      </div>
    </div>
  </div>
</template>