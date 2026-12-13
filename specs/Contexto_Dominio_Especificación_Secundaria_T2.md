# Contexto de Dominio y Especificación de Web App — KOF Distribución Secundaria (T2)

## 1. Propósito y Meta de Negocio
Esta web app ilustra la transformación con IA de la operación punta a punta de **Distribución Secundaria (T2)** de **Coca-Cola FEMSA (KOF)** (basada en su Mapa de Capacidades AS-IS L1–L5: capacidades `7.2.2` Picking/Carga y `7.3.1`–`7.3.3` Distribución Secundaria y Logística Inversa de Envase Retornable).

- **Choque operativo a resolver:** Las reformas laborales (**48h → 40h en México** y **5x2 en Brasil**) reducen la capacidad humana operativa entre **-16% y -20%** sobre una red de **10,000 rutas diarias**.
- **Meta cuantitativa (KPI norte):** Recuperar **>5% de eficiencia de flota**, equivalente a **500 camiones ahorrados por día**.
- **Narrativa de uso en vivo:** Recorrido interactivo de **"Un Día en la Vida"** que arranca en un **Simulador What-If** y navega por **3 etapas core interactivas (02, 04 y 05)** dentro de un mapa completo de **6 etapas**, manteniendo visibles las etapas periféricas (01, 03 y 06) como contexto operativo y puente de ideación.

---

## 2. Mapa del Flujo Punta a Punta (Chevron de 6 Etapas)

La barra de navegación principal de la app debe reflejar este Chevron de 6 etapas. Las etapas marcadas como **[DEMO]** van destacadas en **azul (color primario)** y son módulos completamente interactivos; las etapas de **[CONTEXTO]** van en **gris neutro** y muestran un resumen informativo (roles, dolor crítico, sistemas y KPIs).

1. **01 Preventa y corte `[CONTEXTO]`** *(Cap. 7.3.1.1 · SAP / Juntos+)*
   - **Roles:** Preventistas, Tenderos (Juntos+ >1.3M MAU), Soporte Comercial.
   - **Dolor crítico:** Direcciones sucias/duplicadas y falta de ventanas de entrega que frenan el corte ERP → ruteador.
   - **KPIs:** `% órdenes con geocodificación exacta`, `tiempo de corte`.

2. **02 Ruteo nocturno `[DEMO]`** *(Cap. 7.3.1.2, 7.3.1.3, 7.3.1.4 · Roadnet → GMPRO + AlphaEvolve)*
   - **Roles:** **300 ruteadores nocturnos**, Director/Gerente de Logística, Planeación.
   - **Dolor crítico:** 10,000 rutas/día sobre Roadnet estático sin tráfico vivo; contraste entre **México** (alta densidad: 50–100 paradas/ruta) y **Colombia** (*park-and-loop* con cuadrillas a pie); cumplimiento de jornada 40h MX / 5x2 BR.
   - **KPIs:** `vehículos ahorrados (meta 5% = 500/día)`, `km/ruta`, `horas extra`.

3. **03 Picking y carga CEDI `[CONTEXTO]`** *(Cap. 7.2.2.1, 7.2.2.2 · WMS / Yard)*
   - **Roles:** Jefes de almacén, Pickers nocturnos, Despachadores de patio.
   - **Dolor crítico:** Complejidad multicategoría y variedad de empaques elevan horas extra nocturnas; retrasos en ruteo empujan la carga y retrasan la salida matutina.
   - **KPIs:** `cajas/hr picking`, `% salidas a tiempo`.

4. **04 Entrega en calle `[DEMO]`** *(Cap. 7.3.2.2 · App Móvil / IoT / Cámaras)*
   - **Roles:** Choferes repartidores, Ayudantes (cuadrillas a pie), Tenderos en POS.
   - **Dolor crítico:** Calles empinadas, tianguis, bloqueos, tiempos muertos de descarga, falta de efectivo e inseguridad; fricción en POD y cobro.
   - **Innovación clave:** **Bitácora móvil del chofer** que alimenta la **Memoria Tribal** + señales de telemetría y cámaras de operadores.
   - **KPIs:** `tiempo por parada`, `tasa de rechazo`, `exactitud POD`.

5. **05 Control de excepciones y envase retornable `[DEMO]`** *(Cap. 7.3.2.1, 7.3.3.1 · Agentes Gemini + Google Maps)*
   - **Roles:** **500 coordinadores de ruta** (15–30 rutas c/u), Torre de Control, Tenderos.
   - **Dolor crítico:** Monitoreo fragmentado en 4–5 sistemas sin re-ruteo vivo; disputas con detallistas por conteo de botellas/casilleros retornables y merma por ruptura.
   - **Innovación clave:** **Agente Centinela**, **análisis por geocercas (polígonos en mapa)** y **aprobación Human-in-the-Loop**.
   - **KPIs:** `rutas/coordinador`, `% entregas salvadas`, `ratio de recolección de envase`.

6. **06 Cierre y caja / Liquidación `[CONTEXTO]`** *(Cap. 7.3.2.3, 7.3.3.2 · ERP / Conciliación / T1)*
   - **Roles:** Liquidadores de ruta, Caja CEDI, Control de Envases.
   - **Dolor crítico:** Filas de camiones al cierre del día, conciliación lenta de efectivo/envases que genera horas extra y patios saturados de envase vacío rumbo a T1.
   - **KPIs:** `tiempo de liquidación/camión`, `diferencias de caja/envase`, `días de ciclo de retorno a planta`.

---

## 3. Arquitectura Funcional de la Web App

### A. Navegación Global y Selector de Rol
- **Header tipo Chevron T2 (01–06):** Siempre visible; resalta en azul las etapas `02`, `04` y `05` e incluye un acceso directo al **Simulador What-If**.
- **Selector de Persona ("Un Día en la Vida"):** Permite alternar el enfoque de la demo entre:
  1. *Director de Logística / Ruteador Nocturno* (Simulador + Etapa 02)
  2. *Chofer / Cuadrilla en Calle* (Etapa 04)
  3. *Coordinador de Torre de Control* (Etapa 05)

### B. Vista de Arranque: Simulador What-If (Impacto Ejecutivo)
- **Inputs interactivos (sliders/toggles):**
  - Escenario de reforma laboral: `México (48h → 40h)` y `Brasil (5x2)` con impacto configurable de `-16%` a `-20%` de capacidad humana.
  - Palancas de IA activables por etapa:
    - Palanca `02`: Optimización dinámica (**GMPRO + AlphaEvolve**) con tráfico vivo.
    - Palanca `04`: Reducción de tiempos muertos vía **Memoria Tribal** y POD asistido.
    - Palanca `05`: Re-ruteo vivo con **Agente Centinela** y rescate de entregas.
- **Outputs en vivo:**
  - Eficiencia neta recuperada (`%`, destacando el umbral meta `>5%`).
  - Flota ahorrada (`camiones/día`, meta `500 camiones/día` sobre `10,000 rutas/día`).
  - Reducción estimada de `km/ruta` y `horas extra`.

### C. Módulo 02 — Ruteo Nocturno
- Comparativa visual **AS-IS (Roadnet estático sin tráfico)** vs. **TO-BE (GMPRO + AlphaEvolve con tráfico vivo)**.
- Selector de arquetipo operativo:
  - **México (Alta densidad):** 50–100 paradas por ruta.
  - **Colombia (Park-and-Loop):** Camión estacionado + cuadrillas a pie.
- Indicadores de cumplimiento de jornada (`40h MX` / `5x2 BR`), `vehículos ahorrados`, `km/ruta` y `horas extra`.

### D. Módulo 04 — Entrega en Calle (Vista Móvil / Campo)
- Interfaz tipo app móvil del chofer/ayudante embebida o responsive:
  - Lista de paradas del día con registro de **POD** y cobro.
  - **Bitácora móvil del chofer** (texto rápido o simulador de nota de voz) para capturar incidencias reales: *calle empinada*, *tianguis*, *bloqueo*, *falta de efectivo*, *zona insegura*.
  - Panel lateral que muestra cómo cada reporte alimenta en tiempo real la **Memoria Tribal** (enriqueciendo el ruteo del día siguiente y alertando a Torre de Control).
  - Indicadores simulados de telemetría/cámaras, `tiempo por parada`, `tasa de rechazo` y `exactitud POD`.

### E. Módulo 05 — Control de Excepciones y Envase Retornable (Torre de Control)
- Consola unificada diseñada para los **500 coordinadores de ruta** (cada uno gestiona `15–30 rutas`), reemplazando la fragmentación de 4–5 sistemas.
- **Mapa interactivo con geocercas (polígonos):** Visualización de zonas de riesgo, congestión o incidencias reportadas desde la etapa 04.
- **Feed del Agente Centinela con Human-in-the-Loop:**
  - Detecta desviaciones/retrasos en tiempo real.
  - Propone acciones concretas de re-ruteo vivo o reasignación de paradas con impacto estimado.
  - Botones de **Aprobar / Rechazar** por el coordinador (Human-in-the-Loop) que actualizan los KPIs en vivo.
- **Panel de Envase Retornable:** Seguimiento y resolución de disputas con tenderos por conteo de botellas/casilleros y merma por ruptura, mostrando `ratio de recolección de envase`, `rutas/coordinador` y `% entregas salvadas`.

---

## 4. Reglas de Diseño, Datos y Terminología
- **Idioma:** Español de negocios / logística LATAM.
- **Estética:** Limpia, ejecutiva, alineada a Google Cloud (fondo claro, acentos en azul para las etapas core `02`, `04`, `05`, gris neutro para etapas de contexto `01`, `03`, `06`, tipografía sans-serif moderna y alta legibilidad para proyectar en vivo).
- **Realismo de datos semilla:** Usar siempre las cifras y conceptos exactos de KOF (`10,000 rutas/día`, `300 ruteadores`, `500 coordinadores`, `15–30 rutas/coordinador`, `500 camiones/día`, `>5% meta T2`, `Juntos+ >1.3M MAU`, `CEDI`, `T1`, `T2`, `Roadnet`, `GMPRO`, `AlphaEvolve`, `POD`, `Memoria Tribal`, `Agente Centinela`, `geocercas`, `casilleros/envase retornable`).
- **Qué evitar:** No inventar métricas ajenas a la operación de bebidas/T2 ni construir formularios profundos para las etapas `01`, `03` y `06` (mantenerlas solo como tarjetas/vistas de contexto para no diluir la demo de los pasos `02`, `04` y `05`).