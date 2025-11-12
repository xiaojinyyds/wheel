<script setup>
import { ref, onMounted, watch, computed } from 'vue'
import Wheel from './components/Wheel.vue'
import OptionsPanel from './components/OptionsPanel.vue'

const STORAGE_KEY = 'wheel_options_v1'
const options = ref([])
const result = ref('')
const wheelRef = ref(null)
const spinning = ref(false)

// controls
const direction = ref('random') // 'random' | 'cw' | 'ccw'
const durationSec = ref(5)
const turns = ref(2)
const segments = ref(null) // null -> options.length
const segEffective = computed(() => {
  const n = options.value.length
  const m = segments.value == null ? n : Math.max(1, Math.floor(segments.value))
  return m
})

onMounted(() => {
  const saved = localStorage.getItem(STORAGE_KEY)
  if (saved) {
    try { options.value = JSON.parse(saved) } catch { options.value = [] }
  } else {
    options.value = ['吃饭', '学习', '运动', '休息']
  }
})

watch(options, (v) => {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(v))
}, { deep: true })

async function start() {
  if (spinning.value || !wheelRef.value) return
  spinning.value = true
  const r = await wheelRef.value.spin({ direction: direction.value, durationSec: durationSec.value, turns: turns.value })
  result.value = r || ''
  spinning.value = false
  if (result.value) showModal.value = true
}

function resetWheel() {
  wheelRef.value?.reset(0)
  result.value = ''
}

const showModal = ref(false)
function closeModal() { showModal.value = false }
</script>

<template>
  <div>
    <h1>做什么大转盘</h1>
    <Wheel ref="wheelRef" :options="options" :segments="segEffective" :direction="direction" :durationSec="durationSec" :turns="turns" />
    <div class="controls">
      <button :disabled="spinning || options.length < 2" @click="start">开始</button>
      <button :disabled="spinning" @click="resetWheel">重置</button>
      <span class="hint" v-if="options.length < 2">至少需要2个选项</span>
    </div>
    <div class="config">
      <div class="row">
        <label>方向</label>
        <select v-model="direction">
          <option value="random">随机</option>
          <option value="cw">顺时针</option>
          <option value="ccw">逆时针</option>
        </select>
      </div>
      <div class="row">
        <label>时长(s)</label>
        <input type="number" min="1" max="10" step="0.5" v-model.number="durationSec" />
      </div>
      <div class="row">
        <label>圈数</label>
        <input type="number" min="0" step="1" v-model.number="turns" />
      </div>
      <div class="row">
        <label>分区数</label>
        <input type="number" min="1" step="1" v-model.number="segments" placeholder="留空=等于选项数" />
        <small>例如 4 个选项可填 8 或 12；等概率通过重复映射实现。</small>
      </div>
    </div>
    <p v-if="result">结果：<strong>{{ result }}</strong></p>
    <OptionsPanel v-model="options" />

    <div v-if="showModal" class="modal" @click.self="closeModal">
      <div class="dialog">
        <h2>结果</h2>
        <p class="winner">{{ result }}</p>
        <div class="actions">
          <button @click="closeModal">好的</button>
        </div>
      </div>
    </div>
  </div>
  
</template>

<style scoped>
.controls { display: flex; gap: 12px; align-items: center; justify-content: center; margin: 16px 0; }
.hint { color: #888; font-size: 14px; }
.config { display: grid; gap: 8px; max-width: 520px; margin: 0 auto 12px; text-align: left; }
.row { display: grid; grid-template-columns: 80px 1fr; gap: 8px; align-items: center; }
.row small { grid-column: 2 / span 1; color: #888; }
.modal { position: fixed; inset: 0; background: rgba(0,0,0,0.5); display: grid; place-items: center; }
.dialog { background: #1f1f1f; color: inherit; padding: 20px 24px; border-radius: 12px; min-width: 280px; box-shadow: 0 10px 30px rgba(0,0,0,0.4); }
.winner { font-size: 20px; font-weight: 700; margin: 12px 0 4px; }
.actions { text-align: right; }
</style>
