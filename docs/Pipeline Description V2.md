# Descripción de pipeline ML propuesta para diagnóstico de enfermedades (comunes y huérfanas)

Se propone un pipeline práctico, modular para predecir a partir de síntomas y datos clínicos la probabilidad de que un paciente padezca una enfermedad. El diseño contempla dos retos claves: **clases con muchos datos (comunes)** y **clases con muy pocos ejemplos (huérfanas)**.

---
# Fases:

## 1. Conceptualización del problema

Construir una solución que, dada una entrada clínica (síntomas, signos, pruebas, demográficos), entregue una predicción probabilística para una o varias enfermedades. Debe:

* Mantener alta sensibilidad en enfermedades críticas (bajo falso negativo).
* Manejar la escasez de datos para enfermedades huérfanas.
* Ser explicable y apta para validación clínica y despliegue seguro.

---

# 2. Diseño 

## **Suposiciones del sistema**

1. El **hospital al que se le desarrolla la solución** provee acceso periódico a datos clínicos anonimizados de pacientes.
2. Los datos pueden llegar en múltiples formatos: JSON por API, CSV/Parquet por lotes, HL7/FHIR desde sistemas hospitalarios, archivos de radiología y texto clínico.
3. La solución se desplegará en **AWS** como entorno primario.
4. Las predicciones deben hacerse desde un endpoint accesible para la red de hospitales—**tiempo real o batch**.
5. El sistema debe manejar **dos realidades simultáneas**:

   * Enfermedades **comunes** → datasets grandes.
   * Enfermedades **huérfanas** → datasets extremadamente pequeños, riesgo de sobreajuste.
6. El pipeline debe ser completamente trazable y auditable (requisito médico y regulatorio).

---
# 3. Desarrollo — detalle por etapa

## 1. **Ingesta y Gobernanza de Datos**

### Objetivo

Capturar, versionar y catalogar datos clínicos provenientes de múltiples fuentes, garantizando anonimización y cumplimiento normativo.

### Tecnologías y justificación

| Componente                                                  | Tecnología                           | Razón                                                                                   |
| ----------------------------------------------------------- | ------------------------------------ | --------------------------------------------------------------------------------------- |
| Ingesta batch                                               | **AWS S3**, AWS DataSync             | S3 es estándar para data lakes, DataSync automatiza movimiento seguro desde hospitales. |                                           |
| API ingestion                                               | **AWS API Gateway + Lambda**         | Interfaz segura para recibir datos en formato FHIR/HL7.                                 |
| Base NoSQL                                                  | **Apache Cassandra (AWS Keyspaces)** | Ideal para datos clínicos de acceso rápido, escalabilidad horizontal.                   |

### Procesos clave

* Lineage documentado con **Databricks Unity Catalog**.

---

## 2. **ETL, Limpieza y Transformación**

### Objetivo

Estandarizar, limpiar, enriquecer y validar los datos clínicos antes del modelado.

### Tecnologías

* **Databricks** como entorno de ETL → Spark + notebooks colaborativos.
* **PySpark** para procesamiento distribuido (necesario por volumen y heterogeneidad).
* **Pandas** para tareas pequeñas ad-hoc.
* **Scikit-learn** para imputación no trivial (KNNImputer, Iterative Imputer).
* **MLflow** para registrar transformaciones previas al entrenamiento.

### Transformaciones relevantes

* Limpieza de texto clínico y tokenización con **Spark NLP (Healthcare)**.
* Manejo de missing → imputación basada en modelos con justificación clínica.
* Generación de tablas en formato **Delta Lake** dentro de Databricks.

---

## 3. **Feature Store**

### Objetivo

Garantizar consistencia entre entrenamiento y predicción.

### Tecnología

* **Databricks Feature Store** o **Feast** montado sobre S3 + Cassandra.

### Razón

Permite:

* Versionar features
* Documentar su origen
* Prevenir fuga de información
* Servir features de forma online para predicción en tiempo real

---

## 4. **Experimentación y Entrenamiento**

### Objetivo

Entrenar múltiples modelos especializados según disponibilidad de datos y tipo de enfermedad.

### Tecnologías

* **Databricks ML Runtime** (GPU/CPU según carga).
* **MLflow Tracking** para versionado de experimentos.
* **Hyperopt / Optuna** para búsqueda inteligente de hiperparámetros.
* **Docker** para estandarizar runtime antes de despliegue.
* **Bitbucket como repositorio del código** + hooks de CI.

### Estrategias para enfermedades huérfanas

* Transfer learning desde modelos entrenados con enfermedades comunes.

### Métricas por tipo de enfermedad

| Tipo          | Métricas clave                                                     |
| ------------- | ------------------------------------------------------------------ |
| **Comunes**   | ROC-AUC, especificidad, precisión general                          |
| **Huérfanas** | Recall, AUC-PR, sensibilidad, Brier score, intervalos de confianza |

---

## 5. **Model Registry**

### Tecnología: **MLflow Model Registry**

Justificación:

* Permite versionado de modelos
* Permite aprobación manual del modelo por médicos
* Se integra nativamente con Databricks, Docker y AWS ML endpoints

---

# 4. **CI/CD y Despliegue**

### Objetivo

Automatizar pruebas, construcción de imágenes y despliegues.

### Tecnologías recomendadas

* **Bitbucket Pipelines** o **Databricks Workflows** para CI/CD.
* **Docker** para empaquetar el modelo.
* **AWS ECR** → almacenar imágenes de los modelos.
* **Terraform** para describir infraestructura reproducible.
* **Unit tests + integration tests** (pytest).
* **SAST/SCA** con SonarQube o Snyk.

### Etapas del pipeline

1. Validación del código (linting, tests automatizados).
2. Entrenamiento automático en Databricks.
3. Registro del modelo en MLflow.
4. Construcción y subida de imagen Docker a ECR.
5. Despliegue automático según entorno (dev / qa / prod).

---

## **Despliegue y Serving**

### Objetivo

Servir predicciones vía API, con escalabilidad y baja latencia.

### Arquitectura base en AWS

1. **EC2** como servidor principal del modelo.
2. El modelo corre dentro de un Docker pull desde **ECR**.
3. API de inferencia construida con **FastAPI**.
4. Feature store online → Cassandra.
5. Balanceador: **AWS ALB**.
6. Logs: **AWS CloudWatch Logs**.

---

## **Monitoreo, Alertas y Observabilidad**

### Objetivo

Detectar:

* Caídas en desempeño
* Drift de datos o concepto
* Desviación en la distribución por enfermedad huérfana
* Problemas éticos o de sesgo poblacional

### Tecnologías

| Capa             | Tecnología               | Razón                                  |
| ---------------- | ------------------------ | -------------------------------------- |
| Métricas         | **Prometheus + Grafana** | Dashboards.                            |
| Logs             | **CloudWatch**           | Centralización.                        |
| Data/Model Drift | **EvidentlyAI**          | Métricas listas para salud del modelo. |


### Alertas críticas

* Baja sensibilidad en enfermedades raras
* Cambio brusco en la distribución de síntomas
* Aumento de incertidumbre en predicciones

---

## **Retraining Automatizado**

### Disparadores

* Evidencia de drift
* Nuevos casos clínicos confirmados
* Cambios de protocolos médicos

### Orquestación

* **Apache Airflow** → programar y ejecutar:

  * ETL
  * Entrenamiento
  * Validación
  * Registro
  * Despliegue
* Aprobación humana final (médico responsable).

---

![alt text](Diagrama-pipelineV2.png)