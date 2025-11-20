<script setup>
import PaymentTypeBarItem from "./PaymentTypeBarItem.vue";
import infoIcon from "../../../icons/info.svg";

defineProps({
  payments: {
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
  <div class="payment-bar-card" :class="{ 'is-desktop': isDesktop }">
    <div v-if="isDesktop" class="payment-header">
      <h3 class="payment-title">Bandeiras mais utilizadas</h3>
      <img :src="infoIcon" alt="Info" class="info-icon" />
    </div>
    <h3 v-else class="payment-title">Conversão por tipo de pagamento</h3>
    <div class="payment-bar-grid">
      <PaymentTypeBarItem
        v-for="(payment, index) in payments"
        :key="index"
        :label="payment.label"
        :percentage="payment.percentage"
        :icon="payment.icon"
      />
    </div>
  </div>
</template>

<style scoped>
.payment-header {
  display: flex;
  flex-direction: row;
  gap: 8px;
  align-items: center;
  margin-bottom: 16px;
}
.payment-bar-card {
  background: white;
  border-radius: 16px;
  box-shadow: 0px 2px 8px rgba(0, 0, 0, 0.08);
  padding: 24px;
}

.is-desktop.payment-bar-card {
  padding: 12px;
}

.payment-title {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 700;
  font-size: 16px;
  line-height: 100%;
  letter-spacing: 0%;
  color: #11151b;
  margin: 0 0 24px 0;
}

.is-desktop .payment-title {
  margin-bottom: 0px;
  font-weight: 600;
}

.payment-bar-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(20px, 1fr));
  gap: 16px;
}

.is-desktop .payment-bar-grid {
  display: flex;
  flex-direction: row;
  max-height: 120px;
  border: 1px solid #eeeeee;
  border-radius: 12px;
  padding: 12px;
  /* flex-wrap: nowrap; */
}

@media (max-width: 1300px) {
  .is-desktop .payment-bar-grid {
    justify-content: space-between;
  }
}


</style>
