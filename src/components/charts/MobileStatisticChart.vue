<script setup>
import { ref, onMounted } from "vue";
import { Bar } from "vue-chartjs";
import {
  Chart as ChartJS,
  CategoryScale,
  LinearScale,
  BarElement,
  Tooltip,
} from "chart.js";

ChartJS.register(CategoryScale, LinearScale, BarElement, Tooltip);

const chartRef = ref(null);

const chartData = ref({
  labels: Array(20).fill(""), 
  datasets: [
    {
      data: [
        40000,
        75000,
        85000,
        150000,
        195000,
        230000,
        130000,
        270000,
        80000,
        90000,
        95000,
        85000,
        80000,
        75000,
        160000,
        240000,
        190000,
        95000,
        85000,
        75000,
        70000,
      ],
      backgroundColor: (context) => {
        const chart = context.chart;
        const { ctx, chartArea } = chart;
        if (!chartArea) return "blue";

        const gradient = ctx.createLinearGradient(0, chartArea.bottom, 0, chartArea.top);
        gradient.addColorStop(0, "#0641FC");
        gradient.addColorStop(0.5, "#00B8D4");
        gradient.addColorStop(1, "#00C853");
        return gradient;
      },
      borderRadius: 8,
      borderSkipped: false,
      barThickness: 6,
      categoryPercentage: 0.5,
      barPercentage: 0.7,
    },
  ],
});

const chartOptions = ref({
  responsive: true,
  maintainAspectRatio: false,
  plugins: {
    legend: {
      display: false,
    },
    tooltip: {
      enabled: true,
    },
  },
  scales: {
    x: {
      display: false,
      grid: {
        display: false,
      },
    },
    y: {
      display: false,
      beginAtZero: true,
      grid: {
        display: true,
        color: "#E0E0E0",
        lineWidth: 1,
        drawBorder: false,
        z: -1,
      },
    },
  },
});
</script>

<template>
  <Bar ref="chartRef" :data="chartData" :options="chartOptions" />
</template>