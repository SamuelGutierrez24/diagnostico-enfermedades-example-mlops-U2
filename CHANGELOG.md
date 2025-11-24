# CHANGELOG - Pipeline ML para Diagnóstico de Enfermedades

Registro de cambios entre la propuesta original (V1 - Semana 1) y la propuesta actualizada (V2 - Ejercicio actual).

---

## [V2] - Propuesta Actualizada (Ejercicio Actual)

###  Cambios Estratégicos Principales

#### **NUEVO: Suposiciones del Sistema**
Se agregó una sección completa de suposiciones del sistema que establece el contexto operativo:
-  **Proveedor definido**: La aseguradora como fuente principal de datos
-  **Formatos especificados**: JSON, CSV/Parquet, HL7/FHIR, radiología y texto clínico
-  **Cloud provider definido**: AWS como entorno primario
-  **Modo de predicción**: Tiempo real o batch desde endpoint accesible
-  **Trazabilidad**: Requisito explícito de auditoría médica y regulatoria

**Impacto**: Esta sección establece un contexto claro que faltaba en V1, permitiendo decisiones técnicas más concretas.

---

### Cambios en la Sección de Diseño

#### **ELIMINADO: Restricciones / Limitaciones**
La V1 incluía una subsección de restricciones genéricas. En V2 se reemplazó por suposiciones del sistema más específicas.

**Componentes removidos de V1**:
- Lista genérica de restricciones (privacidad, datos ruidosos, desbalance, interpretabilidad, predicción en tiempo real)

**Razón del cambio**: Las restricciones se abordan ahora dentro de cada componente técnico específico.

#### **ELIMINADO: Tipos de Datos**
La V1 incluía una subsección descriptiva de tipos de datos (estructurados, no estructurados, señales temporales, etiquetas).

**Razón del cambio**: Esta información se integra ahora en las secciones de ETL y Feature Engineering.

#### **ELIMINADO: Arquitectura General del Pipeline (componentes)**
La V1 listaba 12 componentes de forma enumerada sin detalles técnicos:
1. Ingesta y catalogación
2. Anonimización
3. ETL y calidad
4. Feature store
5. EDA y generación de cohortes
6. Preprocesamiento
7. Entrenamiento
8. Validación clínica
9. Registro de modelos
10. Servir / Deploy
11. Monitoreo
12. Retraining / MLOps

**Razón del cambio**: Estos componentes ahora tienen secciones dedicadas con tecnologías específicas y justificaciones.

---

### Cambios en Desarrollo - Detalle por Etapa

#### **1. Ingesta y Gobernanza de Datos**

**V1 (genérico)**:
- Lista de actividades sin tecnologías específicas
- Registrar orígenes, políticas de acceso, lineage

**V2 (específico y técnico)**:
- **Tecnologías definidas con justificación**:
  - AWS S3 + AWS DataSync para ingesta batch
  - AWS API Gateway + Lambda para APIs
  - Apache Cassandra (AWS Keyspaces) para almacenamiento NoSQL
- **Objetivo claro**: Capturar, versionar y catalogar
- **Lineage con Databricks Unity Catalog**

**Impacto**: De descripción conceptual a arquitectura implementable.

---

#### **2. ETL, Limpieza y Transformación**

**V1**:
- Subsección "Limpieza y normalización" básica
- Estandarizar unidades, ontologías, imputación simple

**V2**:
- **Stack tecnológico completo**:
  - Databricks (Spark + notebooks)
  - PySpark para procesamiento distribuido
  - Pandas para ad-hoc
  - Scikit-learn para imputación avanzada
  - MLflow para registrar transformaciones
- **Herramientas especializadas**: Spark NLP (Healthcare) para texto clínico
- **Formato de salida**: Delta Lake

**Impacto**: De proceso general a implementación concreta con tecnologías enterprise.

---

#### **3. Feature Store**

**V1**:
- Mencionado como componente (#4) sin detalles
- Referencia genérica a "Feast u otro"

**V2**:
- **Sección dedicada con objetivo claro**
- **Tecnologías específicas**: Databricks Feature Store o Feast sobre S3 + Cassandra
- **Justificación detallada**:
  - Versionado de features
  - Documentación de origen
  - Prevención de data leakage
  - Serving online para tiempo real

**Impacto**: De mención superficial a componente arquitectónico clave.

---

#### **4. Experimentación y Entrenamiento**

**V1 - "Ingeniería de Features"**:
- Listado de tipos de features (demográficas, binarias, temporales, textuales, imágenes)

**V1 - "Modelos Candidatos"**:
- Lista de algoritmos sin contexto de ejecución
- Baselines, deep learning, híbridos, probabilísticos

**V2 - "Experimentación y Entrenamiento"**:
- **Infraestructura definida**:
  - Databricks ML Runtime (GPU/CPU)
  - MLflow Tracking
  - Hyperopt / Optuna
  - Docker para estandarización
  - Bitbucket como repositorio
- **Estrategia específica para huérfanas**: Transfer learning desde comunes
- **Tabla de métricas por tipo de enfermedad**

**Impacto**: De lista de algoritmos a pipeline de experimentación completo.

---

#### **5. Model Registry**

**V1**:
- Mencionado como componente (#9)
- "MLflow, DVC" sin detalles

**V2**:
- **Sección dedicada**
- **Tecnología seleccionada**: MLflow Model Registry
- **Justificación detallada**:
  - Versionado de modelos
  - Aprobación manual por médicos
  - Integración nativa con Databricks, Docker, AWS

**Impacto**: De mención a componente crítico con flujo de aprobación clínica.

---

#### **ELIMINADO: Validación / Testing (como sección independiente)**

**V1 - Sección extensa**:
- Conjuntos train/val/test
- Cross-validation estratificada
- Métricas detalladas por tipo de enfermedad
- Evaluaciones adicionales (curva de decisión, subgrupos, robustez)
- Evaluación humana

**V2**:
- Esta información se integra en "Experimentación y Entrenamiento" de forma más concisa
- Las métricas se presentan en tabla

**Razón del cambio**: Consolidación para evitar redundancia; las métricas son parte del entrenamiento.

---

### Cambios en Producción - Despliegue y Operación

#### **NUEVA SECCIÓN COMPLETA: CI/CD y Despliegue**

**V1**: No existía sección de CI/CD explícita. Solo había:
- Subsección "Despliegue CI/CD" minimalista con 2 bullets

**V2**: Sección robusta con:
- **Objetivo definido**: Automatizar pruebas, construcción, despliegues
- **Tecnologías recomendadas**:
  - Bitbucket Pipelines o Databricks Workflows
  - Docker + AWS ECR
  - Terraform para IaC
  - Pytest para testing
  - SonarQube / Snyk para seguridad
- **Pipeline de 5 etapas**:
  1. Validación del código
  2. Entrenamiento automático
  3. Registro en MLflow
  4. Build y push Docker
  5. Despliegue por entorno

**Impacto**: De mención superficial a proceso DevOps completo.

---

#### **Despliegue y Serving**

**V1 - "Despliegue"**:
- Arquitectura genérica: Docker + Kubernetes, API REST, Feature store, Airflow, Model registry

**V2 - "Despliegue y Serving"**:
- **Arquitectura base en AWS especificada**:
  1. EC2 como servidor
  2. Docker desde ECR
  3. FastAPI para inferencia
  4. Cassandra como feature store online
  5. AWS ALB como balanceador
  6. CloudWatch Logs
- **Objetivo claro**: Predicciones vía API con escalabilidad y baja latencia

**Impacto**: De arquitectura conceptual a diseño de despliegue AWS concreto.

**CAMBIO NOTABLE**: Se cambió de Kubernetes a EC2 + ALB (simplificación para el caso de uso).

---

#### **Monitoreo**

**V1**: Subsecciones múltiples sin tecnologías:
- Monitoreo de datos, performance, clínico, incertidumbre
- Alerta y rollback
- Logging y trazabilidad

**V2 - "Monitoreo, Alertas y Observabilidad"**:
- **Objetivo ampliado**: Incluye problemas éticos y sesgo poblacional
- **Tecnologías en tabla**:
  - Prometheus + Grafana (Métricas y dashboards)
  - CloudWatch (Logs)
  - EvidentlyAI (Data/Model Drift)
- **Alertas críticas específicas**:
  - Baja sensibilidad en raras
  - Cambio en distribución de síntomas
  - Aumento de incertidumbre

**Impacto**: De lista conceptual a stack de observabilidad implementable.

---

#### **Retraining**

**V1 - "Retraining"**:
- Triggers: caída de métricas, drift, nuevos casos
- Estrategia: retraining automático con human-in-the-loop para huérfanas
- Políticas de retención

**V2 - "Retraining Automatizado"**:
- **Disparadores ampliados**: + Cambios de protocolos médicos
- **Orquestación explícita**: Apache Airflow para ETL → Entrenamiento → Validación → Registro → Despliegue
- **Aprobación humana final** por médico responsable

**Impacto**: De proceso descrito a workflow orquestado con Airflow.

---

