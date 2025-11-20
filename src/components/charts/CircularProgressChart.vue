<script setup>
import { computed } from "vue";

const props = defineProps({
  percentage: {
    type: Number,
    required: true,
  },
  color: {
    type: String,
    default: "#0641FC",
  },
  size: {
    type: Number,
    default: 120,
  },
  strokeWidth: {
    type: Number,
    default: 12,
  },
    isDesktop: {
    type: Boolean,
    default: false,
  },
});

const radius = computed(() => (props.size - props.strokeWidth) / 2);
const circumference = computed(() => 2 * Math.PI * radius.value);
const strokeDashoffset = computed(
  () => circumference.value - (props.percentage / 100) * circumference.value
);
const center = computed(() => props.size / 2);
</script>

<template>
  <div class="circular-progress" :class="{ 'is-desktop': isDesktop }">
    <svg :width="size" :height="size">
      <!-- Background circle -->
      <circle
        :cx="center"
        :cy="center"
        :r="radius"
        fill="none"
        stroke="#E5E5E5"
        :stroke-width="strokeWidth"
      />
      <!-- Progress circle -->
      <circle
        :cx="center"
        :cy="center"
        :r="radius"
        fill="none"
        :stroke="color"
        :stroke-width="strokeWidth"
        :stroke-dasharray="circumference"
        :stroke-dashoffset="strokeDashoffset"
        stroke-linecap="round"
        style="transform: rotate(-45deg); transform-origin: 50% 50%;"
      />
    </svg>
    <div class="percentage-text">{{ percentage }}%</div>
  </div>
</template>

<style scoped>
.circular-progress {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
}

.percentage-text {
  position: absolute;
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 700;
  font-size: 20px;
  line-height: 100%;
  color: #11151b;
}

.is-desktop .percentage-text {
  font-size: 14px;
  font-weight: 400;

}
</style>