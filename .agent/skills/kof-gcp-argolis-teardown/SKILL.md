---
name: kof-gcp-argolis-teardown
description: Skill de desmantelamiento (teardown) ordenado y seguro de toda la infraestructura, datos sintéticos SAP, modelos BQML, servicios Cloud Run, Single Service Account y proyecto GCP Argolis creados para la demo de Coca-Cola FEMSA (KOF) Distribución Secundaria (T2). Incluye confirmación interactiva y opción de limpieza parcial (solo recursos) o total (eliminación del proyecto Argolis).
---

# Skill: Teardown de Infraestructura y WebApp KOF T2 (GCP Argolis)

Este skill revierte y elimina de forma limpia, auditada y segura todos los recursos creados por **`kof-gcp-argolis-provisioner`** y **`kof-t2-webapp-builder`** en Google Cloud Platform (Argolis) y en el entorno local del workspace.

---

## 1. Reglas de Seguridad y Confirmación Obligatoria

Antes de ejecutar cualquier comando destructivo (`delete`, `rm`, `unlink`), el agente **DEBE detenerse y solicitar confirmación explícita** al Administrador de Argolis sobre los siguientes parámetros:

1. **`PROJECT_ID`**: Confirmar el proyecto objetivo (default: `kof-prod-2027`).
2. **`REGION`**: Confirmar la región (default: `us-central1`).
3. **`TEARDOWN_MODE`** (Modo de desmantelamiento):
   * **Modo A — Limpieza de Recursos (`resources-only`):** Elimina Cloud Run, Artifact Registry, modelos BQML, dataset BigQuery (`kof_2027`), la *Service Account* (`sa-kof-webapp-core`) y los bindings IAM, **conservando el proyecto `kof-prod-2027`** y su vinculación de billing listos para una futura re-ejecución.
   * **Modo B — Eliminación Total del Proyecto (`full-project`):** Ejecuta la limpieza de recursos, desvincula el Billing Account y ejecuta `gcloud projects delete` sobre `kof-prod-2027` (enviándolo a estado `DELETE_REQUESTED` en Argolis).
4. **`CLEAN_LOCAL_HARNESS`** (`true` / `false`): Confirmar si se deben eliminar los archivos generados en `/backend`, `/frontend` y CSVs sintéticos generados, **preservando intactos** los archivos originales del usuario en `/src/texto` y `/specs`.

---

## 2. Flujo de Desmantelamiento (Mermaid & ASCII)

### A. Diagrama de Secuencia Teardown (Mermaid)
```mermaid
flowchart TD
    START([Inicio: Solicitud Teardown KOF T2]) --> CONFIRM{"Confirmación Admin Argolis<br/>PROJECT_ID + Modo (A o B)"}
    CONFIRM -->|Confirmado| STEP1["1. Eliminar Servicio Cloud Run<br/>(kof-t2-webapp-demo)"]
    STEP1 --> STEP2["2. Purgar Imágenes y Repositorios<br/>Artifact Registry (cloud-run-source-deploy)"]
    STEP2 --> STEP3["3. Eliminar Modelo BQML y Dataset BigQuery<br/>(kof_2027 + tablas SAP sintéticas)"]
    STEP3 --> STEP4["4. Revocar IAM Bindings y Eliminar<br/>Single Service Account (sa-kof-webapp-core)"]
    STEP4 --> MODE_CHECK{"¿Modo B: full-project?"}
    MODE_CHECK -->|Sí| STEP5["5. Desvincular Billing Account y<br/>Ejecutar gcloud projects delete"]
    MODE_CHECK -->|No| STEP6["5. Conservar Proyecto Vacío<br/>kof-prod-2027"]
    STEP5 --> LOCAL{"¿Limpiar archivos locales<br/>generados?"}
    STEP6 --> LOCAL
    LOCAL -->|Sí| CLEAN["Borrar /backend, /frontend y temporales<br/>(Proteger /src/texto y /specs)"]
    LOCAL -->|No| REPORT
    CLEAN --> REPORT([Reporte Final de Auditoría Teardown])
```

### B. Secuencia en Texto ASCII
```text
+-----------------------------------------------------------------------------------+
|                     TEARDOWN PIPELINE: KOF T2 (kof-prod-2027)                     |
+-----------------------------------------------------------------------------------+
  [0] CONFIRMACIÓN ADMIN ---> Valida PROJECT_ID, REGION y Modo (resources vs project)
         |
         v
  [1] CLOUD RUN & REGISTRY -> Elimina servicio 'kof-t2-webapp-demo' (allUsers)
         |                    Elimina imágenes en Artifact Registry / Cloud Build
         v
  [2] BIGQUERY & BQML ------> Drop 'model_predict_t2_oos_returnables'
         |                    Drop dataset 'kof_2027' (VBAK/VBAP, MARD, LIKP/LIPS)
         v
  [3] IAM & SERVICE ACCOUNT > Revoca roles IAM del proyecto
         |                    Elimina 'sa-kof-webapp-core@kof-prod-2027.iam...'
         v
  [4] PROYECTO Y BILLING ---> [Solo Modo B] Desvincula Billing Account
         |                    Ejecuta 'gcloud projects delete kof-prod-2027'
         v
  [5] WORKSPACE LOCAL ------> [Opcional] Limpia /backend y /frontend
                              PROTEGE: /src/texto/* y /specs/*
+-----------------------------------------------------------------------------------+
```

---

## 3. Ejecución Paso a Paso

### Paso 1: Configuración de Variables
```bash
export PROJECT_ID="kof-prod-2027"
export REGION="us-central1"
export DATASET_ID="kof_2027"
export SERVICE_NAME="kof-t2-webapp-demo"
export SA_NAME="sa-kof-webapp-core"
export SA_EMAIL="${SA_NAME}@${PROJECT_ID}.iam.gserviceaccount.com"

gcloud config set project $PROJECT_ID
```

### Paso 2: Eliminación de Cloud Run y Artefactos de Contenedor
```bash
# 1. Eliminar el servicio público de Cloud Run
gcloud run services delete $SERVICE_NAME \
  --project=$PROJECT_ID \
  --region=$REGION \
  --quiet || echo "Servicio Cloud Run no encontrado o ya eliminado."

# 2. Eliminar repositorio de Artifact Registry creado por --source deploy
gcloud artifacts repositories delete cloud-run-source-deploy \
  --project=$PROJECT_ID \
  --location=$REGION \
  --quiet || echo "Repositorio Artifact Registry no encontrado o ya eliminado."

# 3. Limpiar buckets temporales de Cloud Build / Staging
for bucket in $(gsutil ls -p $PROJECT_ID 2>/dev/null | grep -E "cloudbuild|run-sources"); do
  gsutil -m rm -r "$bucket" || true
done
```

### Paso 3: Eliminación de Modelos Predictivos BQML y Dataset BigQuery (`kof_2027`)
```bash
# Eliminar el dataset completo incluyendo tablas SAP sintéticas y el modelo BQML
bq rm -r -f -d "${PROJECT_ID}:${DATASET_ID}" || echo "Dataset ${DATASET_ID} no encontrado o ya eliminado."
```

### Paso 4: Revocación de Privilegios IAM y Eliminación de Single Service Account
```bash
# 1. Remover todos los bindings IAM asociados a sa-kof-webapp-core
for ROLE in \
  "roles/bigquery.admin" \
  "roles/aiplatform.user" \
  "roles/run.admin" \
  "roles/storage.admin" \
  "roles/iam.serviceAccountUser" \
  "roles/logging.logWriter"; do
  gcloud projects remove-iam-policy-binding $PROJECT_ID \
    --member="serviceAccount:${SA_EMAIL}" \
    --role="$ROLE" \
    --quiet 2>/dev/null || true
done

# 2. Eliminar la Single Service Account
gcloud iam service-accounts delete $SA_EMAIL \
  --project=$PROJECT_ID \
  --quiet || echo "Service Account ${SA_EMAIL} no encontrada o ya eliminada."
```

### Paso 5: Desvinculación de Billing y Eliminación del Proyecto Argolis (Solo Modo B: `full-project`)
*Ejecutar únicamente si el Administrador de Argolis seleccionó **`full-project`**:*

```bash
# 1. Desvincular el Billing Account para detener cualquier cargo residual
gcloud billing projects unlink $PROJECT_ID || echo "Billing ya desvinculado."

# 2. Eliminar el proyecto en Argolis
gcloud projects delete $PROJECT_ID --quiet
```

### Paso 6: Limpieza Segura del Workspace Local (Opcional)
Si el usuario solicitó `CLEAN_LOCAL_HARNESS=true`, eliminar únicamente el código generado de la aplicación, **manteniendo intactos** los insumos de negocio y especificaciones (`/src/texto` y `/specs`):

```bash
rm -rf backend/ frontend/ Dockerfile .dockerignore
echo "✅ Artefactos de aplicación eliminados. Se preservaron /src/texto, /src/data y /specs."
```

---

## 4. Checklist de Verificación Post-Teardown
Al finalizar, presentar al Administrador de Argolis una tabla de verificación confirmando el estado de cada componente:

| Recurso | Identificador | Estado Post-Teardown |
| :--- | :--- | :--- |
| **Cloud Run Service** | `kof-t2-webapp-demo` (`us-central1`) | Eliminado (Endpoint público desactivado) |
| **Artifact Registry & Buckets** | `cloud-run-source-deploy` / staging | Eliminados |
| **BigQuery ML Model** | `kof_2027.model_predict_t2_oos_returnables` | Eliminado |
| **BigQuery Dataset & Tablas SAP** | `kof_2027` (`VBAK/VBAP`, `MARD`, `LIKP/LIPS`) | Eliminados |
| **Single Service Account** | `sa-kof-webapp-core@kof-prod-2027.iam...` | Roles revocados y cuenta eliminada |
| **Proyecto GCP Argolis** | `kof-prod-2027` | Conservado limpio (Modo A) / Eliminado (Modo B) |
| **Insumos Locales** | `/src/texto/*` y `/specs/*` | Preservados intactos |