# Librería de gráficos para React

![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?logo=chartdotjs&logoColor=white)

Componentes de visualización de datos reutilizables para tableros e indicadores, construidos con React, TypeScript y Chart.js. Un único componente (`ComponenteSimplificado`) renderiza distintos gráficos según la propiedad `tipo`.

## Componentes

- **Gauge (tacómetro):** gráfico semicircular con rangos de color y seis estilos de aguja (`default`, `arrow`, `triangle`, `diamond`, `modern`, `minimal`).
- **Card de indicadores:** tarjetas con ícono, nombre y valor (numérico o porcentual), con cuatro modos de alineación.
- **Progreso vertical:** barra con subdivisiones, valores absolutos o porcentuales y título configurable.

Todos se configuran por props tipadas con colores, tamaños y valores. La referencia completa de propiedades y ejemplos está en [README_Simplificado.md](./README_Simplificado.md).

## Ejemplo

```tsx
<ComponenteSimplificado
  tipo="gauge"
  width="300px"
  height="200px"
  gaugeProps={{
    ranges: [
      { from: 0, to: 30, color: '#ff4444' },
      { from: 30, to: 70, color: '#ffaa00' },
      { from: 70, to: 100, color: '#44aa44' },
    ],
    value: 75,
    isPercent: true,
    showValue: true,
  }}
/>
```

## Ejecutar

```bash
npm install
npm start
```

Para los íconos de las tarjetas, incluye la fuente Material Icons en `public/index.html`.

## Estructura

```
src/
  components/
    Graphics/Grafico.tsx            componente principal
    Graphics/GraficoInterfaces.ts   tipos de las props
    GraphicsData/datosEjemplo.ts    datos de ejemplo
```
