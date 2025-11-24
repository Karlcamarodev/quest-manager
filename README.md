# quest-manager

**Quest Manager** — gestor de tareas gamificado (RPG). Convierte pendientes en "quests" con subtareas, XP, niveles y rachas diarias. Diseñado como proyecto profesional: drag handle, Chart.js, persistencia y diseño premium.

## Características principales
- Quests con título, descripción y subtareas (checklist)
- Reordenar con **Drag Handle** (estilo Trello) — persistente
- Completar quests → ganar XP (Low 10 / Medium 25 / High 50)
- Niveles (cada nivel = 100 XP)
- Daily streak (racha diaria) en base a fecha UTC
- Import / Export JSON (backup)
- Undo última eliminación
- Estadísticas: gráfico doughnut (Chart.js)
- Modo claro/oscuro y responsive
- Guardado en `localStorage`

## Estructura
quest-manager/
├─ index.html
├─ img/
│ ├─ apple-touch-icon.png
│ ├─ favicon-32x32.png
│ ├─ favicon-16x16.png
│ └─ site.webmanifest
├─ .gitignore
├─ .gitattributes
├─ LICENSE
└─ README.md
Autor

KarlCamarodev