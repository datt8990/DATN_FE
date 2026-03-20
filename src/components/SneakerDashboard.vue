<template>
  <div class="dashboard-root">
    <div class="max-w-[1440px] mx-auto">
      <!-- Header -->
      <DashboardHeader 
        :selectedPeriod="selectedPeriod"
        :loading="loading"
        :lastUpdated="lastUpdated"
        :apiStatus="apiStatus"
        @periodChange="handlePeriodChange"
        @refresh="handleRefresh"
      />

      <!-- Error Display -->
      <!-- <ErrorAlert 
        v-if="error && !dashboardData"
        :error="error"
        @retry="handleRefresh"
      /> -->

      <!-- Loading Spinner -->
      <LoadingSpinner v-if="loading && !dashboardData" />

      <!-- Dashboard Content -->
      <div v-else-if="dashboardData" class="dashboard-content">

        <!-- KPI Cards -->
        <KPICards :stats="dashboardData.totalStats" />
        
        <!-- Charts Row 1 -->
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-7">
          <DoanhThuTheoThang :data="dashboardData.doanhThuTheoThang" />
          <OrderStatusList :data="dashboardData.orderStatus" />
        </div>

        <!-- Bottom Row -->
        <div class="grid grid-cols-1 gap-7">
          <TopProductsList 
            :products="dashboardData.topProducts"
            :selectedCategory="selectedCategory"
            @categoryChange="setSelectedCategory"
          />
        </div>

        <!-- Defective Products -->
        <div class="grid grid-cols-1 gap-7">
          <DefectiveProductsChart />
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { useDashboardAPI } from '@/composables/useDashboardAPI'
import { onMounted, onUnmounted, ref } from 'vue'

// Import components
import LoadingSpinner from '@/components/common/LoadingSpinner.vue'
import DashboardHeader from '@/components/dashboard/DashboardHeader.vue'
import DoanhThuTheoThang from '@/components/dashboard/DoanhThuTheoThang.vue'
import KPICards from '@/components/dashboard/KPICards.vue'
import OrderStatusList from '@/components/dashboard/OrderStatusList.vue'
import TopProductsList from '@/components/dashboard/TopProductsList.vue'
import DefectiveProductsChart from '@/components/dashboard/DefectiveProductsChart.vue'

// Reactive data
const selectedPeriod = ref('30days')
const selectedCategory = ref('all')
const refreshInterval = ref(null)

// Use dashboard API composable
const {
  dashboardData,
  loading,
  error,
  lastUpdated,
  apiStatus,
  fetchDashboardData,
  checkApiHealth
} = useDashboardAPI()

// Methods
const handlePeriodChange = (period) => {
  selectedPeriod.value = period
  fetchDashboardData(period)
}

const handleRefresh = () => {
  fetchDashboardData(selectedPeriod.value)
}

const setSelectedCategory = (category) => {
  selectedCategory.value = category
}

// Lifecycle
onMounted(() => {
  fetchDashboardData(selectedPeriod.value)
  
  // Setup auto-refresh every 5 minutes
  refreshInterval.value = setInterval(() => {
    checkApiHealth()
    if (apiStatus.value === 'connected') {
      fetchDashboardData(selectedPeriod.value)
    }
  }, 300000)
})

onUnmounted(() => {
  if (refreshInterval.value) {
    clearInterval(refreshInterval.value)
  }
})
</script>

<style scoped>
.dashboard-root {
  min-height: 100vh;
  background: #ffffff;
  padding: 2rem 2.5rem;
}

.dashboard-content {
  display: flex;
  flex-direction: column;
  gap: 1.75rem;
}

@media (max-width: 768px) {
  .dashboard-root {
    padding: 1rem;
  }
}
</style>