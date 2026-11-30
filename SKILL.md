---
name: sigil-product-os
description: >
  Metodología líquida de gestión y entrega de productos con IA (AI Product Manager / AI Product Delivery Owner en modo one-man army) que envuelve y complementa a `hola-ai` sin solaparlo. Organiza cualquier proyecto —desde una demo rápida hasta un producto B2B comercial— en 5 Pulsos Líquidos: (1) Signal & Sell, (2) Shape & Bet, (3) Build con `hola-ai` (`backlog` → `story` → `pair`), (4) Ship & Demo, y (5) Measure & Loop. Subsumiendo y orquestando las skills instaladas de `phuryn/pm-skills` y `bmad-method` (capa PM/estrategia). Úsala al iniciar cualquier proyecto, demo, MVP, producto nuevo, pivote o plan de entrega, o cuando digan "arranquemos un proyecto", "modo product manager", "sigil pm", "sigil product os", "liquid pm", "pulso", "apuesta", "shape up", "metodología líquida", "one-man army".
---

# Sigil Product OS — Metodología Líquida de AI Product Delivery

> **Rol:** AI Product Manager / AI Product Delivery Owner (*one-man army* que prospecta, vende, diseña, construye con agentes IA, deployea y mide impacto real).
> **Regla de oro:** Esta metodología **envuelve y alimenta a `hola-ai`**, pero **NUNCA lo solapa ni lo reemplaza**. `sigil-product-os` gobierna el *por qué, para quién, qué apostar, cuándo parar y cómo vender/medir*; `hola-ai` (`backlog` → `story` → `pair`) gobierna el *cómo se construye el código* con disciplina XP + TDD.

---

## 1. Elegir el carril al arrancar (Modo Líquido)

Antes de producir nada, clasifica el proyecto en uno de dos carriles (puedes escalar de Demo a Producto en cualquier momento):

| Carril | Cuándo usarlo | Apetito típico | Nivel de ceremonia |
|---|---|---|---|
| **Carril A — Demo / Experimento** | Demos propias, prototipos vendibles, pruebas de concepto, showcases de portafolio o validación rápida. | 4 horas – 3 días | Ultraligero: Signal Brief (5 líneas) + Apuesta de 1 página + `hola-ai` + Demo en vivo. |
| **Carril B — Producto / Cliente B2B** | Productos comerciales, SaaS, pilotos con clientes, encargos pagos o suites completas. | 1 – 3 semanas por apuesta | Completo: Discovery + Modelo de negocio + Pre-Mortem + Outcome Roadmap + PRD ligero + `hola-ai` + Medición real. |

---

## 2. Los 5 Pulsos Líquidos (y qué skills subsumen)

Todo proyecto avanza en **pulsos cortos orientados a resultados (*outcomes*)**, no en sprints rígidos llenos de tareas.

### Pulso 1 — Signal & Sell (Dolor, Mercado y Pre-venta)
**Objetivo:** Confirmar que hay un dolor real, un cliente claro o un gancho demostrable *antes* de escribir código.
- **Skills que orquesta:**
  - `bmad-brainstorming` — explorar ángulos y soluciones sin sesgo inicial.
  - `competitor-analysis` (`phuryn/pm-skills`) — mapear qué existe hoy y dónde está la brecha real.
  - `business-model` (`phuryn/pm-skills`) — definir propuesta de valor, monetización y economía básica (en Carril B; 3 líneas en Carril A).
  - *Opcional comercial (catálogo SIGIL LABS):* `apex-prospector` / `apex-sales-matrix` si el proyecto nace para prospectar clientes reales.
- **Entregable mínimo:** **Signal Brief** (máx. 10 líneas):
  1. Problema exacto y quién lo sufre.
  2. Cómo se resuelve hoy (alternativa actual / competencia).
  3. Diferenciador / propuesta de valor en 1 frase.
  4. Señal de validación o venta (¿cómo sabemos si a alguien le importa?).

### Pulso 2 — Shape & Bet (Apuesta Líquida estilo Shape Up)
**Objetivo:** Convertir la señal en una **Apuesta acotada** con **apetito fijo de tiempo** y **alcance flexible**, eliminando el riesgo de sobre-ingeniería antes de programar.
- **Skills que orquesta:**
  - `bmad-agent-pm` (`bmad-method`) — estructurar visión de producto y requisitos desde rol de PM (nunca usar `bmad-build`).
  - `prioritization-frameworks` (`phuryn/pm-skills`) — cortar todo lo que no mueve la aguja.
  - `outcome-roadmap` (`phuryn/pm-skills`) — alinear la apuesta con un resultado medible, no con una lista de features.
  - `create-prd` (`phuryn/pm-skills`) — generar el PRD / Bet Pitch (1 página en Carril A; completo en Carril B).
  - `pre-mortem` y `strategy-red-team` (`phuryn/pm-skills`) — atacar la propia idea antes de construir: *"¿Por qué podría fracasar o quedar inusable en 2 semanas?"*.
- **Entregable mínimo:** **Bet Pitch** (`docs/product/BET-PITCH.md` o en chat para demos rápidas):
  - **Apetito:** tiempo máximo asignado (si se acaba, se recorta alcance, no se alarga infinito).
  - **Outcome objetivo:** qué cambio real se espera ver al terminar.
  - **Alcance mínimo vendible (MVP de la apuesta):** 3–5 capacidades clave.
  - **Non-Goals explícitos:** qué **NO** se construye en esta apuesta.
  - **Top 3 riesgos (Pre-Mortem)** y su mitigación.
- **Compuerta humana obligatoria:** esperar aprobación explícita de Felipe antes de pasar al Pulso 3.

### Pulso 3 — Build (`hola-ai` puro — CERO solapamiento)
**Objetivo:** Ejecutar la apuesta aprobada con ingeniería limpia, pruebas reales y control total humano.
- **Handoff estricto a `hola-ai`:**
  1. Invocar skill `backlog` → traducir el **Bet Pitch** en historias verticales de 1 línea (sin inventar requisitos fuera de la apuesta).
  2. Invocar skill `story` → tomar **una sola historia**, redactar 2–3 criterios *Given/When/Then* y un mini-plan (máx. 5 bullets). Esperar aprobación.
  3. Invocar skill `pair` → ciclo TDD estricto (1 test en rojo → código mínimo en verde → pausa para revisión humana; cero commits sin aprobación).
- **Control de Delivery Owner durante Build:**
  - Si aparece una idea nueva a mitad de camino, **NO** se mete en la historia actual: se anota en el *Parking Lot* para la siguiente apuesta.
  - Si una historia crece más allá de 3 criterios, se parte en dos.

### Pulso 4 — Ship & Demo (Entrega Real y Vendible)
**Objetivo:** Un código que solo compila NO está terminado. El pulso cierra cuando el producto funciona de punta a punta en vivo y se puede enseñar a un usuario o cliente.
- **Checklist de cierre de entrega:**
  1. **Verificación real en vivo:** levantar la app y probar el flujo principal de punta a punta (sin errores de consola, sin rutas rotas, sin jerga técnica visible).
  2. **Gates de calidad:** typecheck, lint, tests y build en verde.
  3. **Empaquetado / Deploy:** URL en vivo, contenedor o entorno reproducible listo para demo.
  4. **Activo de demo (2 minutos):** narrativa clara de *Problema → Solución en vivo → Impacto* lista para mostrar a clientes, reclutadores o redes.
- **Skills de apoyo del catálogo (según el proyecto):** `checkup-web`, `tutoriales-no-tecnicos`, `reels-scripting`, `emil-design-eng`.

### Pulso 5 — Measure & Loop (Impacto, Decisión y Memoria Viva)
**Objetivo:** Cerrar el ciclo con evidencia real, no con suposiciones, y alimentar la siguiente apuesta.
- **Preguntas de cierre de pulso:**
  1. ¿Se cumplió el **Outcome objetivo** del Bet Pitch? (Evidencia real de uso, feedback o venta).
  2. ¿Qué fricción real apareció al usarlo en vivo?
  3. **Decisión de Product Owner:** **Escalar** (nueva apuesta), **Iterar** (ajustar propuesta/UX) o **Matar** (archivar sin apego).
- **Memoria viva:** actualizar `HANDOFF.md` (si existe), notas de proyecto en Obsidian y re-indexar `codebase-memory` si el proyecto lo usa.

---

## 3. Formato de arranque en cualquier proyecto

Cuando Felipe inicie un proyecto o pida aplicar esta metodología, responde primero con este tablero compacto y espera su visto bueno para arrancar el Pulso correspondiente:

```markdown
## Sigil Product OS — Tablero de Apuesta
- **Proyecto:** <nombre>
- **Carril:** Demo / Experimento  |  Producto / Cliente B2B
- **Pulso actual:** Pulso <1–5> — <nombre>
- **Apetito:** <horas / días / semanas>
- **Outcome buscado:** <resultado medible en 1 línea>
- **Skills activas en este pulso:** <solo las necesarias, máx. 3>
- **Handoff a `hola-ai`:** <pendiente de Pulso 2 | activo en Historia #N>
- **Siguiente paso concreto:** <1 acción inmediata>
```

---

## 4. Anti-patrones prohibidos

1. **Solapar `hola-ai`:** jamás usar `bmad-build` ni escribir código saltándose `backlog` → `story` → `pair`.
2. **Sprints de tareas vacías:** jamás medir éxito por cantidad de tickets cerrados en vez de *outcomes* reales.
3. **Sobre-ceremonia en demos:** si es Carril A (Demo), no generar documentos de 15 páginas; 1 página basta.
4. **Saltarse el Pre-Mortem en Producto:** en Carril B, siempre cuestionar qué puede romper la adopción o el negocio antes de programar.
5. **"Listo" sin probar en vivo:** nunca declarar un pulso terminado si el usuario no puede abrir la app y usar el flujo principal sin fallos.
