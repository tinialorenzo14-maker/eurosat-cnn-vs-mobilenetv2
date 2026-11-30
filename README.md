# EuroSAT - CNN desde cero vs MobileNetV2

Clasificación de uso y cobertura del suelo con imágenes satelitales.

## Problema
Clasificar 27.000 imágenes satelitales de 64x64 en 10 clases: Bosque, Río, Autopista, Cultivos Anuales, Cultivos Permanentes, Vegetación Herbácea, Industrial, Residencial, Pastizal, Mar/Lago.

## Datos
- Dataset: EuroSAT
- Split estratificado 70/15/15 con random_state=42
- Train: 18.899 | Val: 4.051 | Test: 4.050
- Augmentation solo en train: flips y rotaciones de 90°. Sin tocar color porque el color distingue clases.

## Modelos
**1. CNN propia "Dama Juana"**
3 bloques 32-64-128, ReLU, BatchNorm, Dropout 0.25 / 0.5, GlobalAveragePooling. 306.154 parámetros.

**2. MobileNetV2 preentrenada en ImageNet**
Entrada 96x96, normalización [-1, 1]. Fase 1: solo cabeza. Fase 2: fine-tuning últimas 30 capas, 1.523.530 parámetros entrenables.

## Resultados en Test (4.050 imágenes)
| Modelo | Accuracy | F1 macro | Loss |
| --- | --- | --- | --- |
| CNN Dama Juana | 0.9691 | 0.9684 | 0.0996 |
| MobileNetV2 | 0.9570 | 0.9554 | 0.1424 |

Comparación pareada: ambos aciertan 3.795, solo CNN 130, solo MobileNetV2 81, ambos fallan 44. McNemar exacto p = 0.0009.

## Errores principales
- Cultivos Permanentes es la clase más difícil en ambos, confundida con Vegetación Herbácea.
- MobileNetV2 confunde Río <-> Autopista por ser estructuras alargadas.

## Limitación importante
En ejecuciones previas la CNN daba 95.1% a 95.3% y MobileNetV2 95.3% a 95.7%. Se entrenó una sola vez por ejecución, por lo que no se puede afirmar una superioridad definitiva sin medir variabilidad por semilla.

## Stack
Python, TensorFlow / Keras, scikit-learn, Matplotlib, NumPy

## Autores
LUIS ALFREDO LORENZO---Técnico Superior en Ciencia de Datos e IA - ITSE, Santiago del Estero
