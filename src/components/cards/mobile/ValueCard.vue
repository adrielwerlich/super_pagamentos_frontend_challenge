<script setup>
defineProps({
  title: {
    type: String,
    required: true,
  },
  amount: {
    type: String,
    required: true,
  },
  iconPrimaryColor: {
    type: String,
    default: "#0641FC",
  },
  iconSecondaryColor: {
    type: String,
    default: "#BFCEFE",
  },
  label: {
    type: String,
    default: "",
  },
});
</script>

<template>
  <div class="revenue-card">
    <div class="card-header">
      <p class="card-title">{{ title }}</p>
      <span v-if="label" class="card-label">{{ label }}</span>
    </div>
    <div class="card-content">
      <div class="card-icon">
        <div class="icon-primary" :style="{ backgroundColor: iconPrimaryColor }"></div>
        <div
          class="icon-secondary"
          :style="{ backgroundColor: iconSecondaryColor }"
        ></div>
      </div>
      <p class="card-amount">{{ amount }}</p>
    </div>
  </div>
</template>

<style scoped>
.card-label {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 600;
  font-size: 10px;
  line-height: 100%;
  letter-spacing: 0%;
  color: #11151b;
  background: transparent;
  border: 1px solid rgba(217, 217, 217, 1);
  border-radius: 250px;
  padding: 6px 8px;
  white-space: nowrap;
  display: flex;
  align-items: center;
  justify-content: center;
  min-width: 36px;
  height: 19px;
  box-sizing: border-box;
}

.revenue-card {
  background: white;
  border-radius: 16px;
  padding: 24px;
  box-shadow: 0px 2px 8px rgba(0, 0, 0, 0.08);
  display: flex;
  flex-direction: column;
  gap: 16px;
  align-items: flex-start;
  min-width: 262px;
  max-width: 310px;
  max-height: 121px;
}
.card-icon {
  position: relative;
  width: 18px;
  height: 25px;
  flex-shrink: 0;
  /* top: 20px; */
}

.icon-primary {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  position: absolute;
  /* left: 8px; */
  top: 12px;
  z-index: 2;
}

.icon-secondary {
  width: 16px;
  height: 16px;
  border-radius: 50%;
  position: absolute;
  right: 0;
  top: 8px;
  z-index: 1;
  opacity: 0.5;
}

.card-content {
  flex: 1;
  display: flex;
  flex-direction: row;
  gap: 8px;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 8px;
}

.card-title {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 600;
  font-size: 16px;
  line-height: 100%;
  letter-spacing: 0%;
  color: #86898b;
  margin: 0;
}

.card-amount {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 700;
  font-size: 24px;
  line-height: 100%;
  letter-spacing: 0%;
  color: #11151b;
  margin: 0;
}
</style>
