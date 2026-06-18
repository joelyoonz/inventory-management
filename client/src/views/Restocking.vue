<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking Planner</h2>
      <p>Recommend items to restock based on your available budget</p>
    </div>

    <div v-if="loading" class="loading">{{ t('common.loading') }}</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>

      <!-- Success Banner -->
      <div v-if="orderPlaced" class="success-banner">
        Order placed successfully — view in the Orders tab
      </div>

      <!-- Budget Control Card -->
      <div class="card budget-card">
        <div class="card-header">
          <h3 class="card-title">Budget</h3>
        </div>
        <div class="budget-body">
          <div class="budget-display">
            <span class="budget-label">Available Budget</span>
            <span class="budget-value">${{ budget.toLocaleString() }}</span>
          </div>
          <div class="slider-wrapper">
            <span class="slider-bound">$0</span>
            <input
              type="range"
              :min="0"
              :max="maxBudget"
              :step="1000"
              v-model.number="budget"
              class="budget-slider"
            />
            <span class="slider-bound">${{ maxBudget.toLocaleString() }}</span>
          </div>
          <div class="budget-counters">
            <div class="budget-counter">
              <span class="counter-label">Selected</span>
              <span class="counter-value">
                ${{ recommendation.selectedTotal.toLocaleString() }}
                <span class="counter-items">({{ recommendation.selected.length }} items)</span>
              </span>
            </div>
            <div class="budget-counter">
              <span class="counter-label">Remaining</span>
              <span
                class="counter-value"
                :class="{ 'remaining-positive': recommendation.remaining >= 0 }"
              >
                ${{ recommendation.remaining.toLocaleString() }}
              </span>
            </div>
          </div>
        </div>
      </div>

      <!-- Recommended Items Table -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Recommended Restocking Orders</h3>
        </div>
        <div class="table-container">
          <table>
            <thead>
              <tr>
                <th>SKU</th>
                <th>Item Name</th>
                <th>Trend</th>
                <th>Forecasted Demand</th>
                <th>Unit Cost</th>
                <th>Qty to Order</th>
                <th>Line Cost</th>
              </tr>
            </thead>
            <tbody>
              <!-- Selected rows -->
              <tr
                v-for="item in recommendation.selected"
                :key="item.id"
                class="row-selected"
              >
                <td><strong>{{ item.item_sku }}</strong></td>
                <td>{{ item.item_name }}</td>
                <td>
                  <span :class="['badge', item.trend]">{{ item.trend }}</span>
                </td>
                <td>{{ item.forecasted_demand.toLocaleString() }}</td>
                <td><strong>${{ item.unit_cost.toLocaleString() }}</strong></td>
                <td>{{ item.forecasted_demand.toLocaleString() }}</td>
                <td><strong>${{ item.itemCost.toLocaleString() }}</strong></td>
              </tr>

              <!-- Overflow separator -->
              <tr v-if="recommendation.overflow.length > 0" class="separator-row">
                <td colspan="7" class="separator-cell">Items outside budget</td>
              </tr>

              <!-- Overflow rows -->
              <tr
                v-for="item in recommendation.overflow"
                :key="item.id"
                class="row-overflow"
              >
                <td><strong>{{ item.item_sku }}</strong></td>
                <td>{{ item.item_name }}</td>
                <td>
                  <span :class="['badge', item.trend]">{{ item.trend }}</span>
                </td>
                <td>{{ item.forecasted_demand.toLocaleString() }}</td>
                <td><strong>${{ item.unit_cost.toLocaleString() }}</strong></td>
                <td>{{ item.forecasted_demand.toLocaleString() }}</td>
                <td><strong>${{ item.itemCost.toLocaleString() }}</strong></td>
              </tr>

              <!-- Empty state -->
              <tr v-if="recommendation.selected.length === 0 && recommendation.overflow.length === 0">
                <td colspan="7" class="empty-cell">No matching items found. Adjust your filters or increase the budget.</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- Summary Bar -->
      <div v-if="recommendation.selected.length > 0" class="summary-bar">
        <span>
          <strong>{{ recommendation.selected.length }}</strong> items selected
          &middot;
          Total: <strong>${{ recommendation.selectedTotal.toLocaleString() }}</strong>
          &middot;
          Expected delivery: <strong>14 days</strong>
        </span>
        <button
          class="btn-place-order"
          :disabled="recommendation.selected.length === 0 || placing"
          @click="placeOrder"
        >
          {{ placing ? 'Placing Order...' : 'Place Order' }}
        </button>
      </div>

    </div>
  </div>
</template>

<script>
import { ref, computed, watch, onMounted } from 'vue'
import { api } from '../api'
import { useFilters } from '../composables/useFilters'
import { useI18n } from '../composables/useI18n'

export default {
  name: 'Restocking',
  setup() {
    const { t } = useI18n()
    const { selectedLocation, selectedCategory } = useFilters()

    const loading = ref(true)
    const error = ref(null)
    const allForecasts = ref([])
    const allInventory = ref([])
    const budget = ref(0)
    const placing = ref(false)
    const orderPlaced = ref(false)

    // Build a map from sku -> unit_cost for O(1) join
    const inventoryBySku = computed(() => {
      const map = {}
      for (const item of allInventory.value) {
        map[item.sku] = item
      }
      return map
    })

    // Joined items: forecasts with unit_cost resolved
    const joinedItems = computed(() => {
      const map = inventoryBySku.value
      const joined = []
      for (const forecast of allForecasts.value) {
        const inv = map[forecast.item_sku]
        if (!inv) continue // skip unmatched
        const unit_cost = inv.unit_cost
        const itemCost = forecast.forecasted_demand * unit_cost
        joined.push({
          ...forecast,
          unit_cost,
          itemCost
        })
      }
      return joined
    })

    // maxBudget: sum of all itemCosts rounded up to nearest $10,000, min $50,000
    const maxBudget = computed(() => {
      const total = joinedItems.value.reduce((sum, item) => sum + item.itemCost, 0)
      const rounded = Math.ceil(total / 10000) * 10000
      return Math.max(rounded, 50000)
    })

    // Greedy recommendation sorted by forecasted_demand descending
    const recommendation = computed(() => {
      if (allForecasts.value.length === 0 || allInventory.value.length === 0) {
        return { selected: [], overflow: [], selectedTotal: 0, remaining: budget.value }
      }

      const sorted = [...joinedItems.value].sort(
        (a, b) => b.forecasted_demand - a.forecasted_demand
      )

      const selected = []
      const overflow = []
      let runningTotal = 0

      for (const item of sorted) {
        if (runningTotal + item.itemCost <= budget.value) {
          selected.push(item)
          runningTotal += item.itemCost
        } else {
          overflow.push(item)
        }
      }

      return {
        selected,
        overflow,
        selectedTotal: runningTotal,
        remaining: budget.value - runningTotal
      }
    })

    const loadData = async () => {
      try {
        loading.value = true
        error.value = null
        const [forecastsData, inventoryData] = await Promise.all([
          api.getDemandForecasts(),
          api.getInventory({})
        ])
        allForecasts.value = forecastsData
        allInventory.value = inventoryData
        // Initialize budget to half of maxBudget on first load
        if (budget.value === 0) {
          budget.value = Math.round(maxBudget.value / 2 / 1000) * 1000
        }
      } catch (err) {
        error.value = 'Failed to load data: ' + err.message
      } finally {
        loading.value = false
      }
    }

    watch([selectedLocation, selectedCategory], () => {
      loadData()
    })

    const placeOrder = async () => {
      if (recommendation.value.selected.length === 0 || placing.value) return
      placing.value = true
      try {
        const payload = {
          customer: 'Internal Restock',
          items: recommendation.value.selected.map(i => ({
            sku: i.item_sku,
            name: i.item_name,
            quantity: i.forecasted_demand,
            unit_price: i.unit_cost
          })),
          warehouse: null,
          category: null
        }
        await api.createRestockingOrder(payload)
        orderPlaced.value = true
      } catch (err) {
        error.value = 'Failed to place order: ' + err.message
      } finally {
        placing.value = false
      }
    }

    onMounted(loadData)

    return {
      t,
      loading,
      error,
      budget,
      maxBudget,
      recommendation,
      placing,
      orderPlaced,
      placeOrder
    }
  }
}
</script>

<style scoped>
.restocking {
  /* inherits padding from .main-content in App.vue */
}

/* Budget Card */
.budget-card {
  margin-bottom: 1.5rem;
}

.budget-body {
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
}

.budget-display {
  display: flex;
  align-items: baseline;
  gap: 1rem;
}

.budget-label {
  font-size: 0.875rem;
  font-weight: 600;
  color: #64748b;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.budget-value {
  font-size: 2rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
}

/* Slider */
.slider-wrapper {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.budget-slider {
  flex: 1;
  height: 6px;
  appearance: none;
  -webkit-appearance: none;
  border-radius: 3px;
  background: #e2e8f0;
  outline: none;
  cursor: pointer;
  accent-color: #2563eb;
}

.budget-slider::-webkit-slider-thumb {
  appearance: none;
  -webkit-appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  box-shadow: 0 1px 4px rgba(37, 99, 235, 0.4);
  transition: box-shadow 0.2s;
}

.budget-slider::-webkit-slider-thumb:hover {
  box-shadow: 0 1px 8px rgba(37, 99, 235, 0.6);
}

.budget-slider::-moz-range-thumb {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: none;
  box-shadow: 0 1px 4px rgba(37, 99, 235, 0.4);
}

.slider-bound {
  font-size: 0.813rem;
  color: #94a3b8;
  white-space: nowrap;
  min-width: 4rem;
}

.slider-bound:last-child {
  text-align: right;
}

/* Budget Counters */
.budget-counters {
  display: flex;
  gap: 2.5rem;
}

.budget-counter {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.counter-label {
  font-size: 0.75rem;
  font-weight: 600;
  color: #64748b;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.counter-value {
  font-size: 1.25rem;
  font-weight: 700;
  color: #0f172a;
}

.counter-value.remaining-positive {
  color: #059669;
}

.counter-items {
  font-size: 0.875rem;
  font-weight: 400;
  color: #64748b;
  margin-left: 0.375rem;
}

/* Table row states */
.row-selected {
  background: #ffffff;
  opacity: 1;
}

.row-overflow {
  opacity: 0.45;
  background: #f8fafc;
}

/* Separator row */
.separator-row {
  background: #f1f5f9;
}

.separator-cell {
  text-align: center;
  font-size: 0.813rem;
  font-weight: 600;
  color: #64748b;
  letter-spacing: 0.03em;
  padding: 0.625rem 0.75rem;
  border-top: 2px solid #e2e8f0;
  border-bottom: 2px solid #e2e8f0;
}

/* Empty state */
.empty-cell {
  text-align: center;
  color: #94a3b8;
  font-style: italic;
  padding: 2rem 0.75rem;
}

/* Summary Bar */
.summary-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: white;
  border: 1px solid #e2e8f0;
  border-radius: 10px;
  padding: 1rem 1.5rem;
  margin-top: 1rem;
  font-size: 0.938rem;
  color: #334155;
  gap: 1rem;
}

/* Place Order Button */
.btn-place-order {
  background: #2563eb;
  color: #ffffff;
  border: none;
  border-radius: 8px;
  padding: 0.625rem 1.5rem;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s, box-shadow 0.2s;
  white-space: nowrap;
  flex-shrink: 0;
}

.btn-place-order:hover:not(:disabled) {
  background: #1d4ed8;
  box-shadow: 0 2px 8px rgba(37, 99, 235, 0.35);
}

.btn-place-order:disabled {
  background: #93c5fd;
  cursor: not-allowed;
}

/* Success Banner */
.success-banner {
  background: #d1fae5;
  color: #065f46;
  border-radius: 8px;
  padding: 0.875rem 1.25rem;
  font-size: 0.938rem;
  font-weight: 500;
  margin-bottom: 1.25rem;
}
</style>
