<template>
  <div class="flex h-screen">
    <!-- Sidebar -->
    <div class="w-72 bg-gray-900 p-4 flex flex-col gap-4 overflow-y-auto">
      <h1 class="text-xl font-bold text-blue-400">天文星图渲染器</h1>

      <!-- Search -->
      <div>
        <input v-model="store.searchQuery" placeholder="搜索天体..." class="w-full bg-gray-800 rounded px-3 py-2 text-sm" />
        <div v-if="store.filteredStars.length" class="mt-1">
          <div v-for="s in store.filteredStars" :key="s.name"
            @click="store.selectedStar = s"
            class="bg-gray-800 p-2 rounded mt-1 cursor-pointer hover:bg-gray-700 text-sm">
            {{ s.name }} <span class="text-gray-400">mag {{ s.mag }}</span>
          </div>
        </div>
      </div>

      <!-- Time Travel -->
      <div>
        <label class="text-gray-400 text-xs">时间旅行</label>
        <input type="datetime-local" v-model="dateStr" @input="updateDate"
          class="w-full bg-gray-800 rounded px-3 py-2 text-sm" />
      </div>

      <!-- Location -->
      <div>
        <label class="text-gray-400 text-xs">纬度: {{ store.latitude.toFixed(1) }}°</label>
        <input type="range" v-model.number="store.latitude" min="-90" max="90" step="0.1" class="w-full" />
      </div>

      <!-- Zoom -->
      <div>
        <label class="text-gray-400 text-xs">缩放: {{ store.zoom.toFixed(1) }}x</label>
        <input type="range" v-model.number="store.zoom" min="0.3" max="3" step="0.1" class="w-full" />
      </div>

      <!-- Toggles -->
      <div class="flex flex-col gap-2">
        <label class="flex items-center gap-2 text-sm">
          <input type="checkbox" v-model="store.showLabels" /> 星名标签
        </label>
        <label class="flex items-center gap-2 text-sm">
          <input type="checkbox" v-model="store.showConstLines" /> 星座连线
        </label>
        <label class="flex items-center gap-2 text-sm">
          <input type="checkbox" v-model="store.showGrid" /> 坐标网格
        </label>
      </div>

      <!-- Custom Views -->
      <div>
        <h4 class="text-gray-400 text-xs mb-2">自定义视图</h4>
        <div class="flex gap-2">
          <input v-model="newViewName" placeholder="视图名称..."
            @keyup.enter="handleSaveView"
            class="flex-1 bg-gray-800 rounded px-3 py-1.5 text-sm" />
          <button @click="handleSaveView"
            :disabled="!newViewName.trim()"
            class="bg-blue-600 hover:bg-blue-500 disabled:opacity-40 disabled:cursor-not-allowed rounded px-3 py-1.5 text-sm font-medium">
            保存
          </button>
        </div>
        <div v-if="store.customViews.length" class="mt-2 flex flex-col gap-1.5">
          <div v-for="view in store.customViews" :key="view.id"
            class="flex items-center gap-2 bg-gray-800 rounded px-3 py-2 group">
            <button @click="handleApplyView(view)"
              class="flex-1 text-left hover:text-blue-400 transition-colors"
              :title="`标签:${view.showLabels ? '✓' : '✗'} 连线:${view.showConstLines ? '✓' : '✗'} 网格:${view.showGrid ? '✓' : '✗'}\n缩放:${view.zoom?.toFixed(1) || 1}x 纬度:${view.latitude?.toFixed(1) || 39.9}°`">
              <div class="text-sm font-medium truncate">{{ view.name }}</div>
              <div class="flex items-center gap-2 mt-0.5">
                <span class="text-xs">
                  <span :class="view.showLabels ? 'text-green-400' : 'text-gray-600'">标</span>
                  <span :class="view.showConstLines ? 'text-green-400' : 'text-gray-600'">线</span>
                  <span :class="view.showGrid ? 'text-green-400' : 'text-gray-600'">网</span>
                </span>
                <span class="text-gray-500 text-xs">
                  {{ view.zoom?.toFixed(1) || 1 }}x
                </span>
                <span class="text-gray-500 text-xs">
                  {{ view.latitude?.toFixed(0) || 40 }}°
                </span>
              </div>
            </button>
            <div class="flex flex-col gap-1 opacity-0 group-hover:opacity-100 transition-opacity">
              <button @click="handleUpdateView(view.id)"
                class="text-gray-400 hover:text-yellow-400 text-xs"
                title="用当前设置更新此视图">
                ↻
              </button>
              <button @click="handleDeleteView(view.id)"
                class="text-gray-400 hover:text-red-400 text-xs"
                title="删除此视图">
                ✕
              </button>
            </div>
          </div>
        </div>
        <p v-else class="text-gray-600 text-xs mt-2">暂无保存的视图，调整开关后输入名称保存</p>
      </div>

      <!-- Star Info -->
      <div v-if="store.selectedStar" class="bg-gray-800 rounded-xl p-3">
        <h3 class="text-amber-400 font-bold">{{ store.selectedStar.name }}</h3>
        <div class="text-xs text-gray-300 mt-2 space-y-1">
          <p>赤经: {{ store.selectedStar.ra.toFixed(2) }}h</p>
          <p>赤纬: {{ store.selectedStar.dec.toFixed(2) }}°</p>
          <p>视星等: {{ store.selectedStar.mag }}</p>
          <p>光谱型: {{ store.selectedStar.spectral }}</p>
        </div>
      </div>

      <!-- Constellation list -->
      <div class="text-xs">
        <h4 class="text-gray-400 mb-1">可见星座</h4>
        <div v-for="c in store.CONSTELLATIONS" :key="c.name" class="py-1 text-gray-300">
          {{ c.nameCn }} <span class="text-gray-500">({{ c.name }})</span>
        </div>
      </div>

      <div class="text-xs text-gray-500 mt-auto">
        LST: {{ store.localSiderealTime.toFixed(2) }}h
      </div>
    </div>

    <!-- Sky Canvas -->
    <div class="flex-1 relative">
      <StarCanvas />
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { useSkyStore } from './store/sky'
import StarCanvas from './components/StarCanvas.vue'

const store = useSkyStore()
const dateStr = ref(new Date().toISOString().slice(0, 16))
function updateDate() { store.viewDate = new Date(dateStr.value) }

const newViewName = ref('')
function handleSaveView() {
  const name = newViewName.value.trim()
  if (!name) return
  store.saveCustomView(name)
  newViewName.value = ''
}

function handleApplyView(view: any) {
  store.applyCustomView(view)
  dateStr.value = store.viewDate.toISOString().slice(0, 16)
}

function handleUpdateView(id: string) {
  store.updateCustomView(id)
}

function handleDeleteView(id: string) {
  store.deleteCustomView(id)
}
</script>
