# TW-V1 — Página de un festival

Proyecto de la Tarea 1 (nivel fácil) de Desarrollo de Interfaces.  
Landing page del festival "CalataFest 2026" hecha con Vue 3 y Tailwind CSS.

## Tecnologías

- Vue 3 (Vite)
- Tailwind CSS

## Instalación y ejecución

```bash
npm install
npm run dev
```

## Estructura de componentes

- `App.vue`: define los datos del festival y monta la página.
- `Hero.vue`: cabecera a pantalla completa con nombre y fechas.
- `Countdown.vue`: cuenta atrás hasta la fecha del festival usando `ref`, `onMounted`, `onUnmounted` y `setInterval`.
- `Lineup.vue`: cartel de artistas en rejilla responsive.
- `Schedule.vue`: programación por días.
- `Tickets.vue`: tarjetas de entradas con la opción recomendada destacada.
- `Footer.vue`: pie de página con redes sociales.
