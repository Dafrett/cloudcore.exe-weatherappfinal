<script setup>
import { ref, computed } from 'vue'
import BorderLine from './BorderLine.vue';
import WeatherForecastDay from './WeatherForecastDay.vue';
import WeatherInfo from './WeatherInfo.vue';
import HourlyChart from './HourlyChart.vue';

const props = defineProps({
    place: Object,
    isFavorite: Boolean,
    settings: Object
})

const emit = defineEmits(['delete-place', 'favorite-place'])

const showDetail = ref(false)

const activeForecast = ref('hourly')

const next12Hours = computed(() => {
    const hours = props.place.forecast.forecastday.flatMap(day => day.hour)

    const currentTime = new Date(
        props.place.location.localtime.replace(' ', 'T')
    ).getTime()

    return hours.filter(hour => {
        return hour.time_epoch * 1000 >= currentTime
    }).slice(0, 12)
})

// Weather Effect Decider 
const weatherEffect = computed(() => {
    if (!props.settings?.weatherEffects) {
        return ''
    }

    const condition = props.place.current.condition.text.toLowerCase()

    if (condition.includes('snow') || condition.includes('blizzard') || condition.includes('ice pellets')) {
        return 'weather-snow'
    }

    if (condition.includes('rain') || condition.includes('drizzle') || condition.includes('shower') || condition.includes('thunder')) {
        return 'weather-rain'
    }

    return ''
})

const removePlace = (placeName) => {
 emit('delete-place', placeName)
 showDetail.value = false
}

const saveFavorite = () => {
    emit('favorite-place', props.place)
}
</script>


<template>
  <div :class="[place.current.is_day === 1 ? 'bg-day' : 'bg-night', 'weather-card']" class="text-white p-10 rounded-lg shadow-lg gap-6 mb-6 relative overflow-hidden">

    <!-- Weather Overlay -->
    <div v-if="weatherEffect" class="weather-overlay" :class="weatherEffect"></div>



    <!-- Location & time -->
    <div class="mb-2 flex justify-between items-center">

      <div class="flex items-center justify-center gap-2">
        <i class="fa-solid fa-location-dot"></i>
        <h1 class="text-3xl">{{ place.location.name }}</h1>
       
        

        <button @click="saveFavorite" :class="isFavorite ? 'text-yellow-300' : 'text-white hover:text-yellow-300'" :title="isFavorite ? 'Remove from Favorites' : 'Save to Favorites'">
        <i :class="isFavorite ? 'fa-solid fa-star' : 'fa-regular fa-star'"></i>
        </button>

         <p class="text-sm"> Selected Unit: {{  props.settings?.temperature }}</p>
        </div>

      <div class="flex items-center justify-center gap-2">
        <i class="fa-solid fa-clock"></i>
        <h1 class="text-3xl">
            {{ new Date(place.location.localtime.replace(' ', 'T')).toLocaleTimeString('en-US', {
                hour: 'numeric',
                minute: '2-digit',
                hour12: props.settings?.timeFormat === '12'
            })
        }}
        </h1>
      </div>
    </div>

    <!-- current weather -->
    <div class="text-center flex-1">
      <img :src="place.current.condition.icon" alt="icon" width="200" class="mx-auto -mb-10" />
      <h1 class="text-9xl mb-2 -mr-4">{{ Math.round(props.settings?.temperature === 'f' ? place.current.temp_f : place.current.temp_c) }}&deg;</h1>
      <p class="text-2xl">{{ place.current.condition.text }}</p>
    </div>

    <BorderLine />

    <!-- forecast NEW: Forecast Tabs/Buttons -->
    <div class="flex gap-2 mb-4 border-b border-white/30 pb-3">
    
        <button @click="activeForecast = 'hourly'" :class="activeForecast === 'hourly' ? 'app-panel text-indigo-700 font-bold' : 'bg-white/20 text-white hover:bg-white/30'" class="px-4 py-2 rounded-lg">
            <i class="fa-solid fa-clock mr-1"></i>
            Hourly
        </button>

        <button @click="activeForecast = 'daily'" :class="activeForecast === 'daily' ? 'app-panel text-indigo-700 font-bold' : 'bg-white/20 text-white hover:bg-white/30'" class="px-4 py-2 rounded-lg">
            <i class="fa-solid fa-calendar-days mr-1"></i>
            3-Day Forecast
        </button>
    </div>

    <!-- Hourly Forecast Section -->
        <div v-if="activeForecast === 'hourly'">
            <h2 class="text-xl font-bold mb-3">Hourly Forecast</h2>

        <!-- Hourly Weather Cards -->
            <div class="flex gap-4 overflow-x-auto pb-4">
                <div v-for="hour in next12Hours" :key="hour.time_epoch" class="min-w-20 text-center">
                    <p class="text-sm font-medium"> {{ new Date(hour.time.replace(' ', 'T')).toLocaleTimeString('en-US', {
                        hour: 'numeric',
                        minute: '2-digit',
                        hour12: props.settings?.timeFormat === '12'
                    }) 
                    }}
                    </p>
                    <img :src="'https:' + hour.condition.icon" :alt="hour.condition.text" width="55" class="mx-auto"/>
                    <p class="font-bold text-lg"> {{ Math.round(props.settings?.temperature === 'f' ? hour.temp_f : hour.temp_c) }}&deg;</p>
                    <p class="text-xs opacity-80"> {{ hour.condition.text }} </p>
                </div> 
            </div>

                
        <!-- Hourly Chart -->
            <div class="mt-4">
                <HourlyChart :hours="next12Hours" :settings="props.settings"/>
            </div>
                
        </div>

        

    <!-- 3-Day Forecast Section -->
     <div v-if="activeForecast === 'daily'">
        <h2 class="text-xl font-bold mb-4">3-Day Forecast</h2>

        <div class="space-y-3">
            <div v-for="(day, idx) in place.forecast.forecastday" :key="day.date" class="bg-white/15 rounded-xl p-4 flex items-center justify-between gap-3">
            
            <!-- Date -->
             <div class="flex-1">
                <p class="font-bold"> {{ idx === 0 ? 'Today' : new Date(day.date + 'T12:00:00').toLocaleDateString('en-US', { weekday: 'long' }) }}</p>

                <p class="text-sm opacity-75"> {{ new Date(day.date + 'T12:00:00').toLocaleDateString('en-US', { month: 'short', day: 'numeric' }) }}</p>
             </div>
            
             <!-- The Weather ICONS -->
              <div class="flex-1 text center">
                <img :src="'https:' + day.day.condition.icon" :alt="day.day.condition.text" width="60" class="mx-auto"/>

                <p class="text-xs opacity-80"> {{ day.day.condition.text }}</p>
              </div>

              <!-- The Weather TEMPERATURES -->
              <div class="flex-1 text-right">
                <p class="font-bold text-lg"> {{ Math.round(props.settings?.temperature === 'f' ? day.day.maxtemp_f : day.day.maxtemp_c) }}&deg; / {{ Math.round(props.settings?.temperature === 'f' ? day.day.mintemp_f : day.day.mintemp_c) }}&deg; </p>

                <p class="text-xs opacity-75"> H / L </p>
              </div>
              
            </div>
        </div>
     </div>
  

    <!-- info -->
    <transition name="fade">
        <div v-show="showDetail">
      <WeatherInfo :place="place" @close-info="showDetail = false" @remove-place="$emit('delete-place', place.location.name)"/>
    </div>
    </transition>

    <!-- forecast btn -->
    <div class="flex justify-end items-center gap-1 mt-10">
      <button @click="showDetail = true">More <i class="fa-solid fa-arrow-right text-sm -mb-px"></i>
      </button>
    </div>
  </div>
</template>

<style scoped>

.bg-day {
    background-image: linear-gradient(135deg, #A9DDF5 0%, #AFCDF2 50%, #CBC5F2 100%);
}

.bg-night {
    background-image: linear-gradient(135deg, #343D65 0%, #51547D 50%, #77719B 100%);
}

.fade-enter-active,
.fade-enter-active {
    transition: opacity 0.2s ease;
}

.fade-enter-from,
.fade-leave-to {
    opacity: 0;
}
</style>