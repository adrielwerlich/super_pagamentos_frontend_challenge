<script setup>
import ConversionItem from "./ConversionItem.vue";

defineProps({
  conversions: {
    type: Array,
    required: true,
  },
  isDesktop: {
    type: Boolean,
    default: false,
  },
});
</script>

<template>
  <div class="conversion-card" :class="{ 'is-desktop': isDesktop }">
    <h3 class="conversion-title">Conversão por modalidade</h3>
    <div class="conversion-grid">
      <ConversionItem
        v-for="(conversion, index) in conversions"
        :key="index"
        :label="conversion.label"
        :percentage="conversion.percentage"
        :color="conversion.color"
        :isDesktop="isDesktop"
      />
    </div>
  </div>
</template>

<style scoped>
.conversion-card {
  background: white;
  border-radius: 16px;
  box-shadow: 0px 2px 8px rgba(0, 0, 0, 0.08);
  padding: 24px;
}

.is-desktop.conversion-card {
  padding: 12px;
}

.conversion-title {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 700;
  font-size: 16px;
  line-height: 100%;
  letter-spacing: 0%;
  color: #11151b;
  margin: 0 0 24px 0;
}

.is-desktop .conversion-title {
  font-size: 16px;
  font-weight: 600;
  margin-bottom: 16px;
}

.conversion-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 32px 24px;
}

.is-desktop .conversion-grid {
  display: flex;
  flex-direction: row;
  justify-content: space-between;
  gap: 36px;
  border: 1px solid #EEEEEE;
  border-radius: 12px;
  padding: 26px 33px;
}

@media (max-width: 1000px) {
  .is-desktop .conversion-grid {
    gap: 16px;
  }
}

</style>