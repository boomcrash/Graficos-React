# React Charts Library (TypeScript)

![React](https://img.shields.io/badge/React%2019-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?logo=chartdotjs&logoColor=white)

**Demo en vivo:** https://boomcrash.github.io/Graficos-React/

Librería de componentes de gráficos reutilizables para tableros, construida con React, TypeScript y Chart.js. Un único componente `<Grafico tipo="..." />` renderiza 17 tipos de visualización. Incluye un playground interactivo que genera el código del componente mientras se configura.

![Demo interactivo](docs/demo.png)

## Qué incluye

- **14 tipos de gráfico:** líneas, área, barras verticales, horizontales, agrupadas y apiladas, multi-eje, circular, dona, área polar, radar, dispersión, burbujas y tacómetro (gauge).
- **Widgets de indicadores:** tarjeta de estadística, card de indicadores con Material Icons y barra de progreso vertical.
- **Tacómetro configurable:** rangos de color, seis estilos de aguja, valores mínimo y máximo, y símbolos ($, %).
- **Etiquetas de datos** con `chartjs-plugin-datalabels`: color, fondo, tamaño, padding y bordes.
- **Playground:** título, leyenda, ejes y altura en vivo, con el código JSX listo para copiar.
- **Props tipadas** en `GraficoInterfaces.ts`.

![Galería](docs/galeria.png)

## Uso

```tsx
import { Grafico } from './components';

<Grafico
  tipo="line"
  data={{
    labels: ['Ene', 'Feb', 'Mar', 'Abr', 'May', 'Jun'],
    datasets: [{ label: 'Ventas 2024', data: [65, 59, 80, 81, 56, 55] }],
  }}
  mostrarEtiquetas
/>

<Grafico
  tipo="gauge"
  gaugeProps={{
    ranges: [
      { from: 0, to: 70, color: '#d32f2f' },
      { from: 70, to: 90, color: '#fbc02d' },
      { from: 90, to: 100, color: '#388e3c' },
    ],
    value: 85,
    isPercent: true,
    showValue: true,
  }}
/>
```

La referencia completa de propiedades está en [README_Simplificado.md](./README_Simplificado.md).

## Ejecutar

```bash
npm install
npm start
```

## Estructura

```
src/
  App.tsx                          playground y galería
  components/
    Graphics/Grafico.tsx           componente principal
    Graphics/GraficoInterfaces.ts  tipos de las props
    GraphicsData/datosEjemplo.ts   datos de ejemplo
```
