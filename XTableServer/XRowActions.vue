<script setup>
/**
 * XRowActions — las acciones de UNA fila de XTableServer (v2.37.0).
 *
 * - Botones con nombre a la vista (`Button::inline('primary' | 'outline')`, quirosys/datatable 2.5.0): como máximo
 *   dos, antes del menú. Salen de cualquier lugar de `row.actions` (sueltos o dentro de un grupo).
 * - Botones sueltos sin `inline`: como siempre, redondos y solo con ícono.
 * - Grupos (menú ⋮): como siempre, con ícono y separadores, sin los que ya están a la vista. Un grupo que se queda
 *   sin botones no se pinta, y un separador al principio, al final o repetido se omite.
 *
 * La usan la vista de escritorio (celda Acciones), las filas con grupos y la vista de celular en bloque.
 */
import { computed } from 'vue'
import XButton from '../XButton/XButton.vue'

defineOptions({ name: 'XRowActions' })

const props = defineProps({
  row: { type: Object, required: true },
  // En celular las acciones con nombre van a lo ancho, abajo de la fila.
  stacked: { type: Boolean, default: false },
})
const emit = defineEmits(['action'])

const all = computed(() => (props.row?.actions || []).filter(Boolean))

const inlineButtons = computed(() => {
  const out = []
  for (const a of all.value) {
    if (a.type === 'group') {
      for (const b of (a.buttons || []).filter(Boolean)) if (b.inline && b.type !== 'separator') out.push(b)
    } else if (a.inline) {
      out.push(a)
    }
  }
  return out.slice(0, 2)
})

const directButtons = computed(() => all.value.filter((a) => a.type !== 'group' && !a.inline))

// Separadores limpios: nunca al principio, al final ni dos seguidos (al sacar los que van a la vista).
function cleanGroup(buttons) {
  const list = (buttons || []).filter((b) => b && !b.inline)
  const out = []
  for (const b of list) {
    if (b.type === 'separator' && (!out.length || out[out.length - 1].type === 'separator')) continue
    out.push(b)
  }
  while (out.length && out[out.length - 1].type === 'separator') out.pop()
  return out
}
const groups = computed(() =>
  all.value
    .filter((a) => a.type === 'group')
    .map((g) => ({ ...g, buttons: cleanGroup(g.buttons) }))
    .filter((g) => g.buttons.length > 0),
)

function run(btn) {
  emit('action', btn)
}
</script>

<template>
  <div class="x-row-actions" :class="{ 'x-row-actions--stacked': stacked }" @click.stop>
    <x-button
      v-for="(b, i) in inlineButtons"
      :key="'i' + i"
      :label="b.label"
      :disable="b.disable"
      :variant="b.inline === 'primary' ? 'primary' : null"
      :outline="b.inline !== 'primary'"
      :color="b.inline === 'primary' ? null : 'primary'"
      size="sm"
      no-caps
      class="x-row-actions__inline"
      @click="run(b)"
    >
      <q-tooltip v-if="b.tooltip">{{ b.tooltip }}</q-tooltip>
    </x-button>

    <q-btn
      v-for="(b, i) in directButtons"
      :key="'d' + i"
      :icon="b.icon"
      :color="b.color"
      :disable="b.disable"
      :size="b.size"
      :title="b.tooltip"
      flat
      round
      @click="run(b)"
    />

    <q-btn
      v-for="(g, i) in groups"
      :key="'g' + i"
      flat
      round
      no-caps
      :size="g.size"
      :icon="g.icon"
      :aria-label="g.label || 'Más acciones'"
    >
      <q-menu auto-close>
        <q-list>
          <template v-for="(sub, j) in g.buttons" :key="j">
            <q-separator v-if="sub.type === 'separator'" />
            <q-item v-else clickable :disable="sub.disable" @click="run(sub)">
              <q-item-section avatar style="min-width: 32px !important">
                <q-icon :name="sub.icon" size="20px" :color="sub.color" />
              </q-item-section>
              <q-item-section>
                <div class="x-menu-item-label" :title="sub.label">{{ sub.label }}</div>
              </q-item-section>
            </q-item>
          </template>
        </q-list>
      </q-menu>
    </q-btn>
  </div>
</template>

<style scoped>
.x-row-actions {
  display: inline-flex;
  align-items: center;
  justify-content: flex-end;
  gap: 6px;
  white-space: nowrap;
}
.x-row-actions--stacked {
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-start;
  white-space: normal;
}
</style>
