# JORNADA-ATERYM
# Aterym Alta Gracia · Dashboard YouTube Analytics

Informe interactivo de desempeño del canal de YouTube de Aterym Alta Gracia durante la cobertura digital de la **2da Jornada Nacional de Calidad en Diálisis** (10-16 de mayo de 2026).

## Contenido

- KPIs principales del canal (vistas, horas, suscriptores, impresiones)
- Curva de evolución semanal con identificación del pico de la Jornada
- Ranking de los 6 contenidos top
- Análisis de fuentes de tráfico, dispositivos y demografía
- Detalle individual de cada una de las 3 transmisiones en vivo (Día 1 Bloque 1 · Día 1 Bloques 2-3-4 · Día 2 Bloques 5-6-7)
- Lectura estratégica: fortalezas y oportunidades

## Stack

- HTML + Tailwind (CDN)
- Chart.js para visualizaciones
- Google Fonts (Fraunces + IBM Plex Sans + IBM Plex Mono)
- Sin build · sin dependencias · listo para Vercel

## Cómo desplegar en Vercel

1. Subir esta carpeta a un repositorio nuevo de GitHub.
2. Ingresar a [vercel.com](https://vercel.com) → **New Project** → importar el repo.
3. Vercel detecta automáticamente el sitio estático. Click en **Deploy**.
4. En menos de 30 segundos se obtiene una URL pública del tipo `aterym-dashboard.vercel.app`.

No requiere configuración de framework, ni build command, ni variables de entorno.

## Estructura

```
aterym-dashboard/
├── index.html       # Dashboard completo (single file)
└── README.md
```

---

Elaborado por el área de Comunicación · Mayo 2026
