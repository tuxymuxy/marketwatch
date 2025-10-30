<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { LineChart, CurveType } from 'vue-chrts'

const orderdata = ref<any[]>([])

const categories = {
  176263325: {
    name: 'Bowie Knife | Autotronic (Battle Scarred)',
    color: '#3b82f6'
  },
  176263140: {
    name: 'Falchion Knife | Autotronic (Field-Tested)', 
    color: '#10b981'
  }
}

async function fetchOrders() {
  try {
    const response = await fetch("https://randomskibidisteamapi.tuxy.dev/orders")
    if (!response.ok) throw new Error('Failed to fetch orders')
    const data = await response.json()
    orderdata.value = data
  } catch (error) {
    console.error('Error fetching orders:', error)
  }
}

onMounted(() => {
  fetchOrders()
  setInterval(fetchOrders, 30000) // Refetch every 30 seconds
})
</script>

<template>
  <LineChart
    :data="orderdata"
    :categories="categories"
    :height="300"
    :curve-type="CurveType.MonotoneX"
    xLabel="Month"
    yLabel="Amount"
  />
</template>