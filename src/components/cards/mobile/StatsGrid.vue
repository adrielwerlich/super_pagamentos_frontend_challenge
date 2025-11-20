<script setup>
import StatItem from "./StatItem.vue";

defineProps({
  stats: {
    type: Array,
    required: true,
  },
});
</script>

<template>
  <div class="stats-grid">
    <div
      v-for="(stat, index) in stats"
      :key="index"
      class="stat-column"
      :class="{ 'with-border': index % 2 === 0 }"
    >
      <StatItem
        :title="stat.title"
        :amount="stat.amount"
        :percentage="stat.percentage"
        :chartData="stat.chartData"
        :chartColor="stat.chartColor"
        :percentageColor="stat.percentageColor"
      />
    </div>
  </div>
</template>

<style scoped>
.stats-grid {
  background: white;
  border-radius: 16px;
  box-shadow: 0px 2px 8px rgba(0, 0, 0, 0.08);
  padding: 0 24px;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0;
}


.stat-column {
  display: flex;
}

.stat-column .stat-item {
  gap: 6px;
}

.with-border {
  /* border-right: 1px solid #e5e5e5; */
  padding-right: 12px;
  margin-right: 6px;
}

.with-border.stat-column .stat-item {
  gap: 4px;
}

/* .stat-column:nth-child(3),
.stat-column:nth-child(4) {
  border-top: 1px solid #e5e5e5;
} */
</style>
