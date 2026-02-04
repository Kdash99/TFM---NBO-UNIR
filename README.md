# Evaluación de modelos NBO (Next Best Offer) para recomendación de productos
# de consumo masivo orientados a B2B

## Información académica

**Trabajo:** Trabajo Fin de Máster (TFM)  
**Máster:** Máster Universitario en Inteligencia Artificial  
**Universidad:** Universidad Internacional de La Rioja (UNIR)

**Autores:**
- Daniel Steven Asanza Erazo  
- Jorge David Gualavisí Mejía  

**Director:** Yeray Mezquita  
**Año:** 2025

## Descripción

Este repositorio contiene los notebooks, scripts y artefactos experimentales
desarrollados para el Trabajo Fin de Máster cuyo objetivo es evaluar y comparar
diferentes arquitecturas de recomendación orientadas a estrategias de
Next Best Offer (NBO) en entornos B2B del sector de consumo masivo (FMCG).

El trabajo adopta un enfoque experimental y aplicado, utilizando públicos y un 
pipeline reproducible para comparar modelos colaborativos, híbridos y neuronales 
bajo métricas técnicas y métricas de negocio.

## Objetivo del repositorio

El objetivo de este repositorio es:

- Garantizar la **reproducibilidad** de los experimentos descritos en la memoria.
- Servir como **anexo técnico** del TFM.
- Facilitar la **evaluación académica** de los modelos implementados.
- Documentar de forma transparente el pipeline de datos, entrenamiento y evaluación.

Este repositorio **no representa un sistema productivo**, sino un entorno
controlado de experimentación académica.

## Modelos evaluados

El estudio compara tres enfoques representativos del estado del arte:

1. **ALS implícito (Baseline)**
   - Filtrado colaborativo basado en factorización matricial.
   - Utilizado como línea base por su eficiencia y escalabilidad.

2. **Modelo híbrido LightFM**
   - Integración de señales colaborativas y metadatos de clientes y productos.
   - Diseñado para mitigar la dispersión y el cold start parcial en B2B.

3. **Red neuronal Two-Tower**
   - Arquitectura de Deep Learning con embeddings separados para usuarios e ítems.
   - Implementada en PyTorch.

## Métricas de evaluación

### Métricas técnicas (ranking)
- Recall@K
- NDCG@K

### Métricas de negocio
- Margen@K
- Cobertura de clientes
- Diversidad de portafolio

La evaluación se realiza mediante una **partición temporal estricta**
(train / validation / test) para evitar data leakage.

## Requisitos técnicos

- Python 3.9+
- Anaconda / Miniconda
- Librerías principales:
  - implicit
  - lightfm
  - pytorch
  - pandas
  - numpy
  - scikit-learn

## Nota académica

Este repositorio ha sido desarrollado exclusivamente con fines académicos
como parte del Trabajo Fin de Máster.

Los resultados y conclusiones deben interpretarse dentro del
contexto experimental descrito en la memoria.
