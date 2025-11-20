<script setup>
import percentIcon from "../../../icons/percent.svg";
defineProps({
  title: {
    type: String,
    required: true,
  },
  amount: {
    type: String,
    required: true,
  },
  count: {
    type: String,
    required: true,
  },
  percentage: {
    type: String,
    required: true,
  },
  showBadge: {
    type: Boolean,
    default: false,
  },
});
</script>

<template>
  <div class="stat-card">
    <div class="card-header">
      <h3 class="card-title">
        {{ title }}
        <span v-if="showBadge" class="info-badge">!</span>
      </h3>
      <span class="percentage">
        <img :src="percentIcon" alt="Percent" class="percent-icon" />
      </span>
    </div>
    <div class="card-body">
      <p class="amount">{{ amount }}</p>
      <div class="spacer"></div>
      <div class="values-container">
        <p class="count">{{ count }}</p>
        <span class="trend-percentage">{{ percentage }}</span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.stat-card {
  background: #ffffff;
  border-radius: 16px;
  padding: 16px;
  display: flex;
  flex-direction: column;
  gap: 6px;
  flex: 1;
  min-width: 200px;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
}

.card-title {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-size: 14px;
  font-weight: 600;
  color: #6b7280;
  margin: 0;
  display: flex;
  align-items: center;
  gap: 6px;
}

.info-badge {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding-left: 1px;
  width: 16px;
  height: 16px;
  background: #fb923c;
  border-radius: 50%;
  font-size: 10px;
  color: #000;
  font-weight: 700;
}

.percentage {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-size: 14px;
  font-weight: 600;
  color: #6b7280;
  bottom: 6px;
  position: relative;
}

.card-body {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.spacer {
  height: 1px;
  background: #eeeeee;
  position: relative;
  width: 17vw;
  right: 20px;
}

.values-container {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-direction: row;
}

.amount {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-size: 20px;
  font-weight: 700;
  color: #1a1a1a;
  margin: 0;
  position: relative;
  bottom: 12px;
}

.count {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-size: 14px;
  font-weight: 500;
  color: #6b7280;
  margin: 0;
}

.trend-percentage {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-size: 14px;
  font-weight: 600;
  color: #6b7280;
}
</style>
