<script>
// Ids únicos por tarjeta (etiqueta y descripción para el lector de pantalla), sin depender de useId (Vue 3.5).
let idCounter = 0
</script>

<script setup>
import { inject, computed, ref, onMounted, onBeforeUnmount } from 'vue'

defineOptions({
  name: 'XOptionCard',
})

const props = defineProps({
  value: {
    required: true,
  },
  label: {
    type: String,
    default: '',
  },
  description: {
    type: String,
    default: '',
  },
  disable: {
    type: Boolean,
    default: false,
  },
})

const group = inject('xOptionCardGroup', null)
const root = ref(null)
const uid = ref(null)
const baseId = `x-option-card-${++idCounter}`

const isSelected = computed(() =>
  group ? group.modelValue.value === props.value : false
)

const select = () => {
  if (!props.disable && group) {
    group.select(props.value)
  }
}

// Teclado (v2.38.0), como un grupo de radios: Tab entra a la tarjeta elegida (o a la primera, si no hay elección),
// las flechas pasan a la siguiente o la anterior y la eligen, Inicio y Fin van a la primera y la última, y Enter o
// Espacio eligen la que tiene el foco.
onMounted(() => {
  if (group?.register) {
    uid.value = group.register({ value: () => props.value, disabled: () => props.disable, el: () => root.value })
  }
})
onBeforeUnmount(() => {
  if (uid.value !== null && group?.unregister) group.unregister(uid.value)
})

const tabindex = computed(() => {
  if (props.disable) return -1
  if (!group?.tabStop) return 0
  return group.tabStop.value === uid.value ? 0 : -1
})

const MOVES = { ArrowRight: 1, ArrowDown: 1, ArrowLeft: -1, ArrowUp: -1, Home: 'first', End: 'last' }

const onKeydown = (e) => {
  // Las teclas de un campo o botón DENTRO de la tarjeta (contenido del slot) no se tocan.
  if (e.target !== e.currentTarget || props.disable) return
  if (e.key === 'Enter' || e.key === ' ') {
    e.preventDefault()
    select()
    return
  }
  if (e.key in MOVES && group?.move && uid.value !== null) {
    e.preventDefault()
    group.move(uid.value, MOVES[e.key])
  }
}
</script>

<template>
  <div
    ref="root"
    class="x-option-card"
    :class="{
      'x-option-card--active': isSelected,
      'x-option-card--disabled': disable,
    }"
    :role="group ? 'radio' : undefined"
    :aria-checked="group ? String(isSelected) : undefined"
    :aria-disabled="disable ? 'true' : undefined"
    :aria-labelledby="label ? `${baseId}-label` : undefined"
    :aria-describedby="description ? `${baseId}-desc` : undefined"
    :tabindex="tabindex"
    @click="select"
    @keydown="onKeydown"
  >
    <div class="x-option-card__header">
      <q-icon
        :name="isSelected ? 'fal fa-circle-check' : 'fal fa-circle'"
        :color="isSelected ? 'primary' : 'grey-5'"
        size="18px"
      />
      <span :id="`${baseId}-label`" class="x-option-card__label">{{ label }}</span>
    </div>
    <div v-if="description" :id="`${baseId}-desc`" class="x-option-card__desc">{{ description }}</div>
    <slot />
  </div>
</template>

<style scoped>
.x-option-card {
  border: 2px solid var(--x-border, #e5e7eb);
  border-radius: 8px;
  padding: 12px 14px;
  cursor: pointer;
  transition: border-color 0.15s, background 0.15s;
  background: var(--x-surface, #ffffff);
  user-select: none;
}

.x-option-card:hover {
  border-color: var(--x-tone-blue-border, #93c5fd);
  background: rgba(37, 99, 235, 0.03);
}

/* Foco del teclado (v2.38.0): un anillo del color primario por fuera del borde; con el mouse no aparece. */
.x-option-card:focus {
  outline: none;
}

.x-option-card:focus-visible {
  outline: 2px solid var(--q-primary, #1976d2);
  outline-offset: 2px;
}

.x-option-card--active {
  border-color: var(--q-primary, #1976d2);
  background: rgba(37, 99, 235, 0.05);
}

.x-option-card--active:hover {
  border-color: var(--q-primary, #1976d2);
  background: rgba(37, 99, 235, 0.08);
}

.x-option-card--disabled {
  opacity: 0.5;
  cursor: not-allowed;
  pointer-events: none;
}

.x-option-card__header {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 4px;
}

.x-option-card__label {
  font-size: 13px;
  font-weight: 600;
  color: var(--x-text, #111827);
  line-height: 1.3;
}

.x-option-card__desc {
  font-size: 12px;
  color: var(--x-text-muted, #6b7280);
  line-height: 1.4;
  margin-top: 2px;
  padding-left: 26px;
}
</style>
