<script setup>
import XBadge from '../XBadge/XBadge.vue';
// Solo lectura dentro de una celda compuesta en bloque (v2.37.0): el teléfono con WhatsApp.
import XPhoneLink from '../XPhoneLink/XPhoneLink.vue';

defineOptions({ name: 'XCellRenderer' });

// Componentes de solo lectura que una línea de Cell::composite(..., 'stack') puede llevar.
const READONLY_COMPONENTS = { XPhoneLink };

defineProps({
  cell: {type: [Object, String, Number, Boolean], default: null}
});

// Una celda-ícono con `action` se vuelve clickeable y emite la acción hacia arriba.
const emit = defineEmits(['cell-action']);

// El color de un ícono puede ser de Quasar ('primary', 'red-7') o CSS ('#1877F2', 'rgb(...)'), como ya lo
// acepta la celda de texto (v2.25.0): q-icon solo entiende el de Quasar (lo vuelve la clase text-<color>), así
// que el CSS va por style. Así una celda puede llevar el color de una marca (Facebook, Instagram...).
const isCssColor = (c) => typeof c === 'string' && /^(#|rgb|hsl)/i.test(c.trim());
// Un color CSS viene de los datos (el de una marca, una procedencia...): va en --x-data-color con la clase x-data-color,
// así en oscuro uno oscuro se aclara conservando su tono (themes/tokens.scss, v2.27.0). En claro, el color tal cual.
const dataColorStyle = (c) => ({ '--x-data-color': c, color: 'var(--x-data-color-dark, var(--x-data-color))' });
</script>

<template>
  <!-- 1. Si cell es null, undefined, string o number, mostrar directamente -->
  <span v-if="cell === null || cell === undefined || typeof cell === 'string' || typeof cell === 'number'">
    {{ cell ?? '' }}
  </span>

  <!-- 2. El resto de lógica SOLO para objetos -->
  <template v-else>
    <!-- COMPOSITE EN BLOQUE (v2.37.0, Cell::composite($lines, 'stack')): cada línea es un bloque con 4 px
         entre líneas y 6 px entre sus elementos; el texto se parte (la celda deja de ser de una sola línea). -->
    <div v-if="cell.type_input === 'composite' && cell.layout === 'stack'" class="x-cell-stack">
      <div v-for="(line, i) in cell.lines" :key="i" class="x-cell-stack__line">
        <template v-for="(el, j) in line" :key="j">
          <component
            v-if="el && el.type_input === 'component' && READONLY_COMPONENTS[el.component]"
            :is="READONLY_COMPONENTS[el.component]"
            :model-value="el.modelValue"
            v-bind="el.props"
          />
          <x-cell-renderer v-else :cell="el" @cell-action="emit('cell-action', $event)"/>
        </template>
      </div>
    </div>

    <!-- COMPOSITE (varias líneas o elementos en línea) -->
    <template v-else-if="cell.type_input === 'composite'">
      <template v-for="(line, i) in cell.lines" :key="i">
        <template v-for="(el, j) in line" :key="j">
          <x-cell-renderer :cell="el" @cell-action="emit('cell-action', $event)"/>
        </template>
        <br v-if="i < cell.lines.length - 1"/>
      </template>
    </template>

    <!-- MULTI-LINE SOLO TEXTO -->
    <template v-else-if="cell.type_input === 'multi_line'">
      <template v-for="(line, i) in cell.value" :key="i">
        <span>{{ line }}</span><br v-if="i < cell.value.length - 1"/>
      </template>
    </template>

    <!-- TEXTO CON VARIANTE DE LA CASA (v2.37.0): title, muted o accent (con flecha), colores por token -->
    <span v-else-if="cell.type_input === 'text' && cell.variant"
          :class="['x-cell-text', `x-cell-text--${cell.variant}`]">
      <q-icon v-if="cell.variant === 'accent'" name="fa-solid fa-arrow-right" size="12px" class="x-cell-text__arrow"/>
      <span>{{ cell.value }}</span>
    </span>

    <!-- PASOS (v2.37.0, Cell::steps): "N de M" con su barra; ámbar en el penúltimo, rojo en el último -->
    <div v-else-if="cell.type_input === 'steps'" class="x-cell-steps">
      <template v-if="cell.value > 0 || !cell.empty">
        <div class="x-cell-steps__label">{{ cell.value }} de {{ cell.max }}</div>
        <div class="x-cell-steps__bar" role="img" :aria-label="`${cell.value} de ${cell.max}`">
          <span v-for="i in cell.max" :key="i"
                :class="{
                  'is-on': i <= cell.value,
                  'is-warn': cell.value === cell.max - 1,
                  'is-full': cell.value >= cell.max,
                }"/>
        </div>
      </template>
      <div v-else class="x-cell-steps__label x-cell-steps__label--empty">{{ cell.empty }}</div>
      <div v-if="cell.caption" class="x-cell-steps__caption">{{ cell.caption }}</div>
    </div>

    <!-- TEXTO (con estilos) -->
    <span v-else-if="cell.type_input === 'text'"
          :class="{ 'x-data-color': isCssColor(cell.color) }"
          :style="{
          ...(isCssColor(cell.color) ? dataColorStyle(cell.color) : { color: cell.color || undefined }),
          fontSize: cell.size || undefined,
          fontWeight: cell.bold ? 'bold' : undefined
        }">
    {{ cell.value }}
  </span>

    <!-- BADGE -->
    <x-badge v-else-if="cell.type_input === 'badge'"
             :color="cell.color"
             :type="cell.type"
             :label="cell.label"
             :title="cell.value"
             :is-lighten-color="cell.is_lighten_color"
             :variant="cell.variant || 'light'"
             :icon="cell.icon || null"
             :icon-position="cell.icon_position || 'left'"
             :class="['q-mx-xs x-badge', { 'cursor-pointer': cell.action }]"
             @click="cell.action && emit('cell-action', cell.action)"></x-badge>

    <!-- CHIP -->
    <q-chip v-else-if="cell.type_input === 'chip'"
            :color="cell.color || 'primary'"
            :icon="cell.icon || undefined"
            text-color="white"
            dense
            class="q-mx-xs">
      {{ cell.label }}
    </q-chip>

    <!-- ÍCONO (clickeable si trae `action`) -->
    <q-icon v-else-if="cell.type_input === 'icon'"
            :name="cell.icon"
            :color="isCssColor(cell.color) ? undefined : (cell.color || undefined)"
            :style="isCssColor(cell.color) ? dataColorStyle(cell.color) : undefined"
            :title="cell.tooltip || undefined"
            :size="cell.size || undefined"
            :class="['q-mx-xs', { 'cursor-pointer': cell.action, 'x-data-color': isCssColor(cell.color) }]"
            @click="cell.action && emit('cell-action', cell.action)"/>

    <!-- AVATAR: la foto o, sin foto (v2.27.0, Cell::avatar de quirosys/datatable 2.3.0), las iniciales; sin
         iniciales, un ícono de persona -->
    <q-avatar v-else-if="cell.type_input === 'avatar'"
              :size="cell.size || '32px'"
              :class="['q-mx-xs x-cell-avatar', { 'x-cell-avatar--empty': !cell.src }]">
      <img v-if="cell.src" :src="cell.src" :alt="cell.alt || ''" />
      <template v-else-if="cell.initials">{{ cell.initials }}</template>
      <q-icon v-else name="fa-light fa-user" />
    </q-avatar>

    <!-- IMAGE (rectangular, object-fit contain) -->
    <div v-else-if="cell.type_input === 'image'"
         class="x-cell-image"
         :style="{
           width:  cell.width  || '64px',
           height: cell.height || '36px',
         }">
      <img
        :src="cell.src"
        :alt="cell.alt || ''"
        :style="{ borderRadius: cell.radius || '4px' }"
      />
    </div>

    <!-- LINK. Opcionales (v2.10.1): tooltip (q-tooltip), color Quasar del texto
         e icono (`text-<color>`) y underline:false para ir sin subrayado. -->
    <a v-else-if="cell.type_input === 'link'"
       :href="cell.url"
       :target="cell.target || '_self'"
       :class="['q-mx-xs', cell.color ? `text-${cell.color}` : '']"
       :style="{
         textDecoration: cell.underline === false ? 'none' : 'underline',
         display: 'inline-flex',
         alignItems: 'center',
         fontWeight: cell.underline === false ? 500 : undefined,
       }">
      <q-icon v-if="cell.icon" :name="cell.icon" class="q-mr-xs"/>
      {{ cell.label }}
      <q-tooltip v-if="cell.tooltip">{{ cell.tooltip }}</q-tooltip>
    </a>

    <!-- SWITCH (visual, solo lectura por default) -->
    <q-toggle v-else-if="cell.type_input === 'switch'"
              :model-value="cell.checked"
              :color="cell.color || 'primary'"
              :readonly="cell.readonly !== false"
              dense
              class="q-mx-xs"/>
    <!-- FALLBACK: Muestra cualquier otro valor por si acaso -->
    <span v-else>
      {{ cell.value ?? '' }}
  </span>
  </template>
</template>

<style scoped>
/* Celda compuesta en bloque (v2.37.0). La celda de la tabla es de una sola línea (nowrap): aquí se parte. */
.x-cell-stack {
  display: flex;
  flex-direction: column;
  gap: 4px;
  white-space: normal;
  min-width: 0;
}
.x-cell-stack__line {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 6px;
  min-width: 0;
}
/* Dentro del bloque, el espaciado lo da el gap: XBadge trae margen 0 y los demás sus q-mx-xs. */
.x-cell-stack__line > :deep(.q-mx-xs) {
  margin-left: 0;
  margin-right: 0;
}
.x-cell-text--title {
  font-size: 14px;
  font-weight: 600;
  line-height: 1.35;
  color: var(--x-text, #0f172a);
}
.x-cell-text--muted {
  font-size: 13px;
  line-height: 1.4;
  color: var(--x-text-muted, #64748b);
}
.x-cell-text--accent {
  display: inline-flex;
  align-items: baseline;
  gap: 6px;
  font-size: 13px;
  font-weight: 600;
  line-height: 1.4;
  color: var(--x-primary-text, var(--q-primary));
}
.x-cell-text__arrow {
  flex-shrink: 0;
}
.x-cell-steps {
  display: flex;
  flex-direction: column;
  gap: 4px;
  white-space: normal;
}
.x-cell-steps__label {
  font-size: 13px;
  font-weight: 600;
  color: var(--x-text, #0f172a);
}
.x-cell-steps__label--empty {
  color: var(--x-text-muted, #64748b);
}
.x-cell-steps__bar {
  display: flex;
  gap: 3px;
}
.x-cell-steps__bar span {
  width: 16px;
  height: 6px;
  border-radius: 3px;
  background: var(--x-border, #e2e8f0);
}
.x-cell-steps__bar span.is-on {
  background: var(--q-primary);
}
.x-cell-steps__bar span.is-on.is-warn {
  background: var(--q-warning);
}
.x-cell-steps__bar span.is-on.is-full {
  background: var(--q-negative);
}
.x-cell-steps__caption {
  font-size: 12px;
  line-height: 1.35;
  color: var(--x-text-muted, #64748b);
}
.x-cell-image {
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--x-surface-3, #f3f4f6);
  border-radius: 4px;
  overflow: hidden;
  flex-shrink: 0;
}
.x-cell-image img {
  width: 100%;
  height: 100%;
  object-fit: contain;
  display: block;
}
</style>
