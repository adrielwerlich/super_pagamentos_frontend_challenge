<script setup>
import signalStrength from "../icons/signalStrength.svg";
import wifi from "../icons/wifiStrength.svg";
import battery from "../icons/batteryLife.svg";
import superBlackIcon from "../icons/superBlackIcon.svg";
import solarBell from "../icons/solarBell.svg";
import arrowDownLinear from "../icons/arrowDownLinear.svg";
import solarEyeOutline from "../icons/solarEyeOutline.svg";
import chevronRight from "../icons/altArrowRight.svg";
import plusIcon from "../icons/addCircleBold.svg";
import newChargeBtn from "../icons/newChargeBtn.svg";
import filterIcon from "../icons/filter.svg";
import BarChart from "./charts/MobileStatisticChart.vue";

import ValueCard from "./cards/mobile/ValueCard.vue";
import TransferAuthCard from "./cards/mobile/TransferAuthorization.vue";
import StatsGrid from "./cards/mobile/StatsGrid.vue";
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

import BottomNavBar from "./cards/mobile/BottomBar.vue";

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

const statsData = [
  {
    title: "Reembolsos",
    amount: "R$ 8.260,10",
    percentage: "4,5%",
    chartData: [30, 40, 35, 50, 49, 60, 70, 91],
    chartColor: "#5B7EFF",
    percentageColor: "#FF9500",
  },
  {
    title: "Chargebacks",
    amount: "R$ 1.160,10",
    percentage: "0,5%",
    chartData: [70, 65, 75, 60, 55, 50, 45, 40],
    chartColor: "#5B7EFF",
    percentageColor: "#FF3B30",
  },
  {
    title: "Cancelados",
    amount: "R$ 3.120,60",
    percentage: "1,5%",
    chartData: [40, 45, 35, 50, 55, 45, 50, 48],
    chartColor: "#5B7EFF",
    percentageColor: "#86898B",
  },
  {
    title: "Não autorizado",
    amount: "R$ 6.120,10",
    percentage: "0,5%",
    chartData: [60, 55, 65, 70, 75, 80, 85, 90],
    chartColor: "#5B7EFF",
    percentageColor: "#FF3B30",
  },
];
</script>

<template>
  <div class="mobile-component">
    <div class="header">
      <div class="time-and-icons">
        <span class="time">19:02</span>
        <div class="status-icons">
          <img :src="signalStrength" alt="Signal" class="icon" />
          <img :src="wifi" alt="WiFi" class="icon" />
          <img :src="battery" alt="Battery" class="icon battery-icon" />
        </div>
      </div>
      <div class="account-section">
        <button class="account-button">
          <img :src="superBlackIcon" alt="Logo" class="account-logo" />
          <div class="account-info">
            <span class="account-type">Empresarial</span>
            <span class="account-name">Astra Pagamentos</span>
          </div>
          <img :src="arrowDownLinear" alt="Expand" class="chevron-icon" />
        </button>
        <button class="notification-button">
          <img :src="solarBell" alt="Notifications" class="bell-icon" />
        </button>
      </div>
      <div class="revenue-section">
        <div class="revenue-header">
          <span class="revenue-title">Faturamento</span>
        </div>
        <div class="revenue-amount">
          <div>
            <span class="currency">R$</span>
            <span class="amount">1.249.651,14</span>
          </div>
          <button class="eye-button">
            <img :src="solarEyeOutline" alt="Toggle visibility" class="eye-icon" />
          </button>
        </div>
      </div>

      <div class="divider"></div>

      <button class="wallet-link">
        <span class="wallet-text">Ir para a carteira</span>
        <img :src="chevronRight" alt="Go to wallet" class="chevron-right-icon" />
      </button>
    </div>

    <button class="new-charge-button-wrapper">
      <img :src="newChargeBtn" alt="Nova cobrança" class="new-charge-button-svg" />
    </button>

    <div class="statistics-card">
      <div class="statistics-header">
        <div>
          <h2 class="statistics-title">Estatísticas do período</h2>
          <p class="statistics-amount">R$ 760.102,06</p>
          <p class="statistics-growth">↑ 123,9%</p>
        </div>
        <button class="filter-button">
          <img :src="filterIcon" alt="Filter" class="filter-icon" />
        </button>
      </div>

      <div class="chart-container">
        <BarChart />
        <div class="chart-placeholder">
          <p class="chart-date-range">De 15 de Dez. de 2024 à 07 de Fev. de 2025</p>
        </div>
      </div>
    </div>

    <div class="cards-container">
      <ValueCard
        title="Faturamento recebido"
        amount="R$ 245.340,90"
        iconPrimaryColor="#0641FC"
        iconSecondaryColor="#BFCEFE"
      />

      <ValueCard
        title="Faturamento previsto"
        amount="R$ 815.210,24"
        iconPrimaryColor="#852df6ff"
        iconSecondaryColor="#cca7fbff"
        label="D+2"
      />
    </div>

    <div class="transfer-container">
      <TransferAuthCard
        title="Solicitação de transferência pendente"
        description="A transação no valor de R$ 29.119,13 está aguardando a sua aprovação."
        buttonText="Autorizar transferência"
      />
    </div>

    <div class="stats-container">
      <StatsGrid :stats="statsData" />
    </div>

    <div class="conversion-container">
      <ConversionGrid :conversions="conversionsData" />
    </div>

    <div class="payment-type-container">
      <PaymentTypeBarGrid :payments="paymentTypesData" />
    </div>

    <div class="bottom-spacer"></div>

    <BottomNavBar />
  </div>
</template>

<style scoped>
@import url("https://fonts.cdnfonts.com/css/sf-pro-display");

.bottom-spacer {
  height: 100px;
}

.mobile-component {
  background: #edeff4;
  height: 100vh;
  overflow-y: auto;
  overflow-x: hidden;
  padding-bottom: env(safe-area-inset-bottom);
}

.conversion-container,
.payment-type-container {
  padding: 0 25px;
  margin-top: 20px;
}

.stats-container {
  padding: 0 25px;
  margin-top: 20px;
  position: relative;
}

.stats-container::after {
  content: "";
  position: absolute;
  bottom: 100px;
  left: 24px;
  right: 25px;
  height: 1px;
  background: #e5e5e5;
}

.transfer-container {
  padding: 0 25px;
  margin-top: 20px;
}

.cards-container {
  padding: 0 25px;
  display: flex;
  flex-direction: row;
  gap: 20px;
}

.statistics-card {
  height: 310px;
  margin: 20px 25px;
  padding: 24px;
  background: white;
  border-radius: 16px;
  box-shadow: 0px 2px 8px rgba(0, 0, 0, 0.08);
}

.statistics-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 4px;
}

.statistics-title {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 700;
  font-size: 16px;
  line-height: 100%;
  letter-spacing: 0%;
  color: #11151b;
  margin: 0 0 12px 0;
}

.statistics-amount {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 700;
  font-size: 24px;
  line-height: 100%;
  letter-spacing: 0%;
  color: #11151b;
  margin: 0 0 8px 0;
}

.statistics-growth {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 600;
  font-size: 14px;
  line-height: 100%;
  color: #00c853;
  margin: 0;
  margin-top: 15px;
}

.filter-button {
  width: 48px;
  height: 48px;
  background: transparent;
  border: none;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  flex-shrink: 0;
}

.filter-icon {
  width: 48px;
  height: 48px;
}

.chart-container {
  width: 100%;
  height: 200px;
  position: relative;
}

.chart-placeholder {
  width: 100%;
  height: 20px;
  display: flex;
  align-items: flex-end;
  justify-content: center;
  margin-top: 18px;
}

.chart-date-range {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 500;
  font-size: 12px;
  color: #86898b;
  background: #f5f5f5;
  padding: 8px 16px;
  border-radius: 20px;
  margin: 0;
}

.new-charge-button-wrapper {
  border: none;
  margin-top: 15px;
  cursor: pointer;
  width: 100%;
  padding: 0 25px;
  background: transparent;
}

.new-charge-button-svg {
  width: 100%;
  height: auto;

  display: block;
  object-fit: cover;
}

.mobile-component {
  background: #edeff4;
  height: 100vh;
  overflow-y: auto;
  overflow-x: hidden;
}

.divider {
  margin: 26px 0px 12px 0px;
  border-top: 1px solid #1e54ff;
}

.wallet-link {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 25px;
  background: transparent;
  border: none;
  cursor: pointer;
  width: 100%;
}

.wallet-text {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 600;
  font-size: 12px;
  line-height: 100%;
  letter-spacing: 0%;
  color: #d1dcff;
}

.chevron-right-icon {
  width: 24px;
  height: 24px;
  flex-shrink: 0;
}

.header {
  display: flex;
  flex-direction: column;
  height: 309px;
  background-color: #0641fc;
  border-bottom-right-radius: 12px;
  border-bottom-left-radius: 12px;
}
.time-and-icons {
  display: flex;
  margin: 10px 13px 0 13px;
  padding-top: 16px;
  width: 100%;
  height: 20px;
  justify-content: space-between;
}
.time {
  font-family: "SF Pro Display", -apple-system, BlinkMacSystemFont, sans-serif;
  font-weight: 600;
  font-size: 18px;
  line-height: 100%;
  letter-spacing: -0.02em;
  text-align: center;
  color: white;
  margin-left: 39px;
}
.status-icons {
  display: flex;
  gap: 6px;
  align-items: center;
  margin-right: 27.5px;
  height: 20px;
}
.icon {
  width: 16px;
  height: 16px;
  flex-shrink: 0;
}
.battery-icon {
  width: 24px;
  height: 12px;
  flex-shrink: 0;
}
.account-section {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 25px;
  margin-top: 30px;
}
.account-button {
  display: flex;
  align-items: center;
  gap: 10px;
  width: 207px;
  height: 54px;
  background-color: #f0f0f0;
  border: none;
  border-radius: 250px;
  padding: 6px 12px;
  cursor: pointer;
  backdrop-filter: blur(10px);
}
.account-logo {
  width: 42px;
  height: 42px;
  border-radius: 50%;
  flex-shrink: 0;
}
.account-info {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  flex: 1;
}
.account-type,
.account-name {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 600;
  font-size: 12px;
  color: #11151b;
}
.account-name {
  font-size: 12px;
  width: 106px;
  color: #86898b;
}

.chevron-icon {
  flex-shrink: 0;
  color: white;
}

.notification-button {
  width: 42px;
  height: 42px;
  background-color: rgba(255, 255, 255, 0);
  border: none;
  border-radius: 8px;
  padding: 6px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  backdrop-filter: blur(10px);
}

.bell-icon {
  width: 30px;
  height: 32px;
  flex-shrink: 0;
}

.revenue-section {
  padding: 0 25px;
  margin-top: 32px;
}

.revenue-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
}

.revenue-title {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 700;
  font-size: 20px;
  line-height: 100%;
  letter-spacing: 0%;
  color: white;
}

.eye-button {
  background-color: rgba(255, 255, 255, 0.35);
  border: none;
  cursor: pointer;
  padding: 4px;
  display: flex;
  align-items: center;
  justify-content: center;
  /* position: relative;
  top: 50px; */
  border-radius: 20px;
}

.eye-icon {
  width: 24px;
  height: 24px;
  flex-shrink: 0;
}

.revenue-amount {
  display: flex;
  align-items: baseline;
  gap: 8px;
  justify-content: space-between;
}

.currency {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 500;
  font-size: 16px;
  line-height: 100%;
  letter-spacing: 0%;
  color: white;
}

.amount {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 700;
  font-size: 40px;
  line-height: 100%;
  letter-spacing: 0%;
  color: white;
}
</style>
