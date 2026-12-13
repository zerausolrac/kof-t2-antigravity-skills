---
name: kof-t2-webapp-builder
description: Construye en 20 minutos la Web Application interactiva "Un Día en la Vida" y Simulador What-If para Distribución Secundaria (T2) y Logística Inversa de Envase Retornable de Coca-Cola FEMSA (KOF). Extrae intents de /src/texto, aplica el diagrama Chevron de 6 etapas de /specs/Contexto_Dominio_Especificación_Secundaria_T2.md, integra Google Maps Platform, BigQuery ML y el Copiloto Vertex AI (Valeria & Mateo), y despliega en Cloud Run bajo Single Service Account.
---

# Skill: Constructor WebApp KOF "Un Día en la Vida" & Simulador What-If (T2)

Este skill se ejecuta **únicamente después** de que `kof-gcp-argolis-provisioner` ha aprovisionado `kof-prod-2027` y validado la existencia del archivo de transcripción en `/src/texto/*.txt`. Tiempo objetivo de construcción y despliegue: **20 minutos**.

---

## 1. Extracción de Contexto, Intenciones y Reglas de Negocio (RF-04)

1. **Lectura Obligatoria de Fuentes:**
   * Leer `/src/texto/*.txt` para extraer KPIs mencionados en la conversación, dolores operativos reales, nombres de rutas/CEDIS (ej. CEDIS Vallejo, Calz. Ignacio Zaragoza, Fontibón, Marginal Pinheiros) y escenarios de simulación What-If.
   * Leer `/specs/Contexto_Dominio_Especificación_Secundaria_T2.md` para alinear el Mapa de Capacidades AS-IS y los roles exactos de KOF.
2. **Mapeo de Intents para el Agente Conversacional (Vertex AI):**
   * `intent.consulta_inventario_cedis` (Consulta de stock en `sap_mard` y cobertura en días).
   * `intent.prediccion_quiebre_y_envase` (Ejecución de `ML.PREDICT` sobre `model_predict_t2_oos_returnables` y balance de envase retornable).
   * `intent.estado_flota_y_desvios_cfr` (Consulta en tiempo real de unidades T2, alertas hidrometeorológicas y rutas de desvío Cloud Fleet Routing).
   * `intent.simulacion_what_if_t2` (Recálculo dinámico de tiempos, cajas entregadas y recuperación de envase ante contingencias climáticas o picos de demanda).

---

## 2. Especificación de Negocio: Diagrama Chevron Punta a Punta (6 Etapas T2)

La interfaz principal de **"Un Día en la Vida"** debe estructurarse visualmente alrededor del flujo Chevron de 6 etapas alineado con el Mapa de Capacidades AS-IS de KOF, **destacando en Azul Corporativo (`#005CB9` / `#1D4ED8`) las 3 etapas ancla de la demo en vivo**:

| Etapa | Nombre de la Etapa | Estado en Demo | Roles Exactos KOF | Dolores Críticos (AS-IS) a Resolver |
| :--- | :--- | :--- | :--- | :--- |
| **01** | **Preventa y Corte** | Contexto Base | Preventista / Desarrollador de Mercado, Planeador de Demanda | Pedidos de última hora fuera de ventana de corte; subestimación de envase vacío disponible en punto de venta (PDV). |
| **02** | **Ruteo Nocturno** | 🔵 **ETAPA ANCLA 1 (Destacada en Azul)** | **Planeador de Transporte / Optimizador de Rutas T2** | Ruteo estático sin considerar pronósticos hidrometeorológicos nocturnos, restricciones de peso/volumen por mezcla de envase retornable vs. no retornable y ventanas horarias estrictas de clientes. |
| **03** | **Picking y Carga** | Contexto Base | Jefe de Almacén / Auxiliar de Carga CEDIS | Congestión en andenes nocturnos, errores en armado de tarimas mixtas (cajas llenas + espacio reservado para retorno de envase) y demoras en salida a ruta. |
| **04** | **Entrega en Calle** | 🔵 **ETAPA ANCLA 2 (Destacada en Azul)** | **Operador de Entrega (Chofer) / Ayudante de Reparto / Torre de Control T2** | Bloqueos viales por inundaciones repentinas (ej. Calz. Ignacio Zaragoza), tráfico severo, tiempos muertos en PDV por conteo manual de envase y falta de re-ruteo dinámico en tiempo real. |
| **05** | **Control y Envase** | 🔵 **ETAPA ANCLA 3 (Destacada en Azul)** | **Liquidador de Envase / Auditor de Patio CEDIS** | Diferencias de inventario físico vs. SAP (`LIKP/LIPS`) en botellas/cajas retornables, mermas por rotura o envase ajeno, y cuellos de botella en recepción de camiones al regreso al CEDIS. |
| **06** | **Cierre y Caja** | Contexto Base | Liquidador de Ruta / Cajero CEDIS | Conciliación manual de efectivo, vales y notas de crédito por envase devuelto; retrasos en el cierre administrativo del turno. |

---

## 3. Arquitectura de la Web Application & Diseño Corporativo KOF (RF-07, RF-08, RF-09)

### A. Identidad Visual Coca-Cola FEMSA (RF-09)
* **Rojo Coca-Cola (Primario / Acciones Críticas):** `#F40009`
* **Carbón Corporativo (Headers / Sidebar / Dark Surfaces):** `#1E1E1E`
* **Azul Etapas Ancla Demo (Etapas 02, 04, 05):** `#005CB9` (con brillo activo `#2563EB`)
* **Blanco Puro (Tarjetas / Superficies Limpias):** `#FFFFFF`
* **Gris Claro (Fondo General Dashboard):** `#F5F5F5`
* **Negro (Tipografía Principal):** `#000000`
* **Indicadores Operativos:** Verde Esmeralda (`#10B981` - Desvío CFR activo), Ámbar (`#F59E0B` - Retraso / Cuello de botella), Rojo Intermitente (`#EF4444` - Inundación / `STUCK_FLOOD`).

### B. Módulos y Componentes Obligatorios

#### 1. Barra Superior de Flujo Chevron ("Un Día en la Vida" T2)
* Componente interactivo horizontal con las 6 etapas (`01` a `06`).
* Las etapas **02 (Ruteo Nocturno)**, **04 (Entrega en Calle)** y **05 (Control y Envase)** resaltan con borde/fondo **Azul Ancla** y badge `"DEMO EN VIVO"`.
* Al hacer clic en cada etapa ancla, se actualiza el panel central con los KPIs reales desde BigQuery (`kof_2027`), los roles KOF involucrados y los controles del **Simulador What-If**.

#### 2. Simulador What-If & Gráfica Diagnóstica Predictiva (RF-06)
* **Sliders Interactivos:**
  * *Intensidad de Lluvia / Inundación (mm/h)*
  * *% de Retorno de Envase Esperado en PDV*
  * *Variación de Demanda por Pico Estacional (%)*
  * *Umbral de Probabilidad de Quiebre (Threshold dinámico)*
* **Gráfica Diagnóstica (Chart.js / D3 / SVG Interactivo):**
  * Curva sigmoidal de probabilidad generada por el modelo `kof-prod-2027.kof_2027.model_predict_t2_oos_returnables`.
  * Punto de operación dinámico que se desplaza al mover los sliders What-If.
  * Línea vertical punteada marcando el **Umbral de Stock de Seguridad y Capacidad de Envase**.

#### 3. Componente 1: Visualizador de Mapa con Google Maps Platform (RF-08)
En el módulo **"Monitoreo & Despacho Dinámico"** (vinculado a las etapas **02 Ruteo Nocturno** y **04 Entrega en Calle**):
* **Restricción Estricta:** 100% teselas oficiales de **Google Maps Platform**. Prohibido Carto, OpenStreetMap u otros proveedores.
* **Capas Base Oficiales de Google Maps:**
  * Calles (`lyrs=m`)
  * Satélite Híbrido (`lyrs=y`)
  * Tráfico en Vivo (`lyrs=m,traffic`)
* **Control de Capas (*Layer Switcher*):** Selector en esquina superior derecha para alternar vistas base y encender/apagar capas operativas KOF.
* **Capas Operativas KOF:**
  * **Flota Secundaria KOF:** Marcadores geolocalizados con código de color dinámico:
    * `STUCK_FLOOD`: Rojo parpadeante (`#EF4444`)
    * `REROUTED`: Verde esmeralda (`#10B981`)
    * `DELAYED`: Ámbar (`#F59E0B`)
    * `IN_TRANSIT`: Azul (`#3B82F6`)
  * **Zonas de Inundación / Clima Severo:** Polígonos georreferenciados en **Calz. Ignacio Zaragoza (CDMX)**, **Fontibón (Bogotá)** y **Marginal Pinheiros (São Paulo)**.
  * **Rutas Dinámicas Cloud Fleet Routing (CFR):**
    * Ruta original bloqueada: Polilínea roja discontinua (`strokeColor: '#EF4444'`, `dashArray: '8,8'`).
    * Cuello de botella: Polilínea ámbar discontinua (`strokeColor: '#F59E0B'`, `dashArray: '6,6'`).
    * Ruta óptima de desvío CFR en tiempo real: Polilínea verde esmeralda sólida (`strokeColor: '#10B981'`, `weight: 5.5`).
* **Barra de Herramientas del Mapa (Filtros Rápidos):**
  * Botones con indicadores luminosos: `Toda la Flota`, `Inundado` (rojo intermitente), `Atrapado` (ámbar), `Desvío Activo` (verde esmeralda), `En Tránsito` (azul) y botón `Centrar CEDIS`.
* **Panel de Alertas Hidrometeorológicas Plegable (`#mapAlertBox`):**
  * Flotante sobre el mapa, cabecera clickeable (`toggleAlertBox()`), badge de severidad y chevron animado (`fa-chevron-up` / `fa-chevron-down`).

#### 4. Componente 2: Copiloto Asistente en Ventana Flotante Lateral (*Flyout Drawer*) — Valeria & Mateo (RF-07)
* **Activadores Globales:**
  * Botón flotante de acción rápida (FAB) en la esquina inferior derecha (`#F40009`).
  * Botón directo *"Asistente Valeria & Mateo"* en el Navbar superior (`#1E1E1E`).
* **Estructura del Drawer:**
  * Overlay oscuro con `backdrop-filter: blur(4px)`.
  * Panel lateral derecho (`width: 460px`, transición suave `translate-x`).
  * Encabezado corporativo KOF con avatares de **Valeria** (Innovación Operativa) y **Mateo** (Tecnología y Operaciones) y badge verde pulsante *"En línea - Vertex AI"*.
* **Funcionalidades Conectadas a GCP:**
  * Consultas en lenguaje natural conectadas al endpoint `/api/copilot` (respaldado por **Vertex AI Gemini** + consultas en tiempo real a **BigQuery `kof_2027`**).
  * **Chips de Sugerencias Rápidas:**
    * *"¿Qué camiones están en zona de inundación?"*
    * *"¿Riesgo de quiebre y envase en CEDIS Vallejo?"*
    * *"Acción recomendada CFR para ruta DF-4402"*
    * *"Simular impacto de lluvia severa en Calz. Ignacio Zaragoza"*
  * **Tarjetas Ejecutivas Enriquecidas:** Cada respuesta renderiza métricas estructuradas (*Impacto en Cajas*, *Recuperación Envase Retornable %*, *Ahorro Combustible*, *Nuevo ETA*) y un botón de acción directa (ej. *"Aplicar Desvío CFR en Mapa"*).

---

## 4. Plan de Construcción Acelerada (Cronograma 20 Minutos)

| Minuto | Fase de Ejecución | Entregable Técnico |
| :--- | :--- | :--- |
| **00 - 04** | **Ingesta de Contexto & Intents** | Lectura de `/src/texto/*.txt` y `/specs/Contexto_Dominio_Especificación_Secundaria_T2.md`. Extracción de entidades, rutas y casos de prueba del audio. |
| **04 - 10** | **Backend FastAPI (`backend/main.py`)** | Endpoints reales conectados a BigQuery (`kof_2027`), inferencia BQML (`ML.PREDICT`), cálculo de desvíos CFR y cliente Vertex AI (`gemini-2.5-flash` / `gemini-2.5-pro`) autenticados exclusivamente con `sa-kof-webapp-core`. |
| **10 - 16** | **Frontend Corporativo KOF (`frontend/`)** | Dashboard SPA responsivo con paleta `#F40009` / `#1E1E1E`, Diagrama Chevron de 6 etapas (02, 04, 05 en azul), Simulador What-If con curva sigmoidal, Google Maps Platform (`lyrs=m`, `lyrs=y`, `lyrs=m,traffic`) y Flyout Drawer de *Valeria & Mateo*. |
| **16 - 20** | **Despliegue en Cloud Run (`allUsers`)** | Build de contenedor y despliegue en `us-central1` asignando `--service-account=sa-kof-webapp-core@kof-prod-2027.iam.gserviceaccount.com` y `--allow-unauthenticated`. Verificación de URL pública. |

### Comando de Despliegue Final en Cloud Run (RF-02, RF-10)
```bash
export PROJECT_ID="kof-prod-2027"
export REGION="us-central1"
export SA_EMAIL="sa-kof-webapp-core@\${PROJECT_ID}.iam.gserviceaccount.com"

gcloud run deploy kof-t2-webapp-demo \
  --source . \
  --project=\$PROJECT_ID \
  --region=\$REGION \
  --service-account=\$SA_EMAIL \
  --allow-unauthenticated \
  --set-env-vars="PROJECT_ID=${PROJECT_ID},DATASET_ID=kof_2027,REGION=${REGION}" \
  --memory=2Gi \
  --cpu=2