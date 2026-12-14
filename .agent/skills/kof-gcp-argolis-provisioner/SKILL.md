---
name: kof-gcp-argolis-provisioner
description: Skill de aprovisionamiento de infraestructura en Google Cloud Argolis bajo gobernanza de Single Service Account para Coca-Cola FEMSA (KOF). Configura proyecto, billing, IAM, BigQuery (ingesta directa desde GCS gs://casm_open_data/kof/*.csv y /src/data), modelos predictivos BQML y valida la presencia del archivo de transcripción en /src/texto como compuerta (gate) antes de construir la Web Application.
---

# Skill: Aprovisionamiento GCP Argolis & Gobernanza Single Service Account (KOF T2)

Este skill prepara el entorno base en **Google Cloud Platform (Argolis)** para el caso de uso de **Distribución Secundaria (T2) y Logística Inversa de Envase Retornable** de **Coca-Cola FEMSA (KOF)**.

---

## 1. Requisitos Funcionales Cubiertos
* **RF-01 (Inicialización Interactiva):** Solicitud obligatoria de `PROJECT_ID` (default sugerido: `kof-prod-2027`) y `REGION` (default sugerido: `us-central1`) al Administrador de Argolis.
* **RF-02 (Gobernanza y Seguridad):** Creación de una única *Service Account* (`sa-kof-webapp-core`) con asignación de roles IAM por parte del usuario actual (Admin de Argolis) para garantizar una sola línea de privilegios entre BigQuery, Vertex AI, Cloud Run y Maps.
* **RF-03 (Harness Engineering):** Creación y validación de la topología estándar (`/src/texto`, `/src/data`, `/specs`, `/specs/tech`).
* **RF-05 (Simulación SAP en BigQuery):** Creación del dataset `kof_2027` e ingesta directa desde Google Cloud Storage (`gs://casm_open_data/kof/*.csv`) y archivos locales complementarios en `/src/data` (`VBAK_VBAP`, `MARD`, `LIKP_LIPS`, `Z_ENVASE_RETORNABLE`).
* **RF-06 (Analítica Predictiva Base):** Creación y entrenamiento del modelo en BigQuery ML (`model_predict_t2_oos_returnables`) correlacionado con las reglas de negocio en `/specs/Contexto_Dominio_Especificación_Secundaria_T2.md`.
* **RF-10 (Acceso Público Verificado):** Exención de políticas de organización (`iam.allowedPolicyMemberDomains`) en Argolis para permitir `allUsers` en Cloud Run.

---

## 2. Arquitectura del Sistema (Mermaid & ASCII)

### A. Diagrama de Arquitectura en Mermaid
```mermaid
flowchart TB
    subgraph Workspace ["Harness Engineering Workspace & GCS"]
        TXT["/src/texto/*.txt<br/>(Transcripción Audio Operativo)"]
        GCS["GCS Público: gs://casm_open_data/kof/*.csv<br/>+ /src/data/*.csv (Data Sintética SAP T2)"]
        SPECS["/specs/Contexto_Dominio_Especificación_Secundaria_T2.md<br/>/specs/tech/aprobicionamiento.md"]
    end

    subgraph Argolis ["GCP Argolis: kof-prod-2027 (us-central1)"]
        SA["Single Service Account<br/>sa-kof-webapp-core@kof-prod-2027.iam.gserviceaccount.com"]
        
        subgraph DataLayer ["BigQuery: Dataset kof_2027"]
            BQ_SAP[("Tablas SAP Sintéticas<br/>VBAK/VBAP, MARD, LIKP/LIPS, ENVASE")]
            BQML["BigQuery ML<br/>model_predict_t2_oos_returnables"]
        end

        subgraph AILayer ["Vertex AI & Geo"]
            GEMINI["Vertex AI Gemini<br/>(Copiloto Valeria & Mateo + Intents)"]
            MAPS["Google Maps Platform &<br/>Cloud Fleet Routing (CFR)"]
        end

        subgraph AppLayer ["Cloud Run (allUsers habilitado)"]
            API["Backend FastAPI / Node<br/>(Conectado a BQ & Vertex)"]
            UI["Frontend Corporativo KOF<br/>(Un Día en la Vida + Simulador What-If)"]
        end
    end

    TXT -->|Gate Check & NLP Intents| GEMINI
    GCS -->|bq load directo| BQ_SAP
    SPECS -->|Reglas de Negocio & IAM| Argolis
    SA -.->|Única Línea de Privilegios| DataLayer
    SA -.->|Única Línea de Privilegios| AILayer
    SA -.->|Única Línea de Privilegios| AppLayer
    BQ_SAP --> BQML
    BQML --> API
    GEMINI --> API
    MAPS --> UI
    API <--> UI
```

### B. Diagrama de Arquitectura en Texto ASCII
```text
+-----------------------------------------------------------------------------------+
|                   HARNESS ENGINEERING WORKSPACE & CLOUD STORAGE                   |
|  /src/texto/*.txt               ---> [GATE VALIDATION] ---> Antes de Build WebApp |
|  gs://casm_open_data/kof/*.csv  ---> [SAP SINTÉTICO T2] --> VBAK, VBAP, MARD, LIKP|
|  /src/data/*.csv (Opcional)     ---> [COMPLEMENTO LOCAL] -> CSVs adicionales      |
|  /specs/                        ---> Contexto_Dominio_Especificación_Secundaria_T2|
|  /specs/tech/                   ---> aprobicionamiento.md                         |
+-----------------------------------------+-----------------------------------------+
                                          |
                                          v
+-----------------------------------------------------------------------------------+
|                   GOOGLE CLOUD ARGOLIS: kof-prod-2027 (us-central1)               |
|                                                                                   |
|  [ADMIN ARGOLIS] ---> Asigna Billing Account + Org Policy Exceptions (allUsers)   |
|         |                                                                         |
|         +---> Crea Single Service Account: sa-kof-webapp-core                     |
|                    |                                                              |
|                    +---> roles/bigquery.admin                                     |
|                    +---> roles/aiplatform.user                                    |
|                    +---> roles/run.invoker & roles/storage.objectAdmin            |
|                    +---> roles/fleetengine.consumer (CFR / Maps)                  |
|                                                                                   |
|  +----------------------------------+    +-------------------------------------+  |
|  |       BIGQUERY (kof_2027)        |    |       VERTEX AI & GOOGLE MAPS       |  |
|  | - sap_vbak_vbap (Pedidos)        |    | - Gemini (Copiloto Valeria & Mateo) |  |
|  | - sap_mard (Inventario CEDIS)    |    | - Google Maps Tiles (m, y, traffic) |  |
|  | - sap_likp_lips (Entregas T2)    |    | - Cloud Fleet Routing (CFR)         |  |
|  | - sap_envase_retornable (T2)     |    +------------------+------------------+  |
|  | - BQML: model_predict_t2_oos     |                       |                     |
|  +----------------+-----------------+                       |                     |
|                   |                                         |                     |
|                   +--------------------+--------------------+                     |
|                                        |                                          |
|                                        v                                          |
|  +-----------------------------------------------------------------------------+  |
|  |                 CLOUD RUN SERVICE (Acceso Público: allUsers)                |  |
|  |   Backend API (sa-kof-webapp-core) <---> Frontend WebApp KOF (#F40009)      |  |
|  +-----------------------------------------------------------------------------+  |
+-----------------------------------------------------------------------------------+
```

---

## 3. Flujo de Ejecución Paso a Paso

### Paso 1: Inicialización Interactiva (RF-01)
Antes de ejecutar cualquier comando en `gcloud`, el agente **DEBE detenerse y confirmar** con el Administrador de Argolis:
1. **`PROJECT_ID`**: Confirmar uso de `kof-prod-2027` (o el ID deseado).
2. **`REGION`**: Confirmar `us-central1`.
3. **`BILLING_ACCOUNT_ID`**: Solicitar o listar cuentas de facturación disponibles (`gcloud billing accounts list`) para vincular el nuevo proyecto con cuota activa.

### Paso 2: Estructura de Directorios Harness Engineering (RF-03)
Verificar y construir la estructura exacta del workspace si no existe, tomando como referencia `/specs/tech/aprobicionamiento.md`:

```bash
mkdir -p src/texto src/data specs/tech backend frontend
touch specs/Contexto_Dominio_Especificación_Secundaria_T2.md
touch specs/tech/aprobicionamiento.md
```

### Paso 3: Aprovisionamiento de Proyecto, Billing y Org Policies en Argolis (RF-02, RF-10)
Ejecutar el script basado en `/specs/tech/aprobicionamiento.md` bajo las credenciales del Administrador de Argolis actual:

```bash
export PROJECT_ID="kof-prod-2027"
export REGION="us-central1"
export DATASET_ID="kof_2027"
export SA_NAME="sa-kof-webapp-core"
export SA_EMAIL="${SA_NAME}@${PROJECT_ID}.iam.gserviceaccount.com"
export ADMIN_USER=\$(gcloud config get-value account)

# 1. Crear proyecto y vincular Billing Account con cuota
gcloud projects create \$PROJECT_ID --name="KOF Distribucion Secundaria T2 2027"
gcloud billing projects link $PROJECT_ID --billing-account=$BILLING_ACCOUNT_ID
gcloud config set project \$PROJECT_ID

# 2. Habilitar APIs requeridas (BigQuery, Vertex AI, Cloud Run, Maps, Cloud Build)
gcloud services enable \
  bigquery.googleapis.com \
  aiplatform.googleapis.com \
  run.googleapis.com \
  cloudbuild.googleapis.com \
  artifactregistry.googleapis.com \
  iam.googleapis.com \
  orgpolicy.googleapis.com \
  maps-backend.googleapis.com \
  routes.googleapis.com

# 3. Exención de Org Policy en Argolis para permitir acceso público (allUsers en Cloud Run)
gcloud resource-manager org-policies disable-enforce iam.allowedPolicyMemberDomains --project=\$PROJECT_ID || true

# 4. Crear Single Service Account (Única línea de privilegios)
gcloud iam service-accounts create \$SA_NAME \
  --display-name="KOF WebApp Core Single Service Account" \
  --description="Cuenta de servicio unica para BigQuery, Vertex AI, Maps y Cloud Run"

# 5. Asignación de privilegios por el Admin de Argolis
for ROLE in \
  "roles/bigquery.admin" \
  "roles/aiplatform.user" \
  "roles/run.admin" \
  "roles/storage.admin" \
  "roles/iam.serviceAccountUser" \
  "roles/logging.logWriter"; do
  gcloud projects add-iam-policy-binding \$PROJECT_ID \
    --member="serviceAccount:\${SA_EMAIL}" \
    --role="\$ROLE"
done
```

### Paso 4: Creación de Dataset BigQuery e Ingesta Directa desde GCS (RF-05)
Crear el dataset `kof_2027` e ingestar directamente los archivos CSV sintéticos de SAP (`VBAK/VBAP`, `MARD`, `LIKP/LIPS`, control de envase retornable) desde el bucket público `gs://casm_open_data/kof/*.csv` sin descargarlos al disco local, más cualquier archivo CSV adicional que exista en `/src/data`:

```bash
export GCS_SOURCE_PATH="gs://casm_open_data/kof"

# 1. Crear dataset en us-central1
bq --project_id="$PROJECT_ID" --location="$REGION" mk --dataset \
  --description="Data Sintetica SAP T2 y Logistica Inversa KOF" \
  "${PROJECT_ID}:${DATASET_ID}"

# 2. Ingesta directa desde Google Cloud Storage (sin pasar por disco local)
for gcs_uri in \$(gsutil ls "\${GCS_SOURCE_PATH}/*.csv" 2>/dev/null); do
  table_name=$(basename "$gcs_uri" .csv | tr '[:upper:]' '[:lower:]' | tr '-' '_')
  echo "Ingestando desde GCS: ${gcs_uri} ->${PROJECT_ID}:${DATASET_ID}.${table_name}"
  bq load \
    --project_id="\$PROJECT_ID" \
    --source_format=CSV \
    --skip_leading_rows=1 \
    --autodetect \
    --replace \
    "\${PROJECT_ID}:${DATASET_ID}.${table_name}" \
    "\$gcs_uri"
done

# 3. Ingesta complementaria si existen archivos CSV locales en /src/data
for file in src/data/*.csv; do
  if [ -f "\$file" ]; then
    table_name=$(basename "$file" .csv | tr '[:upper:]' '[:lower:]' | tr '-' '_')
    echo "Ingestando archivo local: ${file} ->${PROJECT_ID}:${DATASET_ID}.${table_name}"
    bq load \
      --project_id="\$PROJECT_ID" \
      --source_format=CSV \
      --skip_leading_rows=1 \
      --autodetect \
      --replace \
      "\${PROJECT_ID}:${DATASET_ID}.${table_name}" \
      "\$file"
  fi
done
```

### Paso 5: Entrenamiento del Modelo Predictivo T2 en BigQuery ML (RF-06)
Crear el modelo `model_predict_t2_oos_returnables` para predecir probabilidad de quiebre de stock (OOS), retrasos por clima/inundación en ruta T2 y déficit de recuperación de envase retornable:

```sql
CREATE OR REPLACE MODEL `kof-prod-2027.kof_2027.model_predict_t2_oos_returnables`
OPTIONS(
  model_type='LOGISTIC_REG',
  input_label_cols=['riesgo_quiebre_o_retraso'],
  auto_class_weights=TRUE
) AS
SELECT
  cedis_id,
  ruta_id,
  volumen_cajas_fisicas,
  porcentaje_envase_retornable,
  inventario_disponible_mard,
  nivel_lluvia_mm,
  indice_congestion_vial,
  hora_salida_ruteo_nocturno,
  riesgo_quiebre_o_retraso
FROM `kof-prod-2027.kof_2027.sap_likp_lips`;
```

### Paso 6: Compuerta de Validación (Gate Check) en `/src/texto`
**REGLA BLOQUEANTE DE FLUJO:**
Antes de invocar el segundo skill (`kof-t2-webapp-builder`) para construir la Web Application en 20 minutos, el agente **DEBE verificar** que existe al menos un archivo `.txt` con contenido válido en `/src/texto/`:

```bash
if [ -z "\$(ls -A src/texto/*.txt 2>/dev/null)" ]; then
  echo "⏸️ APROVISIONAMIENTO GCP COMPLETADO."
  echo "Infraestructura en kof-prod-2027, Single Service Account (sa-kof-webapp-core), BigQuery (kof_2027 desde gs://casm_open_data/kof) y BQML listos."
  echo "ACCIÓN REQUERIDA: Coloque el archivo de transcripción (.txt) en '/src/texto/' para desbloquear la construcción de la Web App (tiempo estimado: 20 min)."
  exit 0
else
  echo "✅ Archivo detectado en /src/texto/. Infraestructura lista. Procediendo a ejecutar 'kof-t2-webapp-builder'."
fi
```
