# 🚚 Coca-Cola FEMSA (KOF) — Antigravity Skills: Distribución Secundaria (T2) y Envase Retornable

Colección modular de **Antigravity Skills** para aprovisionar infraestructura en **Google Cloud Platform (Argolis)**, construir en ~20 minutos una aplicación web interactiva (**"Un Día en la Vida" & Simulador What-If**) y ejecutar el desmantelamiento limpio (*teardown*) para el flujo de **Distribución Secundaria (T2) y Logística Inversa de Envase Retornable** de **Coca-Cola FEMSA (KOF)**.

---

## 📋 Contenido del Repositorio

```text
kof-t2-antigravity-skills/
├── README.md
├── .gitignore
├── .agent/
│   └── skills/
│       ├── kof-gcp-argolis-provisioner/
│       │   └── SKILL.md       # 1. Aprovisionamiento GCP, Single SA, BigQuery, BQML y Gate Check
│       ├── kof-t2-webapp-builder/
│       │   └── SKILL.md       # 2. Construcción WebApp KOF T2, Maps Platform y Copiloto Vertex AI
│       └── kof-gcp-argolis-teardown/
│           └── SKILL.md       # 3. Limpieza segura de recursos o proyecto completo en Argolis
└── workspace-template/
    ├── src/
    │   ├── texto/             # Transcripciones operativas (.txt) — Compuerta obligatoria
    │   └── data/              # Datos sintéticos SAP (.csv: VBAK/VBAP, MARD, LIKP/LIPS)
    └── specs/
        ├── Contexto_Dominio_Especificación_Secundaria_T2.md
        └── tech/
            └── aprobicionamiento.md
```

---

## 🏗️ Arquitectura General del Flujo

```mermaid
flowchart LR
    subgraph S1 ["1. kof-gcp-argolis-provisioner"]
        P1["Proyecto Argolis<br/>(kof-prod-2027)"] --> P2["Single Service Account<br/>(sa-kof-webapp-core)"]
        P2 --> P3["BigQuery (kof_2027)<br/>+ Tablas SAP + BQML"]
    end

    GATE{{"Gate Check:<br/>¿Existe .txt en<br/>/src/texto?"}}

    subgraph S2 ["2. kof-t2-webapp-builder (~20 min)"]
        W1["Extracción Intents &<br/>Diagrama Chevron 6 Etapas"] --> W2["Backend FastAPI +<br/>Vertex AI (Valeria & Mateo)"]
        W2 --> W3["Frontend KOF + Google Maps<br/>en Cloud Run (allUsers)"]
    end

    subgraph S3 ["3. kof-gcp-argolis-teardown"]
        T1["Eliminación Cloud Run,<br/>BQ, BQML, SA y Proyecto"]
    end

    S1 --> GATE
    GATE -->|Sí| S2
    S2 -.->|Fin de Demo| S3
```

---

## ⚙️ Requisitos Previos

* **Google Cloud Platform (Argolis):** Acceso con rol de Administrador de Proyecto / Organización y una *Billing Account* activa con cuota disponible.
* **CLI local configurada:** `gcloud`, `bq` y `gsutil` autenticados (`gcloud auth login` y `gcloud auth application-default login`).
* **Google Maps Platform API Key:** Habilitada para Maps JavaScript API y Routes / Cloud Fleet Routing.
* **Antigravity / Gemini CLI:** Entorno con soporte para skills en `.agent/skills/` o `~/.gemini/antigravity/skills/`.

---

## 🚀 Instalación de los Skills

### Opción A: A nivel de proyecto (Recomendada)
Clona este repositorio o copia la carpeta `.agent/skills/` dentro de la raíz de tu workspace:

```bash
git clone [https://github.com/](https://github.com/)<TU_USUARIO>/kof-t2-antigravity-skills.git
cp -r kof-t2-antigravity-skills/.agent /ruta/a/tu/workspace/
cp -rn kof-t2-antigravity-skills/workspace-template/* /ruta/a/tu/workspace/
```

### Opción B: Instalación global (Disponible en todos tus workspaces)
Copia las carpetas de los tres skills en tu directorio global de skills:

```bash
mkdir -p ~/.gemini/antigravity/skills
cp -r kof-t2-antigravity-skills/.agent/skills/* ~/.gemini/antigravity/skills/
```

---

## 🛠️ Guía de Ejecución Paso a Paso

### Fase 1: Aprovisionamiento de Infraestructura (`kof-gcp-argolis-provisioner`)
Solicita al agente:
> *"Ejecuta el aprovisionamiento GCP Argolis para KOF T2 usando el skill kof-gcp-argolis-provisioner."*

**¿Qué hace este paso?**
1. Solicita confirmación interactiva de `PROJECT_ID` (ej. `kof-prod-2027`), `REGION` (`us-central1`) y `BILLING_ACCOUNT_ID`.
2. Crea el proyecto, habilita APIs y configura exenciones de *Org Policy* en Argolis para permitir acceso público en Cloud Run (`allUsers`).
3. Crea la *Single Service Account* (`sa-kof-webapp-core`) con una sola línea de privilegios IAM.
4. Crea el dataset `kof_2027` en BigQuery, carga los archivos CSV sintéticos de SAP (`/src/data`) y entrena el modelo predictivo `model_predict_t2_oos_returnables`.
5. **Compuerta de seguridad (Gate Check):** Verifica si existe un archivo `.txt` en `/src/texto/`. Si aún no está presente, detiene el flujo dejando la infraestructura lista.

---

### Fase 2: Carga de Transcripción y Construcción de la WebApp (`kof-t2-webapp-builder`)
1. Coloca el archivo de transcripción de la conversación operativa en `/src/texto/` (por ejemplo, `/src/texto/transcripcion_operacion_t2.txt`).
2. Solicita al agente:
   > *"Ya coloqué el archivo en /src/texto. Construye y despliega la Web App KOF T2."*

**¿Qué incluye la aplicación desplegada en Cloud Run?**
* **Flujo Chevron Punta a Punta (6 Etapas T2):** *01 Preventa y corte → **02 Ruteo nocturno** → 03 Picking y carga → **04 Entrega en calle** → **05 Control y envase** → 06 Cierre y caja* (con las 3 etapas ancla destacadas en azul corporativo).
* **Simulador What-If & Analítica Predictiva:** Sliders de lluvia, retorno de envase y demanda conectados a BigQuery ML con gráfica de curva sigmoidal y umbrales dinámicos.
* **Monitoreo & Despacho Dinámico (Google Maps Platform):** Capas oficiales de Calles (`lyrs=m`), Satélite (`lyrs=y`) y Tráfico (`lyrs=m,traffic`), polígonos hidrometeorológicos (CDMX, Bogotá, São Paulo), rutas de desvío Cloud Fleet Routing (CFR) y panel plegable de alertas.
* **Copiloto Lateral (*Valeria & Mateo*):** *Flyout Drawer* conectado a Vertex AI y BigQuery con sugerencias rápidas y tarjetas ejecutivas de impacto.

---

### Fase 3: Limpieza y Desmantelamiento (`kof-gcp-argolis-teardown`)
Al terminar la demostración, solicita al agente:
> *"Ejecuta el teardown de la infraestructura KOF T2."*

Podrás elegir entre:
* **Modo A (`resources-only`):** Elimina el servicio Cloud Run, imágenes en Artifact Registry, modelo BQML, dataset `kof_2027` y la *Service Account* `sa-kof-webapp-core`, conservando el proyecto vacío.
* **Modo B (`full-project`):** Elimina todos los recursos, desvincula la *Billing Account* y elimina por completo el proyecto `kof-prod-2027` en Argolis, manteniendo intactos tus insumos locales en `/src/texto` y `/specs`.

---

## 🔒 Buenas Prácticas de Seguridad
* Nunca subas archivos `.env`, llaves `.json` de cuentas de servicio ni datos reales de clientes o facturación al repositorio.
* Todos los servicios en Cloud Run operan bajo el principio de privilegio único mediante `sa-kof-webapp-core`.
