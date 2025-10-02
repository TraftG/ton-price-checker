<template>
  <div>
    <div class="absolute top-4 left-0 w-full px-6">
      <div class="flex items-center justify-between">
        <div class="flex items-center">
          <img src="/ton.svg" alt="" class="w-12 h-12" />
          <div class="flex flex-col ml-2 mt-2">
            <span class="text-[20px]">{{ data.name }}</span>
            <span class="text-[16px] text-gray-400 text-left">{{
              data.symbol
            }}</span>
          </div>
        </div>
        <div class="text-right">
          <span class="text-[20px] font-semibold"
            >${{ data.price_usd.toFixed(2) }}</span
          >
        </div>
      </div>

      <div class="flex flex-row gap-8 mt-3">
        <div class="flex flex-col">
          <span class="text-[12px] text-gray-400">Market Cap</span>
          <span class="text-[14px] text-left">{{
            formatBigNumber(data.market_cap_usd)
          }}</span>
        </div>

        <div class="flex flex-col">
          <span class="text-[12px] text-gray-400">Volume</span>
          <span class="text-[14px] text-left">{{
            formatBigNumber(data.volume_24h_usd)
          }}</span>
        </div>

        <div class="flex flex-col">
          <span class="text-[12px] text-gray-400">Price Change 24h</span>
          <span class="text-[14px] text-left"
            >{{ data.price_change_percent_24h.toFixed(2) }}%</span
          >
        </div>

        <div class="flex flex-col">
          <span class="text-[12px] text-gray-400">Last Updated</span>
          <span class="text-[14px] text-left">{{
            new Date(data.last_updated).toLocaleTimeString()
          }}</span>
        </div>
      </div>

      <!-- График цены -->
      <div class="mt-6">
        <LineChart :chart-data="chartData" :chart-options="chartOptions" />
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";
import {
  Chart as ChartJS,
  Title,
  Tooltip,
  Legend,
  LineElement,
  CategoryScale,
  LinearScale,
  PointElement,
} from "chart.js";
import { Line } from "vue-chartjs";

ChartJS.register(
  Title,
  Tooltip,
  Legend,
  LineElement,
  CategoryScale,
  LinearScale,
  PointElement
);

const data = ref({
  name: "",
  symbol: "",
  price_usd: 0,
  price_change_percent_24h: 0,
  market_cap_usd: 0,
  volume_24h_usd: 0,
  last_updated: "",
});

const chartData = ref({
  labels: [],
  datasets: [
    {
      label: "Price USD",
      data: [],
      borderColor: "#4ade80", // зелёный
      backgroundColor: "rgba(74, 222, 128, 0.2)",
      tension: 0.3,
    },
  ],
});

const chartOptions = {
  responsive: true,
  plugins: {
    legend: { position: "top" },
  },
  scales: {
    y: {
      beginAtZero: false,
    },
  },
};

function formatBigNumber(value) {
  if (value >= 1_000_000_000) return (value / 1_000_000_000).toFixed(2) + "B";
  if (value >= 1_000_000) return (value / 1_000_000).toFixed(2) + "M";
  if (value >= 1_000) return (value / 1_000).toFixed(2) + "K";
  return value.toFixed(2);
}

onMounted(async () => {
  try {
    const res = await fetch("http://localhost:8000/");
    if (!res.ok) throw new Error("Ошибка запроса");
    const json = await res.json();
    data.value = json;

    // Добавляем новую точку на график
    const now = new Date().toLocaleTimeString();
    chartData.value.labels.push(now);
    chartData.value.datasets[0].data.push(json.price_usd);
  } catch (e) {
    console.error(e);
  }
});

// Компонент обёртка для Line
const LineChart = Line;
</script>
