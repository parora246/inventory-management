<template>
  <div class="restocking">
    <div class="page-header">
      <h2>{{ t('restocking.title') }}</h2>
      <p>{{ t('restocking.description') }}</p>
    </div>

    <div v-if="loading" class="loading">{{ t('common.loading') }}</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>

      <!-- Budget card -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">{{ t('restocking.budgetTitle') }}</h3>
          <span class="budget-value">{{ currencySymbol }}{{ budget.toLocaleString() }}</span>
        </div>
        <input
          type="range"
          class="budget-slider"
          v-model.number="budget"
          min="0"
          max="500000"
          step="1000"
        />
        <div class="budget-labels">
          <span>$0</span>
          <span>$500,000</span>
        </div>
      </div>

      <!-- Stats grid -->
      <div class="stats-grid">
        <div class="stat-card info">
          <div class="stat-label">{{ t('restocking.selectedItems') }}</div>
          <div class="stat-value">{{ selectedCount }}</div>
        </div>
        <div :class="['stat-card', totalCost > budget ? 'warning' : 'info']">
          <div class="stat-label">{{ t('restocking.totalCost') }}</div>
          <div class="stat-value">{{ currencySymbol }}{{ totalCost.toLocaleString() }}</div>
        </div>
        <div :class="['stat-card', remainingBudget < 0 ? 'danger' : 'success']">
          <div class="stat-label">{{ t('restocking.budgetRemaining') }}</div>
          <div class="stat-value">
            <span v-if="remainingBudget < 0">-</span>{{ currencySymbol }}{{ Math.abs(remainingBudget).toLocaleString() }}
          </div>
        </div>
        <div :class="['stat-card', noCostCount > 0 ? 'danger' : 'info']">
          <div class="stat-label">{{ t('restocking.itemsNoCost') }}</div>
          <div class="stat-value">{{ noCostCount }}</div>
        </div>
      </div>

      <!-- Success banner -->
      <div v-if="orderSubmitted" class="success-banner">
        {{ t('restocking.orderSubmitted') }}
      </div>

      <!-- Recommendations card -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">
            {{ t('restocking.recommendations') }} ({{ enrichedForecasts.length }})
          </h3>
          <button
            class="btn-place-order"
            :disabled="selectedItems.length === 0 || submitting"
            @click="placeOrder"
          >
            {{ submitting ? t('common.loading') : t('restocking.placeOrder') }}
          </button>
        </div>
        <div class="table-container">
          <table class="orders-table">
            <thead>
              <tr>
                <th class="col-check"></th>
                <th class="col-sku">{{ t('demand.table.sku') }}</th>
                <th class="col-name">{{ t('demand.table.itemName') }}</th>
                <th class="col-demand">{{ t('demand.table.currentDemand') }}</th>
                <th class="col-demand">{{ t('demand.table.forecastedDemand') }}</th>
                <th class="col-gap">{{ t('restocking.demandGap') }}</th>
                <th class="col-cost">{{ t('inventory.table.unitCost') }}</th>
                <th class="col-qty">{{ t('restocking.restockQty') }}</th>
                <th class="col-total">{{ t('restocking.lineTotal') }}</th>
                <th class="col-action"></th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="item in enrichedForecasts"
                :key="item.id"
                :class="{ 'row-selected': selectedSet.has(item.id), 'row-no-cost': !item.unit_cost }"
              >
                <td class="col-check">
                  <input
                    type="checkbox"
                    :checked="selectedSet.has(item.id)"
                    :disabled="!item.unit_cost"
                    @change="toggleItem(item.id)"
                  />
                </td>
                <td class="col-sku"><strong>{{ item.item_sku }}</strong></td>
                <td class="col-name">{{ item.item_name }}</td>
                <td class="col-demand">{{ item.current_demand }}</td>
                <td class="col-demand"><strong>{{ item.forecasted_demand }}</strong></td>
                <td class="col-gap">
                  <span
                    :class="item.demand_gap >= 0 ? 'demand-gap-positive' : 'demand-gap-negative'"
                  >
                    {{ item.demand_gap >= 0 ? '+' : '' }}{{ item.demand_gap }}
                  </span>
                </td>
                <td class="col-cost">
                  <span v-if="item.unit_cost !== null">
                    {{ currencySymbol }}{{ item.unit_cost.toFixed(2) }}
                  </span>
                  <span v-else class="badge danger">N/A</span>
                </td>
                <td class="col-qty">{{ item.restock_qty }}</td>
                <td class="col-total">
                  <span v-if="item.line_total !== null">
                    {{ currencySymbol }}{{ item.line_total.toLocaleString() }}
                  </span>
                  <span v-else class="muted-dash">—</span>
                </td>
                <td class="col-action">
                  <button
                    class="btn-toggle"
                    :disabled="!item.unit_cost"
                    @click="toggleItem(item.id)"
                  >
                    {{ selectedSet.has(item.id) ? 'Deselect' : 'Select' }}
                  </button>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- No-cost warning card -->
      <div v-if="noCostCount > 0" class="card warning-card">
        <p class="warning-text">
          {{ t('restocking.noCostWarning', { count: noCostCount }) }}
        </p>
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
    const { t, currentCurrency } = useI18n()
    const { selectedLocation, selectedCategory, getCurrentFilters } = useFilters()

    const currencySymbol = computed(() => currentCurrency.value === 'JPY' ? '¥' : '$')

    // Reactive state
    const budget = ref(50000)
    const allForecasts = ref([])
    const inventoryBySkuMap = ref({})
    const inventoryByNameMap = ref({})
    const selectedSet = ref(new Set())
    const submittedCount = ref(0)
    const orderSubmitted = ref(false)
    const submitting = ref(false)
    const loading = ref(true)
    const error = ref(null)

    // Enrich demand forecasts with inventory data
    const enrichedForecasts = computed(() => {
      return allForecasts.value
        .map(forecast => {
          const invItem =
            inventoryBySkuMap.value[forecast.item_sku] ||
            inventoryByNameMap.value[forecast.item_name.toLowerCase()]

          const restock_qty = Math.max(
            1,
            forecast.forecasted_demand - (invItem ? invItem.quantity_on_hand : 0)
          )
          const unit_cost = invItem ? invItem.unit_cost : null
          const line_total = unit_cost !== null ? unit_cost * restock_qty : null
          const demand_gap = forecast.forecasted_demand - forecast.current_demand

          return {
            ...forecast,
            unit_cost,
            quantity_on_hand: invItem ? invItem.quantity_on_hand : 0,
            restock_qty,
            demand_gap,
            line_total
          }
        })
        .sort((a, b) => b.demand_gap - a.demand_gap)
    })

    // Greedy auto-selection within budget
    const recomputeAutoSelection = () => {
      const newSet = new Set()
      let remaining = budget.value
      for (const item of enrichedForecasts.value) {
        if (item.unit_cost === null || item.line_total === null) continue
        if (item.line_total <= remaining) {
          newSet.add(item.id)
          remaining -= item.line_total
        }
      }
      selectedSet.value = newSet
    }

    // Toggle a single item without re-running auto-selection
    const toggleItem = (id) => {
      const s = new Set(selectedSet.value)
      if (s.has(id)) s.delete(id)
      else s.add(id)
      selectedSet.value = s
    }

    // Derived computeds
    const selectedItems = computed(() =>
      enrichedForecasts.value.filter(item => selectedSet.value.has(item.id))
    )

    const totalCost = computed(() =>
      selectedItems.value.reduce((sum, item) => sum + (item.line_total || 0), 0)
    )

    const remainingBudget = computed(() => budget.value - totalCost.value)

    const selectedCount = computed(() => selectedItems.value.length)

    const noCostCount = computed(() =>
      enrichedForecasts.value.filter(item => item.unit_cost === null).length
    )

    // Place a restocking order
    const placeOrder = async () => {
      if (selectedItems.value.length === 0) return
      submitting.value = true
      orderSubmitted.value = false
      try {
        const now = new Date()
        const delivery = new Date(now)
        delivery.setDate(delivery.getDate() + 14)
        const toISO = (d) => d.toISOString().slice(0, 19)
        const orderNumber = `RST-${now.getFullYear()}-${String(submittedCount.value + 1).padStart(4, '0')}`
        const payload = {
          order_number: orderNumber,
          customer: 'Internal Restocking',
          items: selectedItems.value.map(item => ({
            sku: item.item_sku,
            name: item.item_name,
            quantity: item.restock_qty,
            unit_price: item.unit_cost
          })),
          status: 'Processing',
          order_date: toISO(now),
          expected_delivery: toISO(delivery),
          total_value: totalCost.value,
          warehouse: null,
          category: null,
          order_type: 'restocking'
        }
        await api.createOrder(payload)
        submittedCount.value++
        orderSubmitted.value = true
        selectedSet.value = new Set()
        recomputeAutoSelection()
      } catch (err) {
        error.value = 'Failed to place order: ' + err.message
      } finally {
        submitting.value = false
      }
    }

    // Load demand forecasts and inventory, then auto-select
    const loadData = async () => {
      try {
        loading.value = true
        error.value = null
        const filters = getCurrentFilters()
        const [forecasts, inventory] = await Promise.all([
          api.getDemandForecasts(),
          api.getInventory({
            warehouse: filters.warehouse,
            category: filters.category
          })
        ])
        allForecasts.value = forecasts
        const skuMap = {}
        const nameMap = {}
        for (const item of inventory) {
          skuMap[item.sku] = item
          nameMap[item.name.toLowerCase()] = item
        }
        inventoryBySkuMap.value = skuMap
        inventoryByNameMap.value = nameMap
        recomputeAutoSelection()
      } catch (err) {
        error.value = 'Failed to load data: ' + err.message
      } finally {
        loading.value = false
      }
    }

    // Reload when location or category filter changes
    watch([selectedLocation, selectedCategory], () => {
      loadData()
    })

    // Re-run auto-selection when budget changes (preserves manual toggles across filter reloads)
    watch(budget, () => {
      recomputeAutoSelection()
    })

    onMounted(loadData)

    return {
      t,
      currencySymbol,
      budget,
      loading,
      error,
      enrichedForecasts,
      selectedSet,
      selectedItems,
      selectedCount,
      totalCost,
      remainingBudget,
      noCostCount,
      orderSubmitted,
      submitting,
      toggleItem,
      placeOrder
    }
  }
}
</script>

<style scoped>
/* Budget slider */
.budget-slider {
  width: 100%;
  margin: 1rem 0;
  accent-color: #3b82f6;
  cursor: pointer;
}

.budget-labels {
  display: flex;
  justify-content: space-between;
  font-size: 0.75rem;
  color: #64748b;
}

.budget-value {
  font-size: 1.5rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
}

/* Table layout */
.orders-table {
  table-layout: fixed;
  width: 100%;
}

.col-check {
  width: 40px;
}

.col-sku {
  width: 110px;
}

.col-name {
  width: 200px;
}

.col-demand {
  width: 110px;
}

.col-gap {
  width: 90px;
}

.col-cost {
  width: 90px;
}

.col-qty {
  width: 80px;
}

.col-total {
  width: 110px;
}

.col-action {
  width: 90px;
  text-align: right;
}

/* Row states */
.row-selected td {
  background: rgba(59, 130, 246, 0.08);
}

.row-no-cost {
  opacity: 0.6;
}

/* Demand gap colours */
.demand-gap-positive {
  color: #22c55e;
  font-weight: 600;
}

.demand-gap-negative {
  color: #ef4444;
  font-weight: 600;
}

/* Muted dash for missing line total */
.muted-dash {
  color: #94a3b8;
}

/* Success banner */
.success-banner {
  background: rgba(34, 197, 94, 0.1);
  border: 1px solid #22c55e;
  color: #15803d;
  padding: 1rem 1.5rem;
  border-radius: 8px;
  font-weight: 600;
  margin-bottom: 1.25rem;
}

/* Warning card (no-cost items) */
.warning-card {
  border-left: 4px solid #f59e0b;
  background: rgba(245, 158, 11, 0.05);
}

.warning-text {
  color: #b45309;
  font-size: 0.875rem;
  margin: 0;
}

/* Place order button */
.btn-place-order {
  background: #2563eb;
  color: #ffffff;
  border: none;
  border-radius: 6px;
  padding: 0.5rem 1.125rem;
  font-size: 0.875rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s ease;
}

.btn-place-order:hover:not(:disabled) {
  background: #1d4ed8;
}

.btn-place-order:disabled {
  background: #cbd5e1;
  color: #94a3b8;
  cursor: not-allowed;
}

/* Toggle button */
.btn-toggle {
  background: transparent;
  color: #3b82f6;
  border: 1px solid #3b82f6;
  border-radius: 4px;
  padding: 0.25rem 0.625rem;
  font-size: 0.75rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.15s ease;
}

.btn-toggle:hover:not(:disabled) {
  background: #eff6ff;
}

.btn-toggle:disabled {
  color: #94a3b8;
  border-color: #cbd5e1;
  cursor: not-allowed;
}
</style>
