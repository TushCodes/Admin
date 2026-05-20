<script setup>
import { nextTick, reactive, ref } from 'vue'

const tabs = [
  { id: 'dashboard', label: 'Dashboard' },
  { id: 'consignment', label: 'Consignment Details' },
  { id: 'leads', label: 'Leads Captured' },
]

const activeTab = ref('dashboard')
const scrollPositions = reactive({
  dashboard: 0,
  consignment: 0,
  leads: 0,
})

const dashboardPanel = ref(null)
const consignmentPanel = ref(null)
const leadsPanel = ref(null)

const dashboardState = reactive({
  search: '',
  notes: '',
})

const consignmentState = reactive({
  reference: '',
  carrier: '',
  remarks: '',
})

const leadsState = reactive({
  filter: '',
  followUp: '',
})

const panelRefByTab = {
  dashboard: dashboardPanel,
  consignment: consignmentPanel,
  leads: leadsPanel,
}

const switchTab = async (nextTab) => {
  const currentPanel = panelRefByTab[activeTab.value].value
  if (currentPanel) {
    scrollPositions[activeTab.value] = currentPanel.scrollTop
  }

  activeTab.value = nextTab

  await nextTick()
  const nextPanel = panelRefByTab[nextTab].value
  if (nextPanel) {
    nextPanel.scrollTop = scrollPositions[nextTab] || 0
  }
}

const rememberScroll = (tabId) => {
  const panel = panelRefByTab[tabId].value
  if (panel) {
    scrollPositions[tabId] = panel.scrollTop
  }
}
</script>

<template>
  <main class="min-h-screen bg-slate-100 p-4 sm:p-6 lg:p-8">
    <section class="mx-auto max-w-6xl rounded-2xl border border-slate-200 bg-white shadow-sm">
      <header class="border-b border-slate-200 px-6 py-4">
        <h1 class="text-xl font-semibold text-slate-900">Admin Dashboard</h1>
        <p class="mt-1 text-sm text-slate-500">Single-page view with stateful tabs</p>
      </header>

      <nav class="flex flex-wrap gap-2 border-b border-slate-200 px-4 py-3" aria-label="Admin tabs">
        <button
          v-for="tab in tabs"
          :key="tab.id"
          type="button"
          class="rounded-lg px-4 py-2 text-sm font-medium transition"
          :class="activeTab === tab.id
            ? 'bg-slate-900 text-white'
            : 'bg-slate-100 text-slate-600 hover:bg-slate-200'"
          @click="switchTab(tab.id)"
        >
          {{ tab.label }}
        </button>
      </nav>

      <div class="p-4 sm:p-6">
        <section
          v-show="activeTab === 'dashboard'"
          ref="dashboardPanel"
          class="tab-panel"
          @scroll="rememberScroll('dashboard')"
        >
          <div class="grid gap-4 md:grid-cols-3">
            <article class="rounded-xl bg-slate-50 p-4">
              <p class="text-sm text-slate-500">Total Consignments</p>
              <p class="mt-2 text-2xl font-semibold text-slate-900">1,286</p>
            </article>
            <article class="rounded-xl bg-slate-50 p-4">
              <p class="text-sm text-slate-500">Open Leads</p>
              <p class="mt-2 text-2xl font-semibold text-slate-900">243</p>
            </article>
            <article class="rounded-xl bg-slate-50 p-4">
              <p class="text-sm text-slate-500">Pending Follow-ups</p>
              <p class="mt-2 text-2xl font-semibold text-slate-900">37</p>
            </article>
          </div>

          <div class="mt-6 space-y-3 rounded-xl border border-slate-200 p-4">
            <h2 class="text-sm font-semibold text-slate-900">Quick Notes</h2>
            <input
              v-model="dashboardState.search"
              type="text"
              class="w-full rounded-lg border border-slate-300 px-3 py-2 text-sm outline-none ring-slate-300 focus:ring"
              placeholder="Search consignments"
            >
            <textarea
              v-model="dashboardState.notes"
              rows="4"
              class="w-full rounded-lg border border-slate-300 px-3 py-2 text-sm outline-none ring-slate-300 focus:ring"
              placeholder="Write notes (will stay while switching tabs)"
            />
          </div>

          <ul class="mt-6 space-y-2">
            <li v-for="n in 15" :key="`dashboard-item-${n}`" class="rounded-lg bg-slate-50 px-3 py-2 text-sm text-slate-600">
              Daily update {{ n }}
            </li>
          </ul>
        </section>

        <section
          v-show="activeTab === 'consignment'"
          ref="consignmentPanel"
          class="tab-panel"
          @scroll="rememberScroll('consignment')"
        >
          <div class="rounded-xl border border-slate-200 p-4">
            <h2 class="text-sm font-semibold text-slate-900">Consignment Form</h2>
            <div class="mt-4 grid gap-4 md:grid-cols-2">
              <label class="space-y-1 text-sm text-slate-600">
                <span>Reference ID</span>
                <input
                  v-model="consignmentState.reference"
                  type="text"
                  class="w-full rounded-lg border border-slate-300 px-3 py-2 outline-none ring-slate-300 focus:ring"
                  placeholder="CN-001"
                >
              </label>
              <label class="space-y-1 text-sm text-slate-600">
                <span>Carrier</span>
                <input
                  v-model="consignmentState.carrier"
                  type="text"
                  class="w-full rounded-lg border border-slate-300 px-3 py-2 outline-none ring-slate-300 focus:ring"
                  placeholder="TYS Logistics"
                >
              </label>
            </div>
            <label class="mt-4 block space-y-1 text-sm text-slate-600">
              <span>Remarks</span>
              <textarea
                v-model="consignmentState.remarks"
                rows="5"
                class="w-full rounded-lg border border-slate-300 px-3 py-2 outline-none ring-slate-300 focus:ring"
                placeholder="Unsaved changes should remain after tab switch"
              />
            </label>
          </div>

          <table class="mt-6 min-w-full overflow-hidden rounded-xl border border-slate-200 text-left text-sm">
            <thead class="bg-slate-100 text-slate-600">
              <tr>
                <th class="px-3 py-2">Reference</th>
                <th class="px-3 py-2">Status</th>
                <th class="px-3 py-2">ETA</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="n in 20" :key="`consignment-row-${n}`" class="border-t border-slate-200">
                <td class="px-3 py-2">CN-{{ (1000 + n).toString() }}</td>
                <td class="px-3 py-2">In Transit</td>
                <td class="px-3 py-2">{{ n }} days</td>
              </tr>
            </tbody>
          </table>
        </section>

        <section
          v-show="activeTab === 'leads'"
          ref="leadsPanel"
          class="tab-panel"
          @scroll="rememberScroll('leads')"
        >
          <div class="rounded-xl border border-slate-200 p-4">
            <h2 class="text-sm font-semibold text-slate-900">Leads Pipeline</h2>
            <div class="mt-4 grid gap-4 md:grid-cols-2">
              <label class="space-y-1 text-sm text-slate-600">
                <span>Filter by source</span>
                <input
                  v-model="leadsState.filter"
                  type="text"
                  class="w-full rounded-lg border border-slate-300 px-3 py-2 outline-none ring-slate-300 focus:ring"
                  placeholder="LinkedIn, Referral..."
                >
              </label>
              <label class="space-y-1 text-sm text-slate-600">
                <span>Next follow-up</span>
                <input
                  v-model="leadsState.followUp"
                  type="text"
                  class="w-full rounded-lg border border-slate-300 px-3 py-2 outline-none ring-slate-300 focus:ring"
                  placeholder="Call tomorrow 11:00 AM"
                >
              </label>
            </div>
          </div>

          <div class="mt-6 space-y-2">
            <article v-for="n in 18" :key="`lead-item-${n}`" class="rounded-lg border border-slate-200 p-3">
              <p class="font-medium text-slate-800">Lead #{{ n }}</p>
              <p class="text-sm text-slate-500">Interested in premium consignment tracking.</p>
            </article>
          </div>
        </section>
      </div>
    </section>
  </main>
</template>
