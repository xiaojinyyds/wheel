<script setup>
import { computed, defineExpose, onBeforeUnmount, ref, watch } from 'vue'

const props = defineProps({
  options: { type: Array, required: true },
  // Total number of visual segments on the wheel. If not provided, defaults to options.length
  segments: { type: Number, default: null },
  // 'random' | 'cw' | 'ccw'
  direction: { type: String, default: 'random' },
  // Fixed duration in seconds; if null, a random 3-10s is used
  durationSec: { type: Number, default: null },
  // Whole turns to spin before landing (integer). Defaults to 2.
  turns: { type: Number, default: 2 }
})

const size = 400
const cx = size / 2
const cy = size / 2
const r = size * 0.45

const angle = ref(0)
const duration = ref(0)
const spinning = ref(false)
let resolveSpin = null

function polarToCartesian(cx, cy, r, deg) {
  const rad = (deg - 90) * Math.PI / 180
  return { x: cx + r * Math.cos(rad), y: cy + r * Math.sin(rad) }
}

function arcPath(startAngle, endAngle) {
  const start = polarToCartesian(cx, cy, r, endAngle)
  const end = polarToCartesian(cx, cy, r, startAngle)
  const largeArc = endAngle - startAngle <= 180 ? 0 : 1
  return `M ${cx} ${cy} L ${start.x} ${start.y} A ${r} ${r} 0 ${largeArc} 0 ${end.x} ${end.y} Z`
}

const segCount = computed(() => {
  const n = props.options?.length || 0
  if (n <= 0) return 0
  const m = typeof props.segments === 'number' && props.segments > 0 ? Math.floor(props.segments) : n
  return m
})
const segAngle = computed(() => segCount.value > 0 ? 360 / segCount.value : 0)

const slices = computed(() => {
  const n = props.options.length
  const m = segCount.value
  const s = segAngle.value
  const list = []
  for (let i = 0; i < m; i++) {
    const start = i * s
    const end = (i + 1) * s
    const path = arcPath(start, end)
    const hue = Math.floor((i / m) * 360)
    const fill = `hsl(${hue}, 70%, 55%)`
    const mid = start + s / 2
    const label = n > 0 ? props.options[i % n] : ''
    list.push({ index: i, label, path, fill, mid })
  }
  return list
})

function normalize(a) {
  let v = a % 360
  if (v < 0) v += 360
  return v
}

function spin(opts = {}) {
  if (spinning.value) return Promise.resolve(null)
  if (!props.options || props.options.length < 2) return Promise.resolve(null)

  const n = props.options.length
  const m = segCount.value
  const s = segAngle.value

  // choose winner option index uniformly
  const winnerOpt = Math.floor(Math.random() * n)
  // find all segments that map to this option (i % n === winnerOpt)
  const candidateSegs = []
  for (let i = 0; i < m; i++) if (i % n === winnerOpt) candidateSegs.push(i)
  const segIdx = candidateSegs[Math.floor(Math.random() * candidateSegs.length)]

  // direction: 1 cw, -1 ccw
  let dirStr = opts.direction ?? props.direction
  if (!['random', 'cw', 'ccw'].includes(dirStr)) dirStr = 'random'
  const dir = dirStr === 'random' ? (Math.random() < 0.5 ? 1 : -1) : (dirStr === 'cw' ? 1 : -1)

  const turnsOpt = typeof opts.turns === 'number' ? opts.turns : props.turns
  const k = Math.max(0, Math.floor(turnsOpt))
  const jitter = (Math.random() - 0.5) * (s / 3)
  const center = segIdx * s + s / 2 + jitter

  // compute delta so that segment center lands at the pointer (0deg)
  // We set the desired final absolute angle (including whole turns), then subtract current angle.
  const desired = (dir > 0 ? (k * 360 - center) : (-k * 360 - center))
  const current = normalize(angle.value)
  const delta = desired - current

  const T = typeof opts.durationSec === 'number' ? opts.durationSec
    : (typeof props.durationSec === 'number' ? props.durationSec : 3 + Math.random() * 7)
  duration.value = Math.max(0.1, Math.min(10, T))
  spinning.value = true

  return new Promise((resolve) => {
    resolveSpin = resolve
    requestAnimationFrame(() => {
      angle.value = angle.value + delta
    })
  }).then(() => {
    angle.value = normalize(angle.value)
    return props.options[winnerOpt]
  })
}

function reset(toAngle = 0) {
  duration.value = 0
  spinning.value = false
  angle.value = normalize(toAngle)
}

defineExpose({ spin, spinning, reset })

function onTransitionEnd(e) {
  if (e.propertyName !== 'transform') return
  if (!spinning.value) return
  spinning.value = false
  const r = resolveSpin
  resolveSpin = null
  if (r) r(true)
}

const wheelStyle = computed(() => ({
  transform: `rotate(${angle.value}deg)`,
  transitionProperty: 'transform',
  transitionTimingFunction: 'cubic-bezier(0.22, 1, 0.36, 1)',
  transitionDuration: `${duration.value}s`,
  transformOrigin: '50% 50%'
}))

watch(() => props.options.length, () => {
  if (spinning.value) return
  angle.value = normalize(angle.value)
})

onBeforeUnmount(() => {
  resolveSpin = null
})
</script>

<template>
  <div class="wheel-wrap">
    <div class="pointer"></div>
    <svg :width="size" :height="size" :viewBox="`0 0 ${size} ${size}`" class="svg">
      <g class="wheel" :style="wheelStyle" @transitionend="onTransitionEnd">
        <g v-for="s in slices" :key="s.index">
          <path :d="s.path" :fill="s.fill" />
          <text :x="cx" :y="cy" :transform="`rotate(${s.mid}, ${cx}, ${cy}) translate(0, -${r * 0.7}) rotate(${-s.mid}, ${cx}, ${cy})`" text-anchor="middle" dominant-baseline="middle" class="label">
            {{ s.label }}
          </text>
        </g>
        <circle :cx="cx" :cy="cy" :r="r * 0.02" fill="#fff"/>
      </g>
    </svg>
  </div>
</template>

<style scoped>
.wheel-wrap { position: relative; width: 420px; height: 420px; margin: 0 auto; }
.svg { width: 100%; height: 100%; display: block; }
.pointer { position: absolute; top: -2px; left: 50%; transform: translateX(-50%); width: 0; height: 0; border-left: 12px solid transparent; border-right: 12px solid transparent; border-top: 20px solid #ffca28; z-index: 2; }
.label { fill: #fff; font-size: 14px; user-select: none; }
</style>
