<script setup>
import MiniLineChart from "../../charts/MobileLineChart.vue";

defineProps({
  title: {
    type: String,
    required: true,
  },
  amount: {
    type: String,
    required: true,
  },
  percentage: {
    type: String,
    required: true,
  },
  chartData: {
    type: Array,
    required: true,
  },
  chartColor: {
    type: String,
    default: "#5B7EFF",
  },
  percentageColor: {
    type: String,
    default: "#FF9500",
  },
});
</script>

<template>
  <div class="stat-item">
    <div class="stat-content">
      <p class="stat-title">{{ title }}</p>
      <p class="stat-amount">{{ amount }}</p>
      <p class="stat-percentage" :style="{ color: percentageColor }">{{ percentage }}</p>
    </div>
    <div class="stat-chart">
      <MiniLineChart :data="chartData" :color="chartColor" />
    </div>
  </div>
</template>

<style scoped>
.stat-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 0;
  width: 80%;
}

.stat-content {
  display: flex;
  flex-direction: column;
  gap: 8px;
  flex: 0 0 65%;
}

.stat-title {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 600;
  font-size: 12px;
  line-height: 100%;
  letter-spacing: 0%;
  color: #86898b;
  margin: 0;
}

.stat-amount {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 700;
  font-size: 16px;
  line-height: 100%;
  letter-spacing: 0%;
  color: #11151b;
  margin: 0;
}

.stat-percentage {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 700;
  font-size: 12px;
  line-height: 140%;
  letter-spacing: 0%;
  margin: 0;
}

.stat-chart {
  display: flex;
  align-items: center;
  flex: 1;
  justify-content: flex-end;
}
</style>
