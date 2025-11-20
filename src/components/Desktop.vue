<script setup>
import TopBar from "./cards/desktop/TopBar.vue";
import SideMenu from "./cards/desktop/SideMenuBar.vue";
import TopButtons from "./cards/desktop/TopButtons.vue";
import BillingChart from "./charts/BillingChart.vue";
import TransferAuthorization from "./cards/desktop/TransferAuthorization.vue";
import StatCard from "./cards/desktop/StatCard.vue";
import ConversionGrid from "./cards/both/ConversionGrid.vue";
import PaymentTypeBarGrid from "./cards/both/PaymentTypeBarGrid.vue";

import visaIcon from "../icons/visaCard.svg";
import mastercardIcon from "../icons/masterCard.svg";
import eloIcon from "../icons/eloCard.svg";
import hipercardIcon from "../icons/hiperCard.svg";
import amexIcon from "../icons/americanExpressCard.svg";
import googlePayIcon from "../icons/googlePay.svg";
import samsungPayIcon from "../icons/samsungPay.svg";
import applePayIcon from "../icons/applePay.svg";

const paymentTypesData = [
  { percentage: 95, icon: visaIcon },
  { percentage: 92, icon: mastercardIcon },
  { percentage: 78, icon: eloIcon },
  { percentage: 65, icon: hipercardIcon },
  { percentage: 58, icon: amexIcon },
  { percentage: 72, icon: googlePayIcon },
  { percentage: 85, icon: samsungPayIcon },
  { percentage: 88, icon: applePayIcon },
  { percentage: 82, icon: hipercardIcon },
];

const conversionsData = [
  {
    label: "Crédito",
    percentage: 92,
    color: "#0641FC",
  },
  {
    label: "Débito",
    percentage: 95,
    color: "#852DF6",
  },
  {
    label: "Boleto",
    percentage: 42,
    color: "#B794F6",
  },
  {
    label: "Pix",
    percentage: 98,
    color: "#A0C4FF",
  },
];
</script>

<template>
  <div class="desktop-component">
    <TopBar />
    <div class="desktop-layout">
      <SideMenu />
      <div class="main-content">
        <TopButtons />
        <BillingChart />
        <TransferAuthorization
          title="Autorizar transferência"
          description="Para completar o processo de transferência, é necessário autorizar a operação."
          buttonText="Autorizar transferência"
        />
        <div class="stats-container">
          <StatCard
            title="Reembolsos"
            amount="R$ 8.260,10"
            count="233 cobranças"
            percentage="4,8%"
          />
          <StatCard
            title="Chargebacks"
            amount="R$ 1.260,10"
            count="5 cobranças"
            percentage="0,3%"
            :showBadge="true"
          />
          <StatCard
            title="Cancelados"
            amount="R$ 3.120,60"
            count="32 cobranças"
            percentage="1,4%"
          />
          <StatCard
            title="Não autorizado"
            amount="R$ 6.120,60"
            count="122 cobranças"
            percentage="3,1%"
          />
        </div>
        <div class="conversion-payment-container">
          <ConversionGrid :conversions="conversionsData" :isDesktop="true" />
          <PaymentTypeBarGrid :payments="paymentTypesData" :isDesktop="true" />
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.conversion-payment-container {
  display: flex;
  gap: 16px;
  margin: 24px;
}

.desktop-component {
  height: 100vh;
  display: flex;
  flex-direction: column;
}

.desktop-layout {
  display: flex;
  flex: 1;
  overflow: hidden;
}

.main-content {
  flex: 1;
  padding: 24px;
  overflow-y: auto;
  background: #edeff4;
}

.transfer-container {
  margin: 24px;
}

.stats-container {
  display: flex;
  gap: 16px;
  margin: 24px;
}

@media (max-width: 1300px) {
  .conversion-payment-container {
    flex-direction: column;
  }
}

@media (max-width: 1370px) {
  .stats-container {
    display: grid;
    grid-template-columns: 1fr 1fr;
    grid-template-rows: 1fr 1fr;
  }
}
</style>
