Aprovisionamiento GCP (Argolis & Single Service Account)
```bash
#!/bin/bash
set -e

# Variables capturadas del usuario
export PROJECT_ID="<USER_INPUT_PROJECT_ID>"
export REGION="<USER_INPUT_REGION>"
export CURRENT_USER=$(gcloud config get-value account)
export SA_NAME="sa-kof-webapp-core"
export SA_EMAIL="${SA_NAME}@${PROJECT_ID}.iam.gserviceaccount.com"

# 1. Obtener Billing Account activo de Argolis
export BILLING_ACCOUNT=$(gcloud billing accounts list --filter="open=true" --format="value(name)" | head -n 1)

# 2. Crear Proyecto y Vincular Billing Account
gcloud projects create $PROJECT_ID --name="KOF Audio-to-WebApp" --organization=1000608261674
gcloud billing projects link $PROJECT_ID --billing-account=$BILLING_ACCOUNT
gcloud config set project $PROJECT_ID

# 3. Habilitar APIs requeridas en paralelo (Optimización de tiempo)
gcloud services enable \
  speech.googleapis.com \
  aiplatform.googleapis.com \
  bigquery.googleapis.com \
  bigquerydatatransfer.googleapis.com \
  dialogflow.googleapis.com \
  run.googleapis.com \
  cloudbuild.googleapis.com \
  artifactregistry.googleapis.com \
  storage.googleapis.com \
  orgpolicy.googleapis.com \
  iam.googleapis.com

# 4. Crear Service Account Única (Single Line of Privileges)
gcloud iam service-accounts create $SA_NAME \
  --display-name="KOF Unified WebApp & AI Service Account"

# 5. Admin de Argolis asigna roles necesarios a la Service Account y a sí mismo para impersonation
ROLES=(
  "roles/bigquery.admin"
  "roles/aiplatform.user"
  "roles/storage.admin"
  "roles/dialogflow.admin"
  "roles/run.admin"
  "roles/speech.client"
  "roles/iam.serviceAccountUser"
)

for ROLE in "${ROLES[@]}"; do
  gcloud projects add-iam-policy-binding $PROJECT_ID \
    --member="serviceAccount:${SA_EMAIL}" \
    --role="$ROLE" --quiet
done

# Permitir al usuario actual de Argolis impersonar la Service Account
gcloud iam service-accounts add-iam-policy-binding $SA_EMAIL \
  --member="user:${CURRENT_USER}" \
  --role="roles/iam.serviceAccountTokenCreator"
```
