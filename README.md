
---

## 2) `quest-manager/README.md`

```md
# Quest Manager · Gamified Tasks

Quest Manager es un gestor de tareas gamificado: convierte tus pendientes diarios en *quests* con XP, niveles y racha diaria. Está pensado como proyecto de portafolio para mostrar dominio de lógica de estado en JavaScript, persistencia en `localStorage` y diseño de interfaz tipo app de productividad.

---

## 🧩 Concepto del proyecto

- Cada tarea es una **quest** con:
  - Título.
  - Categoría.
  - Recompensa en XP.
- Al completar quests:
  - Sumas XP y subes de nivel.
  - Alimentas tu racha diaria.
- Incluye visualización de estadísticas con gráficos.

El objetivo es demostrar un enfoque de **productividad gamificada** con una experiencia sencilla pero cuidada.

---

## ✨ Funcionalidades principales

- **Gestión de quests**
  - Crear quests con título y categoría.
  - Marcar quests como completadas / pendientes.
  - Eliminar quests individuales.
  - Reordenar quests con **drag & drop**.

- **Sistema de XP y niveles**
  - Cada quest otorga XP (mock).
  - Cálculo de nivel a partir de XP acumulado.
  - Barra de progreso con XP actual y XP necesario para el siguiente nivel.

- **Racha diaria (streak)**
  - Historial de los últimos 7 días.
  - Marcador visual de días con al menos una quest completada.
  - Indicador de racha actual en el header.

- **Estadísticas**
  - Gráfico de barras (Chart.js) de quests por categoría.
  - Resumen de:
    - Total de quests.
    - Completadas.
    - Pendientes.

- **Persistencia**
  - Quests, XP, nivel, tema y racha se guardan en `localStorage`.
  - El estado se restaura automáticamente al recargar la página.

- **Modo claro/oscuro**
  - Toggle de tema con persistencia.
  - Diseño adaptable para ambientes de trabajo distintos.

- **Responsive**
  - Layout pensado para mobile, tablet y desktop.
  - Cards y grids adaptables.

---

## 🛠️ Stack y decisiones técnicas

**Tecnologías:**

- HTML5.
- CSS3 (sin frameworks).
- JavaScript (ES6+).
- [Chart.js](https://www.chartjs.org/) vía CDN.

**Principales decisiones técnicas:**

- **Sin bundlers ni frameworks**  
  Ideal para mostrar habilidad con “vanilla JS” y DOM nativo.
- **Estado centralizado en un objeto `state`**  
  - `quests`: array de quests.
  - `xpToday`: XP acumulada en el día.
  - `level`: nivel actual.
  - `streak`: racha de días.
  - `streakHistory`: array de 7 días (true/false).
  - `theme`: claro/oscuro.
- **Persistencia en `localStorage`**  
  Serialización/deserialización controlada con try/catch.
- **Funciones de render separadas**
  - `renderQuests`, `renderXP`, `renderStreak`, `renderStatsChart`, `renderAll`.
- **Cálculo de nivel**
  - Fórmula simple: 100 XP por nivel → fácil de entender y extender.

---

## 📁 Estructura del proyecto

```txt
quest-manager/
├── index.html       # HTML principal (puede contener o referenciar CSS/JS)
├── style.css        # Estilos específicos de la app (si lo tienes separado)
├── script.js        # Lógica de quests, XP, streak y gráficos
├── img/
│   └── favicon.png  # Favicon del proyecto
├── LICENSE          # Licencia MIT
└── README.md        # Este archivo
