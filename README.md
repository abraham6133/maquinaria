# Yunque Maquinaria

Landing de maquinaria ligera de construcción con dos herramientas para quien repara baches:

1. **Planeador de bacheo** (`#bacheo`): con las medidas y el número de baches calcula el volumen (m³) y las toneladas de mezcla asfáltica, y consulta el pronóstico de lluvia de 3 días (API de Open-Meteo) para recomendar el primer día con menos de 40 % de probabilidad de lluvia.
2. **Costo de bacheo** (`#costo`): toma las toneladas del planeador, el precio por tonelada que da el proveedor, el desperdicio y la mano de obra, y calcula el costo total con IVA (16 %).

- Deploy: https://maquinaria-orcin.vercel.app
- Bitácora del Assignment 2: [PROMPT_LOG.md](PROMPT_LOG.md)

Todo está en un solo `index.html` (HTML, CSS y JavaScript sin dependencias), desplegado como sitio estático en Vercel.

## Historial de commits

| Commit | Qué decisión refleja |
|---|---|
| Add landing page for light construction machinery company | Mockup del Assignment 1. |
| Rename landing page to index.html for static hosting | Vercel sirve `index.html` como página de inicio. |
| Implement pothole planner with calculation form | Primera función real (Assignment 2). |
| Add prompt log for Assignment 2 development | Bitácora de prompts del Assignment 2. |
| Add bacheo cost calculator and input limits | Segunda función real y límites en las entradas (Assignment 3). |

## Decisiones de diseño vs. sugerencias del IS

### 1. Escalabilidad: licencia y límites de la API del clima

- **Qué propuso el IS:** al revisar la app, Claude señaló que la API gratuita de Open-Meteo solo puede usarse sin fines comerciales y tiene un tope (600 llamadas por minuto, 5,000 por hora, 10,000 por día y 300,000 por mes, según https://open-meteo.com/en/pricing, consultado el 26 nov 2026). Me dio tres opciones: contratar el plan comercial, guardar el pronóstico en caché o cambiar de API.
- **Qué decidí:** **revisar**. Me quedo con Open-Meteo y, cuando la app se use comercialmente, contrato el plan de pago (API Standard, 1 millón de llamadas al mes).
- **Por qué:** Yunque es un negocio, así que el plan gratuito no aplica en producción, sin importar el tráfico. El primer límite es de licencia, no técnico. Hoy cada clic en «Calcular» hace una llamada; con el plan comercial no tengo que cambiar el código ni arriesgar la exactitud del pronóstico. La caché queda como mejora si las llamadas crecen.

### 2. Densidad de la mezcla asfáltica (2.35 t/m³)

- **Qué propuso el IS:** en el Assignment 2 la IA usó 2.35 t/m³ como densidad de la mezcla compactada y lo dejó marcado como «verificar con el proveedor» (ver PROMPT_LOG.md, entrada 2).
- **Qué decidí:** **aceptar** el valor después de revisarlo.
- **Por qué:** como ingeniero civil confirmo que 2.35 t/m³ es un valor razonable para mezcla asfáltica en caliente compactada. Es el dato que más mueve las toneladas calculadas, así que no podía quedar como un supuesto sin revisar.

### 3. Cuál debía ser la segunda función

- **Qué propuso el IS:** tres opciones para la segunda función: un cotizador de renta de máquinas, un formulario de contacto o una calculadora de costo de bacheo.
- **Qué decidí:** elegí la **calculadora de costo de bacheo**. El IS propuso pedir el precio por tonelada al usuario en vez de fijarlo en el código, y lo acepté.
- **Por qué:** sigue el mismo flujo del planeador (de las toneladas al costo), así que el usuario completa una tarea de principio a fin. El precio de la mezcla cambia según proveedor y ciudad; un precio fijo en el código sería un número inventado.

### 4. Seguridad: límites en las entradas

- **Qué propuso el IS:** agregar valores máximos a todos los campos numéricos (por ejemplo, profundidad de hasta 50 cm y hasta 500 baches), además de los mínimos que ya había.
- **Qué decidí:** **aceptar**.
- **Por qué:** la app no tiene servidor ni base de datos y no guarda nada, así que el riesgo principal es que alguien meta valores absurdos o negativos que den resultados sin sentido. Los resultados se escriben con valores numéricos y con la lista fija de ciudades, nunca con texto libre del usuario.
