# XOptionCard y XOptionCardGroup

Tarjetas para elegir UNA opción de varias (como radios, pero con etiqueta, descripción y contenido propio). El grupo
lleva el `v-model`; cada tarjeta, su `value`.

```vue
<x-option-card-group v-model="who" :cols="2" aria-label="Quién atiende ese día">
  <x-option-card value="titular" label="El del turno" description="ANDRÉ JARDIM" />
  <x-option-card value="replacement" label="Otro quiropráctico" description="Lo reemplaza solo ese día" />
</x-option-card-group>
```

## XOptionCardGroup

| Prop | Tipo | Default | Descripción |
|------|------|---------|-------------|
| `modelValue` | any | `null` | El `value` de la tarjeta elegida (`v-model`). |
| `cols` | Number | `null` | Columnas fijas de la grilla; sin él, se acomodan solas (mínimo 160 px). |

Los atributos sueltos (por ejemplo `aria-label`) van al contenedor, que es un `role="radiogroup"`.

## XOptionCard

| Prop | Tipo | Default | Descripción |
|------|------|---------|-------------|
| `value` | any | — (obligatorio) | Lo que el grupo recibe al elegirla. |
| `label` | String | `''` | Título de la tarjeta (es el nombre que lee el lector de pantalla). |
| `description` | String | `''` | Texto debajo del título (el lector lo lee como descripción). |
| `disable` | Boolean | `false` | No se elige ni recibe el foco. |

Slot por defecto: contenido extra debajo de la descripción (líneas de precio, insignias…).

## Teclado y lector de pantalla (desde v2.38.0)

Funciona como un grupo de radios:

- **Tab** entra al grupo por la tarjeta elegida (o por la primera habilitada si no hay elección) y sale con el siguiente
  Tab: el grupo es una sola parada.
- **Flechas** (→ ↓ siguiente, ← ↑ anterior, en círculo) pasan el foco a otra tarjeta habilitada y la eligen.
  **Inicio** y **Fin** van a la primera y a la última.
- **Enter** o **Espacio** eligen la tarjeta que tiene el foco.
- Las teclas que nacen en un campo o botón DENTRO de la tarjeta (contenido del slot) no se tocan.
- La tarjeta con foco del teclado muestra un anillo del color primario; con el mouse no aparece.
- `role="radio"`, `aria-checked`, `aria-disabled`, y la etiqueta y la descripción enlazadas por `aria-labelledby` y
  `aria-describedby`.

Antes de la v2.38.0 las tarjetas solo se elegían con el mouse (sin foco ni teclas).
