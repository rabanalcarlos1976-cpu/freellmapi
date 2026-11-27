# MIS CAMBIOS — Ordenación por columnas y filtro de modelos desactivados

Rama: `funcionalidad-orden-filtro`
Ámbito: tabla unificada de modelos (`Modelos → Modelos de chat`).

## Qué se ha añadido

1. **Ordenación por columnas** en la cabecera de la tabla: Fiabilidad, Velocidad,
   Inteligencia y Puntuación.
   - Clic simple: ordena por esa columna. Repite el clic para alternar
     `ascendente → descendente → sin ordenar`.
   - **Mayús + clic**: añade la columna como criterio de desempate sin perder los
     que ya estaban activos (ordenación combinada). Mayús + clic sobre una
     columna ya activa invierte su dirección; un segundo Mayús + clic la quita.
   - Cuando hay más de una columna activa, cada indicador muestra un número
     pequeño (1, 2, …) con la prioridad del criterio.
2. **Botón «Ocultar modelos desactivados»** en la barra de herramientas, con su
   inverso «Mostrar todo». Se muestra junto al contador de modelos y en el estado
   vacío, para que nunca sea un callejón sin salida.
3. **Persistencia en `localStorage`** de ambas preferencias:
   - `freellmapi.models.sortConfig` → lista de `{ clave, direccion }`.
   - `freellmapi.models.hideDisabled` → `'1'` / `'0'`.

## Comportamiento acordado con el resto de la página

- **Orden manual**: el arrastre sigue siendo la fuente de verdad. Mientras haya
  una ordenación por columna activa el arrastre se desactiva (igual que ya
  ocurría con los filtros), porque reordenar una vista ordenada sería ambiguo.
  Al quitar la ordenación vuelve el orden manual guardado.
- **Grupos con varios proveedores**: el grupo se ordena por el **mejor valor**
  de sus miembros en cada columna, no por el primero de la lista.
- **Modelos sin medir**: si un grupo no tiene valor para una columna (aún sin
  tráfico), va siempre al final, en cualquier dirección. Un desconocido no es
  «el más bajo».
- **Partición por cuota agotada**: cuando el usuario ordena explícitamente, su
  orden manda y no se aplica el hundido automático de grupos sin cuota.

## Compatibilidad

- El formato antiguo de `localStorage` (`{ clave, direccion }` suelto) se acepta
  y se convierte en una lista de un elemento, así que una actualización no pierde
  la ordenación del usuario.
- No se toca ninguna API del servidor: todo es estado de cliente.
- `buildGroups` mantiene sus tres primeros parámetros, de modo que las llamadas
  existentes (y las pruebas) siguen funcionando; los dos nuevos son opcionales.

## Archivos tocados

| Archivo | Cambio |
| --- | --- |
| `client/src/lib/routing.ts` | `SortKey`, `SORTABLE_KEYS`, `groupSortValue`, `compareGroupsBySortKeys`; `buildGroups` acepta `ocultarDesactivados` y `sortKeys`. |
| `client/src/components/model-table.tsx` | `ModelTableHead` recibe `sortKeys` y `onSort(clave, event)`; indicadores con dirección y prioridad. |
| `client/src/pages/FallbackPage.tsx` | Estado `sortKeys` / `ocultarDesactivados`, lectura y escritura en `localStorage`, manejadores de clic y Mayús+clic, botón de ocultar y textos de apoyo. |
| `client/src/i18n/locales/*.json` | Claves `models.hideDisabled`, `models.showAll`, `models.sortByCombined` en los 60 idiomas (inglés como respaldo donde no hay traducción). |
| `client/src/lib/routing.test.ts` | Pruebas de ordenación por columna, orden combinado, valores desconocidos, mejor miembro del grupo y filtro de desactivados. |
| `client/src/pages/FallbackPage.toggle-persistence.test.tsx` | Pruebas de interfaz: ciclo asc/desc/off, Mayús+clic y persistencia del filtro tras recargar. |

## Verificación

```
cd freellmapi/client
npx tsc -b                 # sin errores
npx vitest run             # 541 pruebas correctas
node scripts/check-i18n.mjs
npx vite build
```

## Notas para el rebase con upstream

- Los cambios están concentrados en cuatro archivos de `client/src` más las
  traducciones; no hay migraciones ni cambios de esquema.
- Si upstream reescribe `ModelTableHead`, basta con volver a aplicar la firma
  `sortKeys` / `onSort(clave, event)`; el resto del estado vive en la página.
- `buildGroups` solo añade dos parámetros opcionales al final: un conflicto aquí
  se resuelve conservando la firma de upstream y volviendo a añadir la cola.
