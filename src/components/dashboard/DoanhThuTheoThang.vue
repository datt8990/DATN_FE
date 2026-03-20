<template>
  <div class="chart-card">
    <div class="chart-card__header">
      <div class="chart-card__header-dot chart-card__header-dot--red"></div>
      <h3 class="chart-card__title">Doanh thu theo tháng</h3>
    </div>

    <!-- Biểu đồ rộng và cao hơn -->
    <div class="h-[500px] w-full mt-2">
      <BarChart v-if="chartData" :data="chartData" :options="chartOptions" />
    </div>
  </div>
</template>

<script>
import axios from "axios";
import {
  BarElement,
  CategoryScale,
  Chart as ChartJS,
  Legend,
  LinearScale,
  Title,
  Tooltip,
} from "chart.js";
import { onMounted, ref } from "vue";
import { Bar as BarChart } from "vue-chartjs";

ChartJS.register(Title, Tooltip, Legend, BarElement, CategoryScale, LinearScale);

export default {
  name: "DoanhThuThang",
  components: { BarChart },
  setup() {
    const chartData = ref(null);
    const chartOptions = ref({});

    const fetchDoanhThu = async () => {
      try {
        const res = await axios.get("http://localhost:8080/thong-ke/doanh-thu-thang");
        const data = res.data;

        chartData.value = {
          labels: data.map((d) => `Tháng ${d.thang}`),
          datasets: [
            {
              label: "Doanh thu (VNĐ)",
              data: data.map((d) => d.tongDoanhThu),
              backgroundColor: (ctx) => {
                const chart = ctx.chart;
                const {ctx: canvasCtx, chartArea} = chart;
                if (!chartArea) return '#6366f1';
                const gradient = canvasCtx.createLinearGradient(0, chartArea.bottom, 0, chartArea.top);
                gradient.addColorStop(0, '#818cf8');
                gradient.addColorStop(1, '#4f46e5');
                return gradient;
              },
              hoverBackgroundColor: '#4338ca',
              borderRadius: 8,
              borderSkipped: false,
              maxBarThickness: 48,
            },
          ],
        };

        chartOptions.value = {
          responsive: true,
          maintainAspectRatio: false,
          layout: {
            padding: { top: 20 }
          },
          plugins: {
            legend: { 
              display: false
            },
            tooltip: {
              backgroundColor: "#1e1b4b",
              titleFont: { size: 13, weight: '600' },
              titleColor: "#e0e7ff",
              bodyFont: { size: 14, weight: '700' },
              bodyColor: "#fbbf24",
              padding: 14,
              cornerRadius: 10,
              displayColors: false,
              callbacks: {
                label: function (context) {
                  return (
                    new Intl.NumberFormat("vi-VN", {
                      style: "currency",
                      currency: "VND",
                      maximumFractionDigits: 0,
                    }).format(context.raw)
                  );
                },
              },
            },
          },
          scales: {
            x: {
              grid: { display: false },
              ticks: { 
                font: { size: 12, weight: '500' },
                color: '#6b7280'
              },
              border: { display: false }
            },
            y: {
              beginAtZero: true,
              ticks: { 
                font: { size: 12 },
                color: '#9ca3af',
                callback: (value) =>
                  new Intl.NumberFormat("vi-VN", {
                    style: "currency",
                    currency: "VND",
                    maximumFractionDigits: 0,
                  }).format(value),
                maxTicksLimit: 6
              },
              title: {
                display: true,
                text: "Doanh thu (VNĐ)",
                font: { size: 13, weight: "600" },
                color: '#6b7280'
              },
              grid: { 
                color: "rgba(0,0,0,0.04)",
                drawBorder: false
              },
              border: { display: false }
            },
          },
        };
      } catch (err) {
        console.error("Lỗi khi tải doanh thu tháng:", err);
      }
    };

    onMounted(fetchDoanhThu);

    return { chartData, chartOptions };
  },
};
</script>

<style scoped>
.chart-card {
  background: #ffffff;
  border-radius: 1rem;
  border: 1px solid #f3f4f6;
  padding: 1.75rem;
  box-shadow: 0 1px 3px rgba(0,0,0,0.04), 0 1px 2px rgba(0,0,0,0.02);
  transition: box-shadow 0.3s ease;
}

.chart-card:hover {
  box-shadow: 0 8px 24px rgba(0,0,0,0.06);
}

.chart-card__header {
  display: flex;
  align-items: center;
  gap: 0.625rem;
  margin-bottom: 0.5rem;
}

.chart-card__header-dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  flex-shrink: 0;
}

.chart-card__header-dot--red {
  background: linear-gradient(135deg, #818cf8, #4f46e5);
}

.chart-card__title {
  font-size: 1.05rem;
  font-weight: 700;
  color: #1f2937;
  letter-spacing: -0.01em;
}
</style>
