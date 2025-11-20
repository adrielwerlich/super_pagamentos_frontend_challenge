<script setup>
defineProps({
  label: {
    type: String,
    required: true,
  },
  percentage: {
    type: Number,
    required: true,
  },
  icon: {
    type: String,
    required: true,
  },
});
</script>

<template>
  <div class="payment-bar-item">
    <div class="bar-container">
      <div class="bar-background">
        <div
          class="bar-fill"
          :style="{ height: percentage + '%', backgroundColor: '#0641FC' }"
        ></div>
      </div>
    </div>
    <img :src="icon" alt="Payment icon" class="payment-icon" />
  </div>
</template>

<style scoped>
.payment-bar-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
}

.bar-container {
  width: 100%;
  height: 150px;
  display: flex;
  justify-content: center;
}

.bar-background {
  width: 8px;
  height: 100%;
  background: #f5f5f5;
  border-radius: 8px;
  overflow: hidden;
  display: flex;
  align-items: flex-end;
}

.bar-fill {
  width: 100%;
  border-radius: 8px 8px 0 0;
  transition: height 0.3s ease;
}

.payment-icon {
  width: 40px;
  height: 24px;
  object-fit: contain;
}

@media (max-width: 1000px) {
  .is-desktop .payment-bar-item {
    width: 20px;
  }
}
</style>
