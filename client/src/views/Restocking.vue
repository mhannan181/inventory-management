<template>
  <div>
    <div class="page-header">
      <h2>{{ t('restocking.title') }}</h2>
      <p>{{ t('restocking.description') }}</p>
    </div>

    <!-- Budget Card -->
    <div class="card">
      <div class="card-header">
        <h3 class="card-title">{{ t('restocking.budgetLabel') }}</h3>
      </div>
      <div class="budget-slider-area">
        <input
          type="range"
          class="budget-slider"
          v-model.number="budget"
          :min="0"
          :max="maxBudget"
          :step="1000"
        />
        <div class="budget-stats">
          <div class="budget-stat">
            <div class="budget-stat-label">{{ t('restocking.budgetLabel') }}</div>
            <div class="budget-stat-value">{{ formatCurrency(budget) }}</div>
          </div>
          <div class="budget-stat used">
            <div class="budget-stat-label">{{ t('restocking.budgetUsed') }}</div>
            <div class="budget-stat-value">{{ formatCurrency(selectedTotalCost) }}</div>
          </div>
          <div class="budget-stat remaining">
            <div class="budget-stat-label">{{ t('restocking.budgetRemaining') }}</div>
            <div class="budget-stat-value">{{ formatCurrency(budget - selectedTotalCost) }}</div>
          </div>
        </div>
        <p class="slider-hint">{{ t('restocking.budgetSliderHint') }}</p>
      </div>
    </div>

    <!-- Recommendations Table -->
    <div class="card">
      <div class="card-header">
        <h3 class="card-title">
          {{ t('restocking.recommendationsTitle') }}
          <span v-if="recommendations.length > 0" class="badge info" style="margin-left: 0.5rem; font-size: 0.75rem;">
            {{ recommendations.length }}
          </span>
        </h3>
        <div v-if="selectedItems.length > 0" class="order-actions">
          <span class="order-meta">
            Order Date: {{ todayFormatted }} &nbsp;|&nbsp; Est. Delivery: {{ expectedDeliveryFormatted }}
          </span>
          <button
            class="btn-place-order"
            @click="placeOrder"
            :disabled="isSubmitting"
          >
            {{ isSubmitting ? 'Submitting...' : t('restocking.placeOrder') }}
          </button>
        </div>
      </div>

      <div v-if="loading" class="loading">Loading...</div>
      <div v-else-if="error" class="error">{{ error }}</div>
      <div v-else-if="recommendations.length === 0" class="loading">
        {{ t('restocking.noRecommendations') }}
      </div>
      <div v-else>
        <div v-if="budget === 0" class="loading" style="padding: 1rem; font-style: italic;">
          {{ t('restocking.moveSlicer') }}
        </div>
        <div class="table-container">
          <table>
            <thead>
              <tr>
                <th>{{ t('restocking.table.sku') }}</th>
                <th>{{ t('restocking.table.itemName') }}</th>
                <th>{{ t('restocking.table.category') }}</th>
                <th>{{ t('restocking.table.warehouse') }}</th>
                <th>{{ t('restocking.table.qtyOnHand') }}</th>
                <th>{{ t('restocking.table.reorderPoint') }}</th>
                <th>{{ t('restocking.table.trend') }}</th>
                <th>{{ t('restocking.table.restockQty') }}</th>
                <th>{{ t('restocking.table.unitCost') }}</th>
                <th>{{ t('restocking.table.lineCost') }}</th>
                <th>{{ t('restocking.table.leadTime') }}</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="item in recommendations"
                :key="item.sku"
                :class="{
                  'row-selected': isSelected(item),
                  'row-unaffordable': !isSelected(item) && item.line_cost > 0 && budget > 0
                }"
              >
                <td><strong>{{ item.sku }}</strong></td>
                <td>{{ item.name }}</td>
                <td>{{ item.category }}</td>
                <td>{{ item.warehouse }}</td>
                <td :class="{ 'qty-low': item.qty_on_hand <= item.reorder_point }">
                  {{ item.qty_on_hand }}
                </td>
                <td>{{ item.reorder_point }}</td>
                <td><span class="badge" :class="item.trend">{{ item.trend }}</span></td>
                <td>{{ item.restock_qty }}</td>
                <td>{{ formatCurrency(item.unit_cost) }}</td>
                <td><strong>{{ formatCurrency(item.line_cost) }}</strong></td>
                <td>{{ leadTime(item.category) }}</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div v-if="orderSuccess" class="success-toast">
          {{ t('restocking.orderSuccess') }}
        </div>
        <div v-if="orderError" class="error" style="margin-top: 1rem;">
          {{ orderError }}
        </div>
      </div>
    </div>

    <!-- Submitted Restocking Orders -->
    <div class="card restocking-orders-section">
      <div class="card-header">
        <h3 class="card-title">{{ t('restocking.submittedOrders.title') }}</h3>
        <span v-if="submittedOrders.length > 0" class="badge info">{{ submittedOrders.length }}</span>
      </div>
      <div v-if="submittedOrders.length === 0" class="loading">
        {{ t('restocking.submittedOrders.noOrders') }}
      </div>
      <div v-else class="table-container">
        <table>
          <thead>
            <tr>
              <th>{{ t('restocking.submittedOrders.orderNumber') }}</th>
              <th>{{ t('restocking.submittedOrders.orderDate') }}</th>
              <th>{{ t('restocking.submittedOrders.expectedDelivery') }}</th>
              <th>Items</th>
              <th>{{ t('restocking.submittedOrders.totalCost') }}</th>
              <th>{{ t('restocking.submittedOrders.budget') }}</th>
              <th>{{ t('restocking.submittedOrders.status') }}</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="order in submittedOrders" :key="order.id">
              <td><strong>{{ order.order_number }}</strong></td>
              <td>{{ formatDate(order.order_date) }}</td>
              <td>{{ formatDate(order.expected_delivery) }}</td>
              <td>{{ order.items.length }} items</td>
              <td><strong>{{ formatCurrency(order.total_cost) }}</strong></td>
              <td>{{ formatCurrency(order.budget) }}</td>
              <td><span class="badge info">{{ order.status }}</span></td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, watch, onMounted } from 'vue'
import { api } from '../api'
import { useFilters } from '../composables/useFilters'
import { useI18n } from '../composables/useI18n'

const LEAD_TIMES = {
  'Circuit Boards': 14,
  'Sensors': 10,
  'Actuators': 21,
  'Controllers': 18
}
const DEFAULT_LEAD_TIME = 14

export default {
  name: 'Restocking',
  setup() {
    const { t, currentCurrency, currentLocale } = useI18n()
    const { selectedLocation, selectedCategory, getCurrentFilters } = useFilters()

    const loading = ref(true)
    const error = ref(null)
    const recommendations = ref([])
    const submittedOrders = ref([])
    const budget = ref(0)
    const isSubmitting = ref(false)
    const orderSuccess = ref(false)
    const orderError = ref(null)

    const maxBudget = computed(() => {
      const total = recommendations.value.reduce((sum, item) => sum + item.line_cost, 0)
      return Math.ceil(total / 10000) * 10000 || 100000
    })

    // Greedy auto-selection: walk sorted list, include if it fits in remaining budget
    const selectedItems = computed(() => {
      let remaining = budget.value
      const selected = []
      for (const item of recommendations.value) {
        if (item.line_cost <= remaining) {
          selected.push(item)
          remaining -= item.line_cost
        }
      }
      return selected
    })

    const selectedTotalCost = computed(() =>
      selectedItems.value.reduce((sum, i) => sum + i.line_cost, 0)
    )

    const isSelected = (item) =>
      selectedItems.value.some(s => s.sku === item.sku)

    const maxLeadTime = computed(() => {
      if (selectedItems.value.length === 0) return DEFAULT_LEAD_TIME
      return Math.max(...selectedItems.value.map(item =>
        LEAD_TIMES[item.category] ?? DEFAULT_LEAD_TIME
      ))
    })

    const todayStr = () => new Date().toISOString().split('T')[0]

    const expectedDelivery = computed(() => {
      const d = new Date()
      d.setDate(d.getDate() + maxLeadTime.value)
      return d.toISOString().split('T')[0]
    })

    const currencySymbol = computed(() =>
      currentCurrency.value === 'JPY' ? '¥' : '$'
    )

    const formatCurrency = (val) => {
      const sym = currencySymbol.value
      return `${sym}${Number(val).toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 })}`
    }

    const formatDate = (dateStr) => {
      const locale = currentLocale.value === 'ja' ? 'ja-JP' : 'en-US'
      return new Date(dateStr).toLocaleDateString(locale, { year: 'numeric', month: 'short', day: 'numeric' })
    }

    const todayFormatted = computed(() => formatDate(todayStr()))
    const expectedDeliveryFormatted = computed(() => formatDate(expectedDelivery.value))

    const leadTime = (category) => LEAD_TIMES[category] ?? DEFAULT_LEAD_TIME

    const loadData = async () => {
      try {
        loading.value = true
        error.value = null
        const filters = getCurrentFilters()
        const [recs, orders] = await Promise.all([
          api.getRestockingRecommendations({ warehouse: filters.warehouse, category: filters.category }),
          api.getRestockingOrders()
        ])
        recommendations.value = recs
        submittedOrders.value = orders
        // Set budget to 50% of total cost as a sensible starting point
        const totalCost = recs.reduce((s, i) => s + i.line_cost, 0)
        budget.value = Math.round(totalCost * 0.5 / 1000) * 1000
      } catch (err) {
        error.value = 'Failed to load restocking data: ' + err.message
      } finally {
        loading.value = false
      }
    }

    watch([selectedLocation, selectedCategory], loadData)

    const placeOrder = async () => {
      if (selectedItems.value.length === 0 || isSubmitting.value) return
      try {
        isSubmitting.value = true
        orderError.value = null
        const payload = {
          order_date: todayStr(),
          expected_delivery: expectedDelivery.value,
          total_cost: selectedTotalCost.value,
          budget: budget.value,
          items: selectedItems.value.map(item => ({
            sku: item.sku,
            name: item.name,
            category: item.category,
            restock_qty: item.restock_qty,
            unit_cost: item.unit_cost,
            line_cost: item.line_cost
          }))
        }
        const newOrder = await api.createRestockingOrder(payload)
        submittedOrders.value = [newOrder, ...submittedOrders.value]
        orderSuccess.value = true
        setTimeout(() => { orderSuccess.value = false }, 4000)
      } catch (err) {
        orderError.value = t('restocking.orderError') + ': ' + err.message
      } finally {
        isSubmitting.value = false
      }
    }

    onMounted(loadData)

    return {
      t,
      loading, error,
      recommendations, submittedOrders,
      budget, maxBudget,
      selectedItems, selectedTotalCost,
      isSelected, isSubmitting,
      orderSuccess, orderError,
      todayFormatted, expectedDeliveryFormatted,
      formatCurrency, formatDate, leadTime,
      placeOrder
    }
  }
}
</script>

<style scoped>
.budget-slider-area {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  padding: 0.75rem 0;
}

.budget-slider {
  width: 100%;
  accent-color: #2563eb;
  height: 6px;
  cursor: pointer;
}

.budget-stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
}

.budget-stat {
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  padding: 0.75rem 1rem;
}

.budget-stat-label {
  font-size: 0.75rem;
  font-weight: 600;
  color: #64748b;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  margin-bottom: 0.25rem;
}

.budget-stat-value {
  font-size: 1.25rem;
  font-weight: 700;
  color: #0f172a;
}

.budget-stat.used .budget-stat-value {
  color: #dc2626;
}

.budget-stat.remaining .budget-stat-value {
  color: #059669;
}

.slider-hint {
  font-size: 0.813rem;
  color: #64748b;
  font-style: italic;
}

.order-actions {
  display: flex;
  align-items: center;
  gap: 1.25rem;
}

.order-meta {
  font-size: 0.875rem;
  color: #64748b;
}

.btn-place-order {
  background: #2563eb;
  color: white;
  border: none;
  padding: 0.625rem 1.5rem;
  border-radius: 6px;
  font-weight: 600;
  font-size: 0.875rem;
  cursor: pointer;
  transition: background 0.2s;
}

.btn-place-order:hover:not(:disabled) {
  background: #1d4ed8;
}

.btn-place-order:disabled {
  background: #94a3b8;
  cursor: not-allowed;
}

.row-selected td {
  background: #eff6ff;
}

.row-selected:hover td {
  background: #dbeafe;
}

.row-unaffordable td {
  color: #94a3b8;
}

.qty-low {
  color: #dc2626;
  font-weight: 700;
}

.success-toast {
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  color: #065f46;
  padding: 0.875rem 1rem;
  border-radius: 8px;
  margin-top: 1rem;
  font-weight: 500;
}

.restocking-orders-section {
  border-left: 4px solid #2563eb;
}
</style>
