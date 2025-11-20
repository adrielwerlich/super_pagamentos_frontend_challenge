<script setup>
import { ref, computed } from "vue";
import { Line } from "vue-chartjs";
import {
  Chart as ChartJS,
  CategoryScale,
  LinearScale,
  PointElement,
  LineElement,
} from "chart.js";

ChartJS.register(CategoryScale, LinearScale, PointElement, LineElement);

const props = defineProps({
  data: {
    type: Array,
    required: true,
  },
  color: {
    type: String,
    default: "#5B7EFF",
  },
});

const chartData = computed(() => ({
  labels: Array(props.data.length).fill(""),
  datasets: [
    {
      data: props.data,
      borderColor: props.color,
      borderWidth: 2,
      tension: 0.4,
      pointRadius: 0,
      fill: false,
    },
  ],
}));

const chartOptions = ref({
  responsive: true,
  maintainAspectRatio: false,
  plugins: {
    legend: {
      display: false,
    },
    tooltip: {
      enabled: false,
    },
  },
  scales: {
    x: {
      display: false,
    },
    y: {
      display: false,
    },
  },
  elements: {
    point: {
      radius: 0,
    },
  },
});
</script>

<template>
  <div class="mini-line-chart">
    <Line :data="chartData" :options="chartOptions" />
  </div>
</template>

<style scoped>
.mini-line-chart {
  width: 60px;
  height: 40px;
}
</style>