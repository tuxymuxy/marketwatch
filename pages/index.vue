<template>
  <div class="p-6">
    <Chart />
    <div v-if="loading" class="text-center p-4">
      <p>Loading market data...</p>
    </div>

    <div v-else>
      <div v-if="Object.keys(changePercentages).length === 0" class="text-yellow-400 p-4 bg-slate-700 rounded-lg">
        No price history available yet.
      </div>
      <ul v-else>
        <li 
          v-for="itemId in itemIds" 
          :key="itemId" 
          class="mb-4 p-4 rounded-lg"
          :class="[
            changePercentages[itemId].percentage_change.startsWith('+') ? 'bg-green-800/50 border-l-4 border-green-500' : 
            changePercentages[itemId].percentage_change.startsWith('-') ? 'bg-red-800/50 border-l-4 border-red-500' :
            'bg-slate-800'
          ]"
        >
          <div class="font-bold text-xl mb-1">{{ changePercentages[itemId].name }}</div>
          
          <div class="flex justify-between items-center text-lg">
            <div>
              <span class="font-semibold">Latest Price:</span> 
              <span class="text-white ml-2">{{ changePercentages[itemId].latest_price }}€</span>
            </div>
            
            <div 
              class="font-extrabold text-2xl"
              :class="{
                'text-green-400': changePercentages[itemId].percentage_change.startsWith('+'),
                'text-red-400': changePercentages[itemId].percentage_change.startsWith('-'),
                'text-yellow-400': changePercentages[itemId].percentage_change === '0.00%'
              }"
            >
              {{ changePercentages[itemId].percentage_change }}
            </div>
          </div>
        </li>
      </ul>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, computed } from 'vue'

interface ItemChangeData {
  name: string;
  oldest_price: number;
  latest_price: number;
  percentage_change: string;
}

const changePercentages = ref<Record<string, ItemChangeData>>({})
const loading = ref(true)
  let firstLoad = true

const items = [
  { name: 'Bowie Knife | Autotronic (Battle Scarred)', id: '176263325' },
  { name: 'Falchion Knife | Autotronic (Field-Tested)', id: '176263140'},
]

const itemIds = computed(() => items.map(item => item.id))

async function fetchChangePercentages() {
    if (firstLoad) loading.value = true
  try {
    const response = await fetch('https://randomskibidisteamapi.tuxy.dev/changepercentages');
    if (!response.ok) throw new Error(`HTTP error! status: ${response.status}`);
    
    const data = await response.json() as Record<string, ItemChangeData>;

    // Update existing keys instead of replacing the object
    for (const [id, itemData] of Object.entries(data)) {
      changePercentages.value[id] = itemData;
    }

    // Remove any keys that no longer exist
    for (const key of Object.keys(changePercentages.value)) {
      if (!(key in data)) delete changePercentages.value[key];
    }
  } catch (e) {
    console.error("Error fetching change percentages:", e);
  } finally {
      if (firstLoad) {
        loading.value = false
        firstLoad = false
      }
  }
}

onMounted(() => {
  fetchChangePercentages();
  
  setInterval(fetchChangePercentages, 2000);
})
</script>