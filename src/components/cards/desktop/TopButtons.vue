<script setup>
import { ref } from "vue";
import plusIcon from "../../../icons/addCircleBold.svg";
import calendarIcon from "../../../icons/calendar.svg";
import calendarGray from "../../../icons/calendarGray.svg";
import receiptIcon from "../../../icons/receipt.svg";
import downloadIcon from "../../../icons/download.svg";

const selectedPeriod = ref("Período: Específico");
const startDate = ref("2020-06-10");
const endDate = ref("2025-01-30");
const chargeType = ref("Tipo de cobrança");

const periodOptions = [
  "Período: Específico",
  "Último mês",
  "Últimos 3 meses",
  "Último ano",
];
const chargeTypeOptions = ["Tipo de cobrança", "Pix", "Cartão de Crédito", "Boleto"];

const handleNewCharge = () => {
  console.log("Nova cobrança clicked");
};

const handleDownload = () => {
  console.log("Download clicked");
};
</script>

<template>
  <div class="top-items">
    <button class="btn-new-charge" @click="handleNewCharge">
      <span>Nova cobrança</span>
      <img :src="plusIcon" alt="Plus icon" class="plus-icon" />
    </button>

    <div class="spacer"></div>

    <div class="filters">
      <div class="filter-group">
        <img :src="calendarIcon" alt="Calendar icon" class="filter-icon" />
        <select v-model="selectedPeriod" class="filter-select">
          <option v-for="option in periodOptions" :key="option" :value="option">
            {{ option }}
          </option>
        </select>
      </div>

      <div class="filter-group date-range-group">
        <img :src="calendarGray" alt="Calendar icon" class="filter-icon" />
        <input type="date" v-model="startDate" class="filter-input date-input" />
        <div class="date-divider"></div>
        <input type="date" v-model="endDate" class="filter-input date-input" />
      </div>

      <div class="filter-group">
        <img :src="receiptIcon" alt="Receipt icon" class="filter-icon" />
        <select v-model="chargeType" class="filter-select">
          <option v-for="option in chargeTypeOptions" :key="option" :value="option">
            {{ option }}
          </option>
        </select>
      </div>

      <button class="btn-download" @click="handleDownload">
        <img :src="downloadIcon" alt="Download icon" />
      </button>
    </div>
  </div>
</template>

<style scoped>
.top-items {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 24px;
  background: transparent;
  gap: 16px;
}

@media (max-width: 1320px) {
  .top-items {
    display: grid;
    grid-template-columns: 1fr 1fr;
    grid-template-rows: auto auto;
    gap: 16px;
  }

  .btn-new-charge {
    grid-column: 1 / 2;
    grid-row: 1 / 2;
    max-width: 180px;
  }

  .spacer {
    display: none;
  }

  .filters {
    grid-column: 1 / 3;
    grid-row: 2 / 3;
    display: flex;
    flex-wrap: wrap;
    justify-content: flex-start;
  }
}

.btn-new-charge {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 12px 24px;
  background: #0066ff;
  border: none;
  border-radius: 100px;
  color: #ffffff;
  font-family: "Plus Jakarta Sans", sans-serif;
  font-weight: 600;
  font-size: 14px;
  line-height: 100%;
  letter-spacing: 0%;
  cursor: pointer;
  transition: background 0.2s ease;
}

.btn-new-charge:hover {
  background: #0052cc;
}

.plus-icon {
  width: 16px;
  height: 16px;
}

.spacer {
  border-left: 1px solid #d9d9d9;
  height: 40px;
}

.filters {
  display: flex;
  align-items: center;
  gap: 12px;
}

.filter-group {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 10px 16px;
  background: #ffffff;
  border: 1px solid #e0e0e0;
  border-radius: 32px;
}

.date-range-group {
  gap: 12px;
}

.date-divider {
  width: 1px;
  height: 20px;
  background: #e0e0e0;
}

.filter-icon {
  width: 20px;
  height: 20px;
}

.filter-select,
.filter-input {
  border: none;
  outline: none;
  font-family: "Plus Jakarta Sans", sans-serif;
  font-size: 14px;
  font-weight: 500;
  color: #1a1a1a;
  background: transparent;
  cursor: pointer;
}

.filter-select {
  appearance: none;
  padding-right: 20px;
  background-image: url("data:image/svg+xml,%3Csvg width='12' height='8' viewBox='0 0 12 8' fill='none' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M1 1.5L6 6.5L11 1.5' stroke='%231A1A1A' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right center;
}

.date-input {
  width: 100px;
  position: relative;
}

.date-input::-webkit-calendar-picker-indicator {
  opacity: 0;
  position: absolute;
  left: 0;
  right: 0;
  width: 100%;
  height: 100%;
  cursor: pointer;
}

.date-input::-webkit-inner-spin-button,
.date-input::-webkit-outer-spin-button {
  -webkit-appearance: none;
  margin: 0;
}

.btn-download {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 10px;
  background: #ffffff;
  border: 1px solid #e0e0e0;
  border-radius: 32px;
  cursor: pointer;
  transition: background 0.2s ease;
}

.btn-download:hover {
  background: #f5f5f5;
}

.btn-download img {
  width: 20px;
  height: 20px;
}
</style>
