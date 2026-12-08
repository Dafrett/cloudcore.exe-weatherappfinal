<script setup>

defineProps({
    settings: Object
})

const emit = defineEmits(['update-setting'])

function changeSetting(setting, value) {
    emit('update-setting', setting, value)
}

</script>

<template>
    <div class="app-panel rounded-2xl p-6 shadow-lg space-y-6">

        <div>
            <h2 class="text-2xl font-bold">Settings</h2>
            <p class="text-sm opacity-70">Customize your Cloudcore experience</p>
        </div>

        <!-- Temperature -->
         <section>
            <h3 class="font-bold mb-2">Temperature</h3>

            <div class="flex gap-2">
                <button @click="changeSetting('temperature', 'c')" :class="settings.temperature === 'c' ? 'bg-blue-400 text-white' : 'app-button'" class="rounded-lg px-4 py-2">
                    Celsius °C
                </button>

                 <button @click="changeSetting('temperature', 'f')" :class="settings.temperature === 'f' ? 'bg-blue-400 text-white' : 'app-button'" class="rounded-lg px-4 py-2">
                    Fahrenheit °F
                </button>
            </div>
         </section>

         <!-- Time Format -->
          <section>
            <h3 class="font-bold mb-2">Time Format</h3>
            <div class="flex gap-2">
                <button @click="changeSetting('timeFormat', '12')" :class="settings.timeFormat === '12' ? 'bg-blue-400 text-white' : 'app-button'" class="rounded-lg px-4 py-2">
                    12-hour
                </button>

                 <button @click="changeSetting('timeFormat', '24')" :class="settings.timeFormat === '24' ? 'bg-blue-400 text-white' : 'app-button'" class="rounded-lg px-4 py-2">
                    24-hour
                </button>
            </div>
          </section>

          <!-- Apperance -->
           <section>
            <h3 class="font-bold mb-2">Appearance</h3>
            <div class="flex gap-2">
                <button @click="changeSetting('theme', 'light')" :class="settings.theme === 'light' ? 'bg-blue-400 text-white' : 'app-button'" class="rounded-lg px-4 py-2">
                    Light
                </button>

                 <button @click="changeSetting('theme', 'dark')" :class="settings.theme === 'dark' ? 'bg-blue-400 text-white' : 'app-button'" class="rounded-lg px-4 py-2">
                    Dark
                </button>
            </div>
          </section>

          <!-- Font Readability -->
           <section>
            <h3 class="font-bold mb-2">Font Readability</h3>
            <div class="flex gap-2">
                <button @click="changeSetting('fontStyle', 'standard')" :class="settings.fontStyle === 'standard' ? 'bg-blue-400 text-white' : 'app-button'" class="rounded-lg px-4 py-2">
                    Standard
                </button>

                 <button @click="changeSetting('fontStyle', 'easy-read')" :class="settings.fontStyle === 'easy-read' ? 'bg-blue-400 text-white' : 'app-button'" class="rounded-lg px-4 py-2">
                    Easy Read
                </button>
            </div>
          </section>

          <!-- Weather Effects -->
           <section>
            <h3 class="font-bold mb-2">Weather Effects</h3>

                <button @click="changeSetting('weatherEffects', !settings.weatherEffects)" :class="settings.weatherEffects ? 'bg-blue-400 text-white' : 'app-button'" class="rounded-lg px-4 py-2">
                    {{  settings.weatherEffects ? 'Effects On' : 'Effects Off' }}
                </button>

                 <p class="text-xs opacity-70 mt-2">Show Decorative Rain and Snow Animations</p>
          </section>

        </div>
</template>