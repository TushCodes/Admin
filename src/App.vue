<script setup>
import { ref } from 'vue'

const tabs = [
  { id: 'dashboard', label: 'Dashboard', desc: 'Overview & quick actions', badge: 1286 },
  { id: 'consignment', label: 'Consignments', desc: 'Search and update records', badge: 42 },
  { id: 'leads', label: 'Leads', desc: 'Follow-ups & pipeline', badge: 243 },
]

const activeTab = ref('dashboard')
const isCollapsed = ref(false)

function toggleSidebar() {
  isCollapsed.value = !isCollapsed.value
}

const dashboardState = ref({ search: '', notes: '' })
const consignmentState = ref({ reference: '', carrier: '', remarks: '' })
const leadsState = ref({ filter: '', followUp: '' })

function switchTab(id) {
  activeTab.value = id
}

function getLabel(id) {
  const t = tabs.find(x => x.id === id)
  return t ? t.label : ''
}

function getDesc(id) {
  const t = tabs.find(x => x.id === id)
  return t ? t.desc : ''
}
</script>

<template>
  <main class="min-h-screen app-bg p-0 flex flex-col md:flex-row font-sans text-slate-800">
    <!-- Sidebar -->
    <aside :class="['sidebar shrink-0 border-r border-[#0f6b3f]/20 flex flex-col shadow-xl z-20 transition-all duration-300', isCollapsed ? 'w-20' : 'w-64']">
      <div class="h-16 flex items-center justify-center border-b border-white/10 px-4" :class="isCollapsed ? 'px-0' : ''">
        <div v-if="!isCollapsed" class="flex items-center gap-2 font-bold text-xl tracking-tight text-white">
          <div class="w-8 h-8 rounded-lg bg-gradient-to-br from-[#28b24a] to-[#1f9a3e] flex items-center justify-center text-white shadow-lg shadow-[#28b24a]/30">G</div>
          Gram SCS
        </div>
        <div v-else class="w-10 h-10 rounded-lg bg-gradient-to-br from-[#28b24a] to-[#1f9a3e] flex items-center justify-center text-white font-bold text-lg shadow-lg">G</div>
      </div>

      <div class="p-3 flex-1 flex flex-col gap-1 overflow-y-auto">
        <nav class="space-y-1">
          <button
            v-for="tab in tabs"
            :key="tab.id"
            @click="switchTab(tab.id)"
            :class="['w-full flex items-center gap-3 px-3 py-2.5 rounded-xl transition-all duration-200 group relative', activeTab === tab.id ? 'active shadow-lg' : 'hover:bg-white/5']"
          >
            <div class="flex-shrink-0" :class="activeTab === tab.id ? 'text-white' : 'text-emerald-500/60 group-hover:text-white'">
              <svg v-if="tab.id === 'dashboard'" xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 13h8V3H3v10zM3 21h8v-6H3v6zM13 21h8V11h-8v10zM13 3v6h8V3h-8z" />
              </svg>
              <svg v-else-if="tab.id === 'consignment'" xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" viewBox="0 0 24 24" fill="none" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 7h18M3 12h18M3 17h18" />
              </svg>
              <svg v-else-if="tab.id === 'leads'" xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" viewBox="0 0 24 24" fill="none" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5V4H2v16h5m10 0v-6a4 4 0 10-8 0v6" />
              </svg>
            </div>
            <div v-if="!isCollapsed" class="flex flex-col items-start flex-1 overflow-hidden">
              <span class="text-sm font-semibold whitespace-nowrap" :class="activeTab === tab.id ? 'text-white' : 'text-slate-300 group-hover:text-white'">{{ tab.label }}</span>
            </div>
            <span v-if="!isCollapsed && tab.badge" class="badge ml-auto text-xs font-bold">{{ tab.badge }}</span>
          </button>
        </nav>
      </div>

      <!-- Bottom Toggle -->
      <div class="p-4 border-t border-white/10">
        <button @click="toggleSidebar" class="w-full flex items-center justify-center p-2 rounded-lg hover:bg-white/10 text-emerald-100 opacity-60 hover:opacity-100 transition">
          <svg v-if="!isCollapsed" xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 19l-7-7 7-7m8 14l-7-7 7-7" />
          </svg>
          <svg v-else xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 5l7 7-7 7M5 5l7 7-7 7" />
          </svg>
        </button>
      </div>
    </aside>

    <!-- Main Content -->
    <div class="flex-1 flex flex-col min-w-0 max-h-screen overflow-hidden">
      <!-- Header -->
      <header class="h-16 bg-white flex items-center justify-between shrink-0 shadow-[0_4px_20px_-2px_rgba(9,38,21,0.05)] z-10 px-6 sm:px-8">
        <div>
          <h1 class="text-xl font-bold text-slate-800 tracking-tight flex items-center gap-3">
            {{ getLabel(activeTab) }}
            <span class="text-xs font-semibold px-2 py-1 bg-slate-100  text-slate-600  rounded-full">v2.0</span>
          </h1>
        </div>
        <div class="flex items-center gap-4">
          <div class="relative cursor-pointer hover:opacity-80 transition group">
            <div class="w-9 h-9 rounded-full bg-[#f6fbf7] border border-[#28b24a]/20 flex items-center justify-center text-sm font-bold text-slate-600 ">
              OP
            </div>
          </div>
        </div>
      </header>

      <!-- Content Scroll Area -->
      <main class="flex-1 overflow-y-auto p-6 sm:p-8 tab-panel">
        <div class="max-w-6xl mx-auto">

          <!-- DASHBOARD -->
          <div v-show="activeTab === 'dashboard'" class="space-y-6">
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
              <article class="card p-6 border-l-slate-300  border-l-[#28b24a] hover:-translate-y-1 transition-transform">
                <p class="text-sm font-medium text-slate-500 uppercase tracking-wider">Total Consignments</p>
                <p class="mt-2 text-3xl font-black text-slate-800">1,286</p>
              </article>
              <article class="card p-6 border-l-slate-300  border-l-[#0f6b3f] hover:-translate-y-1 transition-transform">
                <p class="text-sm font-medium text-slate-500 uppercase tracking-wider">Open Leads</p>
                <p class="mt-2 text-3xl font-black text-slate-800">243</p>
              </article>
              <article class="card p-6 border-l-slate-300  border-l-[#1f9a3e] hover:-translate-y-1 transition-transform">
                <p class="text-sm font-medium text-slate-500 uppercase tracking-wider">Pending Follow-ups</p>
                <p class="mt-2 text-3xl font-black text-slate-800">37</p>
              </article>
            </div>

            <div class="grid gap-6 md:grid-cols-2">
              <div class="card p-6 flex flex-col">
                <h2 class="text-lg font-bold text-slate-800 mb-4 flex items-center gap-2">
                   Quick Notes
                </h2>
                <div class="space-y-4">
                  <input
                    v-model="dashboardState.search"
                    type="text"
                    class="w-full px-4 py-2 text-sm"
                    placeholder="Search tasks..."
                  >
                  <textarea
                    v-model="dashboardState.notes"
                    rows="4"
                    class="w-full px-4 py-2 text-sm resize-none"
                    placeholder="Write action items (persists during session)"
                  ></textarea>
                </div>
              </div>
              <div class="card p-6">
                <h2 class="text-lg font-bold text-slate-800 mb-4">Recent Activity</h2>
                <ul class="space-y-3">
                  <li v-for="n in 6" :key="'dashboard-item-' + n" class="flex gap-3 text-sm text-slate-600 pb-3 border-b border-slate-100 last:border-0 last:pb-0">
                    <span class="w-2 h-2 mt-1.5 rounded-full bg-[#28b24a] shrink-0"></span>
                    <span>Consignment <strong class="text-slate-800">CN-{{ 1000 + n }}</strong> status changed to In Transit.</span>
                  </li>
                </ul>
              </div>
            </div>
          </div>

          <!-- CONSIGNMENTS -->
          <div v-show="activeTab === 'consignment'" class="space-y-6">
            <div class="card p-6">
              <div class="flex items-center justify-between mb-4">
                <h2 class="text-lg font-bold text-slate-800">Create Consignment</h2>
                <button class="btn-primary">Save Draft</button>
              </div>
              <div class="grid gap-6 md:grid-cols-2">
                <div class="space-y-4">
                  <label class="block space-y-1.5 text-sm font-medium text-slate-700">
                    <span>Reference ID</span>
                    <input v-model="consignmentState.reference" type="text" class="w-full px-4 py-2 text-sm" placeholder="CN-001">
                  </label>
                  <label class="block space-y-1.5 text-sm font-medium text-slate-700">
                    <span>Carrier</span>
                    <input v-model="consignmentState.carrier" type="text" class="w-full px-4 py-2 text-sm" placeholder="TYS Logistics">
                  </label>
                </div>
                <label class="block space-y-1.5 text-sm font-medium text-slate-700 h-full">
                  <span>Remarks</span>
                  <textarea v-model="consignmentState.remarks" class="w-full px-4 py-2 text-sm h-[calc(100%-1.5rem)] resize-none" placeholder="Add routing instructions..."></textarea>
                </label>
              </div>
            </div>

            <div class="card overflow-hidden">
              <div class="px-6 py-4 border-b border-slate-100 flex justify-between items-center bg-white">
                <h3 class="font-bold text-slate-800">Active Records</h3>
              </div>
              <div class="overflow-x-auto">
                <table class="w-full text-left text-sm whitespace-nowrap">
                  <thead class="bg-slate-50  text-slate-600 ">
                    <tr>
                      <th class="px-6 py-3 font-semibold uppercase tracking-wider text-xs">Reference</th>
                      <th class="px-6 py-3 font-semibold uppercase tracking-wider text-xs">Status</th>
                      <th class="px-6 py-3 font-semibold uppercase tracking-wider text-xs">ETA</th>
                      <th class="px-6 py-3 font-semibold uppercase tracking-wider text-xs text-right">Action</th>
                    </tr>
                  </thead>
                  <tbody class="divide-y divide-slate-100">
                    <tr v-for="n in 12" :key="'consignment-row-' + n" class="hover:bg-slate-50 transition-colors">
                      <td class="px-6 py-4 font-medium text-slate-800">CN-{{ (1000 + n).toString() }}</td>
                      <td class="px-6 py-4">
                        <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium bg-emerald-100 text-emerald-800">
                          In Transit
                        </span>
                      </td>
                      <td class="px-6 py-4 text-slate-500">{{ n }} days</td>
                      <td class="px-6 py-4 text-right">
                        <button class="text-emerald-600 hover:text-emerald-800 font-medium">View</button>
                      </td>
                    </tr>
                  </tbody>
                </table>
              </div>
            </div>
          </div>

          <!-- LEADS -->
          <div v-show="activeTab === 'leads'" class="space-y-6">
            <div class="card p-6">
              <h2 class="text-lg font-bold text-slate-800 mb-4">Pipeline Filters</h2>
              <div class="grid gap-6 md:grid-cols-2">
                <label class="block space-y-1.5 text-sm md text-slate-700">
                  <span>Source</span>
                  <input v-model="leadsState.filter" type="text" class="w-full px-4 py-2 text-sm" placeholder="LinkedIn, Referral...">
                </label>
                <label class="block space-y-1.5 text-sm md text-slate-700">
                  <span>Follow-up Date</span>
                  <input v-model="leadsState.followUp" type="text" class="w-full px-4 py-2 text-sm" placeholder="Tomorrow 11:00 AM">
                </label>
              </div>
            </div>

            <div class="grid gap-4 sm:grid-cols-2 lg:grid-cols-3">
              <article v-for="n in 9" :key="'lead-item-' + n" class="card p-5 group hover:shadow-lg hover:-translate-y-0.5 transition-all">
                <div class="flex justify-between items-start mb-2">
                  <p class="font-bold text-slate-800 group-hover:text-[#28b24a] transition-colors">Lead #{{ n }}</p>
                  <span class="w-2 h-2 rounded-full bg-amber-400"></span>
                </div>
                <p class="text-sm text-slate-500">Interested in premium consignment tracking setup and API access.</p>
                <div class="mt-4 pt-4 border-t border-slate-100 flex items-center justify-between text-xs font-semibold text-slate-400">
                  <span>Updated 2h ago</span>
                  <button class="text-[#28b24a] hover:underline">Contact</button>
                </div>
              </article>
            </div>
          </div>
          
        </div>
      </main>
    </div>
  </main>
</template>
