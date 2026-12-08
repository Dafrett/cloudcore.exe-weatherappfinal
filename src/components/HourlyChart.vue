<script setup>
import { computed } from 'vue'
import { Line } from 'vue-chartjs'
import { Chart as ChartJS, Title, Tooltip, Legend, LineElement, PointElement, CategoryScale, LinearScale, BarElement } from 'chart.js'

ChartJS.register(Title, Tooltip, Legend, LineElement, PointElement, CategoryScale, LinearScale, BarElement)

const props = defineProps({
    hours: Array,
    settings: Object
})

const hours = props.hours

const labels = computed(() => {
    return props.hours.map((hour) => {
        return new Date(hour.time.replace(' ', 'T')).toLocaleTimeString('en-US', {
            hour: 'numeric',
            minute: '2-digit',
            hour12: props.settings?.timeFormat === '12'
        })
    })
})

const temperatures = computed(() => {
    return props.hours.map((hour) => props.settings?.temperature === 'f' ? hour.temp_f : hour.temp_c)
})

const rainfall = computed(() => {
    return props.hours.map((hour) => hour.precip_mm)
})

// Chart Designs Set Up
const chartData = computed(() => ({
    labels: labels.value,
    datasets: [
        {
            label: props.settings?.temperature === 'f' ? 'Temperature (°F)' : 'Temperature (°C)',
            data: temperatures.value,
            borderColor: '#ffb86b',
            backgroundColor: '#ffb86b',
            type: 'line',
            yAxisID: 'temperature',
            tension: 0.4,
            pointRadius: 3,
            pointHoverRadius: 6
        },

        {
            label: 'Rainfall (mm)',
            data: rainfall.value,
            borderColor: '#81b2ff',
            backgroundColor: '#81b2ff',
            type: 'line',
            yAxisID: 'rainfall',
            tension: 0.4,
            pointRadius: 3,
            pointHoverRadius: 6
        }
    ]
}))

const chartOptions = {
    responsive: true,
    maintainAspectRatio: false,

    plugins: {
        legend: {
            display: true,
            labels: {
                color: '#ffffff'
            }
        },
        tooltip: {
            enabled: true
        }
    },

    scales: {
        x: {
            ticks: {
                color: '#ffffff'
            },

            grid: {
                color: 'rgba(255, 255, 255, 0.1)'
            }
        },

        temperature: {
            type: 'linear',
            position: 'left',
            title: {
                display: true,
                text: 'Temperature (°C)',
                color: '$ffb86b'
            },

            ticks: {
                color: '#ffb86b'
            },

            grid: {
                 color: 'rgba(255, 255, 255, 0.1)'
            }

        },

        rainfall: {
            type: 'linear',
            position: 'right',
            title: {
                display: true,
                text: 'Rainfall (mm)',
                color: '#81b2ff'
            },

            ticks: {
                color: '#81b2ff'
            },

            grid: {
                drawOnChartArea: false
            },
            
            beginAtZero: true
        }
    }
}

</script>

<template>
    <div class="w-full h-72">
       <Line :data="chartData" :options="chartOptions"/>
    </div>
  
</template>