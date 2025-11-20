<script setup>
import { ref } from "vue";
import { Bar } from "vue-chartjs";
import {
  Chart as ChartJS,
  CategoryScale,
  LinearScale,
  BarElement,
  Tooltip,
} from "chart.js";
import ValueCard from "../cards/desktop/ValueCard.vue";

ChartJS.register(CategoryScale, LinearScale, BarElement, Tooltip);

const chartRef = ref(null);

const billingData = {
  title: "Faturamento",
  totalValue: "R$ 1.060.551,14",
  growth: "123,9%",
  growthLabel: "Em crescimento",
};

const chartData = ref({
  labels: Array.from({ length: 31 }, (_, i) => (i + 1).toString()),
  datasets: [
    {
      data: [
        20000, 25000, 18000, 22000, 90000, 95000, 110000, 85000, 45000, 30000,
        40000, 25000, 50000, 48000, 130000, 160000, 75000, 55000, 28000, 85000,
        35000, 95000, 80000, 100000, 115000, 65000, 52000, 105000, 45000, 30000, 85000,
      ],
      backgroundColor: (context) => {
        const chart = context.chart;
        const { ctx, chartArea } = chart;
        if (!chartArea) return "#0066FF";

        const gradient = ctx.createLinearGradient(0, chartArea.bottom, 0, chartArea.top);
        gradient.addColorStop(0, "#0066FF");
        gradient.addColorStop(0.5, "#00B8D4");
        gradient.addColorStop(1, "#00C853");
        return gradient;
      },
      borderRadius: 4,
      borderSkipped: false,
      barThickness: 12,
      categoryPercentage: 0.8,
      barPercentage: 0.9,
    },
  ],
});

const chartOptions = ref({
  responsive: true,
  maintainAspectRatio: false,
  plugins: {
    legend: {
      display: false,
    },
    tooltip: {
      enabled: true,
      backgroundColor: "#1F2937",
      padding: 12,
      displayColors: false,
      callbacks: {
        label: (context) => {
          return `R$ ${context.parsed.y.toLocaleString("pt-BR")}`;
        },
      },
    },
  },
  scales: {
    x: {
      display: true,
      grid: {
        display: false,
      },
      ticks: {
        color: "#9CA3AF",
        font: {
          family: "Plus Jakarta Sans",
          size: 12,
          weight: 500,
        },
      },
      border: {
        display: false,
      },
    },
    y: {
      display: true,
      position: "left",
      beginAtZero: true,
      max: 200000,
      grid: {
        display: true,
        color: "#F3F4F6",
        lineWidth: 1,
        drawBorder: false,
      },
      ticks: {
        color: "#9CA3AF",
        font: {
          family: "Plus Jakarta Sans",
          size: 12,
          weight: 500,
        },
        callback: (value) => {
          if (value === 0) return "0";
          if (value === 50000) return "50K";
          if (value === 100000) return "100K";
          if (value === 200000) return "200K";
          return "";
        },
        stepSize: 50000,
      },
      border: {
        display: false,
      },
    },
  },
});
</script>

<template>
  <div class="billing-chart">
    <div class="chart-header">
      <div class="title-section">
        <h2>{{ billingData.title }}</h2>
        <span class="info-icon">i</span>
      </div>
      <div class="value-section">
        <span class="currency">R$</span>
        <span class="value">{{ billingData.totalValue.replace("R$ ", "") }}</span>
        <div class="growth-section"> 
        <span class="growth">
          <span class="growth-arrow">↑</span>
          {{ billingData.growth }}
        </span>
        <span class="growth-label">{{ billingData.growthLabel }}</span>
        </div>
      </div>
    </div>

    <div class="chart-container">
      <Bar ref="chartRef" :data="chartData" :options="chartOptions" />
    </div>

    <div class="metrics">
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

      <ValueCard
        title="Vendas pendentes"
        amount="R$ 15.332,18"
        iconPrimaryColor="#FB923C"
        iconSecondaryColor="#FED7AA"
      />

      <ValueCard
        title="Ticket médio"
        amount="R$ 192,30"
        iconPrimaryColor="#852df6ff"
        iconSecondaryColor="#cca7fbff"
      />

      <ValueCard
        title="Número de cobranças"
        amount="12.349"
        iconPrimaryColor="#6B7280"
        iconSecondaryColor="#D1D5DB"
      />
    </div>
  </div>
</template>

<style scoped>
.billing-chart {
  background: #ffffff;
  border-radius: 16px;
  padding: 24px;
  margin: 24px;
}

.chart-header {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-bottom: 32px;
}

.title-section {
  display: flex;
  align-items: center;
  gap: 8px;
}

.title-section h2 {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-size: 18px;
  font-weight: 600;
  color: #1a1a1a;
  margin: 0;
}

.info-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 20px;
  height: 20px;
  background: #e5e7eb;
  border-radius: 50%;
  font-size: 12px;
  color: #6b7280;
  font-weight: 600;
}

.value-section {
  display: flex;
  align-items: center;
  gap: 8px;
}

.currency {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-size: 16px;
  font-weight: 500;
  color: #6b7280;
}

.value {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-size: 36px;
  font-weight: 700;
  color: #0066ff;
}

.growth-section{
  display: flex;
  flex-direction: column;
}

.growth {
  display: flex;
  align-items: center;
  gap: 4px;
  font-family: "Plus Jakarta Sans", sans-serif;
  font-size: 14px;
  font-weight: 600;
  color: #10b981;
}

.growth-arrow {
  font-size: 16px;
}

.growth-label {
  font-family: "Plus Jakarta Sans", sans-serif;
  font-size: 14px;
  font-weight: 500;
  color: #6b7280;
}

.chart-container {
  height: 280px;
  margin-bottom: 32px;
}

.metrics {
  display: flex;
  gap: 16px;
  flex-wrap: wrap;
}
</style>