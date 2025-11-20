<script setup>
import CircularProgress from "../../charts/CircularProgressChart.vue";

defineProps({
  label: {
    type: String,
    required: true,
  },
  percentage: {
    type: Number,
    required: true,
  },
  color: {
    type: String,
    required: true,
  },
  isDesktop: {
    type: Boolean,
    default: false,
  },
});
</script>

<template>
  <div class="conversion-item" :class="{ 'is-desktop': isDesktop }">
    <CircularProgress
      :percentage="percentage"
      :color="color"
      :size="isDesktop ? 60 : undefined"
      :strokeWidth="isDesktop ? 4 : undefined"
      :isDesktop="isDesktop"
    />
    <p class="conversion-label">{{ label }}</p>
  </div>
</template>

<style scoped>
.conversion-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
}

.conversion-label {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 600;
  font-size: 14px;
  line-height: 100%;
  letter-spacing: 0%;
  color: #11151b;
  margin: 0;
}

.is-desktop .conversion-label {
  font-weight: 700;
  line-height: 140%;
}
</style>
