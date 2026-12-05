<script setup>
import { provide, toRef, ref, computed } from 'vue'

defineOptions({
  name: 'XOptionCardGroup',
})

const props = defineProps({
  modelValue: {
    default: null,
  },
  cols: {
    type: Number,
    default: null,
  },
})

const emit = defineEmits(['update:modelValue'])

// Tarjetas del grupo en el orden en que se montan (v2.38.0): como un grupo de radios, Tab entra a la elegida (o, sin
// elección, a la primera habilitada) y las flechas pasan a la siguiente o la anterior y la eligen.
const cards = ref([])
let seq = 0

const register = (card) => {
  const uid = ++seq
  cards.value.push({ uid, ...card })
  return uid
}
const unregister = (uid) => {
  cards.value = cards.value.filter((c) => c.uid !== uid)
}

const enabledCards = () => cards.value.filter((c) => !c.disabled())
const tabStop = computed(() => {
  const list = enabledCards()
  const selected = list.find((c) => c.value() === props.modelValue)
  return (selected || list[0])?.uid ?? null
})

const select = (val) => emit('update:modelValue', val)

// Flechas: siguiente (+1) o anterior (-1), en círculo; Inicio y Fin van a la primera y a la última habilitadas.
const move = (uid, to) => {
  const list = enabledCards()
  if (!list.length) return
  const i = list.findIndex((c) => c.uid === uid)
  let next
  if (to === 'first') next = list[0]
  else if (to === 'last') next = list[list.length - 1]
  else next = list[(i + to + list.length) % list.length]
  select(next.value())
  next.el()?.focus()
}

provide('xOptionCardGroup', {
  modelValue: toRef(props, 'modelValue'),
  select,
  register,
  unregister,
  tabStop,
  move,
})
</script>

<template>
  <div
    class="x-option-card-group"
    role="radiogroup"
    :style="cols ? `grid-template-columns: repeat(${cols}, 1fr)` : undefined"
  >
    <slot />
  </div>
</template>

<style scoped>
.x-option-card-group {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
  gap: 10px;
}
</style>
