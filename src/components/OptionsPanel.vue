<script setup>
import { ref, watch, defineEmits, defineProps } from 'vue'

const props = defineProps({
  modelValue: { type: Array, required: true }
})
const emit = defineEmits(['update:modelValue'])

const input = ref('')

function add() {
  const v = input.value.trim()
  if (!v) return
  emit('update:modelValue', [...props.modelValue, v])
  input.value = ''
}

function remove(i) {
  const next = props.modelValue.slice()
  next.splice(i, 1)
  emit('update:modelValue', next)
}

function edit(i, v) {
  const next = props.modelValue.slice()
  next[i] = v
  emit('update:modelValue', next)
}
</script>

<template>
  <div class="panel">
    <div class="add-row">
      <input v-model="input" placeholder="输入一个选项后添加" @keyup.enter="add" />
      <button @click="add">添加</button>
    </div>
    <ul class="list">
      <li v-for="(opt, i) in modelValue" :key="i" class="item">
        <input :value="opt" @input="edit(i, $event.target.value)" />
        <button class="del" @click="remove(i)">删除</button>
      </li>
    </ul>
  </div>
</template>

<style scoped>
.panel { display: grid; gap: 12px; max-width: 520px; margin: 0 auto; }
.add-row { display: grid; grid-template-columns: 1fr auto; gap: 8px; }
.add-row input { padding: 8px 10px; border-radius: 6px; border: 1px solid #444; background: transparent; color: inherit; }
.list { list-style: none; padding: 0; margin: 0; display: grid; gap: 8px; }
.item { display: grid; grid-template-columns: 1fr auto; gap: 8px; align-items: center; }
.item input { padding: 8px 10px; border-radius: 6px; border: 1px solid #444; background: transparent; color: inherit; }
.del { background: #b00020; }
</style>
