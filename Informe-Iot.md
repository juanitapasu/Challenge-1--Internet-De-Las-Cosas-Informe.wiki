# Sistema IoT de Bajo Costo para Monitoreo de Calidad del Aire en la Región Sabana Centro

## Universidad de La Sabana
Facultad de Ingeniería — Programa de Ingeniería Informática  
Curso: Internet de las Cosas (IoT) — Semestre 2026-1  
Docente: Juan Manuel Aranda López King  
Fecha: Marzo 2026  

### Integrantes
- Juanita Parra Suárez — 0000325708  
- Daniel Felipe Pallares Klein — 0000322826  
- Juan Sebastián Ulloa Mejía — 0000271579  

---

# 1. Resumen General

La contaminación del aire representa un riesgo relevante para la salud pública debido a su relación con enfermedades respiratorias y cardiovasculares. En Sabana Centro (Cundinamarca), actividades agropecuarias e industriales pueden incrementar la presencia de contaminantes atmosféricos, incluyendo gases irritantes y material particulado.

Este proyecto presenta un prototipo IoT **autónomo** y **de bajo costo** para monitoreo **in situ**, basado en un **ESP32** y sensores ambientales. El sistema integra: (i) **MQ-135** para gases (en esta fase se analiza principalmente **NH₃** como gas objetivo), (ii) **BME280** para variables meteorológicas (temperatura, humedad y presión), (iii) **LCD** para visualización local en tiempo real, y (v) mecanismo de alerta local (buzzer/indicador).

La solución clasifica el riesgo según umbrales de referencia (OMS/OSHA) y genera alertas tempranas localmente, cumpliendo con la restricción del reto: **sin redes externas de comunicación**.

---

# 2. Introducción

## 2.1 Contexto del Problema

La calidad del aire constituye un factor determinante en la salud pública y en la sostenibilidad ambiental de los territorios. La exposición continua a contaminantes atmosféricos, incluso en concentraciones moderadas, puede generar efectos acumulativos en el sistema respiratorio y cardiovascular, además de impactos indirectos en productividad y bienestar comunitario.

En la región Sabana Centro (Cundinamarca) convergen múltiples fuentes potenciales de emisión atmosférica. Entre las más relevantes se encuentran:

- Actividades agropecuarias intensivas.
- Uso y manejo de fertilizantes nitrogenados.
- Sistemas de producción ganadera.
- Procesos industriales locales.
- Combustión vehicular y transporte intermunicipal.
- Actividades de construcción y movimiento de suelo.

Estas fuentes pueden contribuir tanto a la emisión de gases irritantes —como el amoníaco (NH₃)— como a la generación directa o secundaria de material particulado (PM). En particular, el NH₃ puede reaccionar en la atmósfera con otros compuestos formando partículas finas secundarias, lo que incrementa la complejidad del fenómeno ambiental.

Un aspecto crítico del problema es que el monitoreo ambiental oficial suele concentrarse en estaciones urbanas específicas, lo que puede no reflejar adecuadamente las condiciones de microambientes rurales, zonas periurbanas o entornos productivos concretos. Esto genera una brecha entre la información institucional disponible y la realidad ambiental localizada que experimentan comunidades específicas.

Desde una perspectiva ingenieril, el problema no radica únicamente en la presencia potencial de contaminantes, sino en la ausencia de sistemas de monitoreo accesibles, continuos y autónomos que permitan:

- Detectar incrementos anómalos en tiempo real.
- Generar alertas tempranas ante condiciones de riesgo.
- Caracterizar tendencias ambientales locales.
- Facilitar toma de decisiones preventivas.

Adicionalmente, en contextos donde no se dispone de conectividad permanente o infraestructura IoT avanzada, es necesario que el sistema opere de forma completamente autónoma, sin depender de servicios en la nube ni redes externas de comunicación.

En consecuencia, el problema técnico puede formularse de la siguiente manera:

> ¿Cómo diseñar un sistema embebido, autónomo y de bajo costo que permita medir variables ambientales relevantes, procesarlas localmente, clasificarlas según niveles de riesgo y generar alertas inmediatas in situ, en ausencia de infraestructura de monitoreo continuo y conectividad externa?

Esta formulación integra:

- Restricciones técnicas (procesamiento local en microcontrolador).
- Restricciones económicas (componentes de bajo costo).
- Restricciones de conectividad (operación sin red).
- Necesidad de interpretación automática (clasificación multivariable).
- Pertinencia regional (actividad agropecuaria e industrial en Sabana Centro).

Bajo este contexto, el desarrollo de un prototipo IoT autónomo basado en ESP32 responde a una necesidad real de monitoreo preventivo local, priorizando accesibilidad, replicabilidad y escalabilidad dentro de un entorno académico y experimental.

---

# 3. Alcance y Restricciones

## 3.1 Alcance (incluye)

El sistema IoT desarrollado incluye las siguientes capacidades funcionales:

- Medición in situ de:
  - Material particulado PM1, PM2.5 y PM10 mediante sensor SEN0177.
  - NH₃ (estimación relativa mediante MQ-135).
  - Temperatura, humedad y presión atmosférica mediante BME280.
- Procesamiento local de datos en el ESP32.
- Filtrado y normalización de señales para estabilización de lecturas.
- Clasificación del estado de la calidad del aire mediante:
  - Umbrales regulatorios de referencia.
  - Modelo de clasificación inteligente (K-means + votación ponderada).
- Visualización local de variables ambientales y estado en pantalla LCD I2C.
- Generación de alerta sonora mediante buzzer ante estados Alto o Crítico.
- Operación completamente autónoma sin dependencia de redes externas.

---

## 3.2 Fuera de alcance

El proyecto no incluye:

- Envío de datos a la nube o integración con plataformas IoT externas.
- Desarrollo de aplicación móvil o dashboard web en tiempo real.
- Certificación metrológica oficial o cumplimiento normativo regulatorio formal.
- Implementación de modelos predictivos avanzados (el sistema realiza clasificación, no predicción).
- Integración con sistemas gubernamentales de monitoreo ambiental.

---

## 3.3 Requerimientos Funcionales (RF)

- **RF-01:** Leer concentraciones de PM1, PM2.5 y PM10 desde el sensor SEN0177.
- **RF-02:** Leer señal analógica del MQ-135 y estimar concentración relativa de NH₃.
- **RF-03:** Leer temperatura, humedad y presión desde el BME280.
- **RF-04:** Ejecutar filtrado y normalización de señales.
- **RF-05:** Clasificar el estado ambiental mediante el modelo implementado.
- **RF-06:** Mostrar en LCD las variables medidas y el estado clasificado.
- **RF-07:** Activar alerta sonora cuando el estado sea Alto o Crítico.
- **RF-08:** Permitir ajuste de umbrales durante fase de validación experimental.

---

## 3.4 Requerimientos No Funcionales (RNF)

- **RNF-01:** Bajo costo y facilidad de replicación con componentes comerciales.
- **RNF-02:** Operación autónoma sin conectividad a internet.
- **RNF-03:** Robustez ante variaciones de alimentación eléctrica.
- **RNF-04:** Estabilidad de lectura mediante filtrado por promedio móvil.
- **RNF-05:** Latencia de actualización menor o igual a 2 segundos.
- **RNF-06:** Arquitectura modular que facilite mantenimiento y escalabilidad.

---

## 3.5 Restricciones de Diseño

### Técnicas
- Uso obligatorio de ESP32 como microcontrolador principal.
- Integración de sensores de bajo costo (SEN0177, MQ-135, BME280).
- Procesamiento completamente local sin servicios en la nube.

### Económicas
- Presupuesto limitado acorde a un prototipo académico.
- Selección de componentes comerciales ampliamente disponibles.

### Regulatorias
- Uso de umbrales OMS, OSHA y NIOSH únicamente como referencia técnica.
- El sistema no constituye instrumento certificado de medición ambiental.

### Espacio y Montaje
- Implementación en protoboard o carcasa compacta.
- Diseño portable para pruebas en campo.

### Escalabilidad
- Arquitectura preparada para:
  - Integración futura con almacenamiento SD.
  - Incorporación de conectividad IoT.
  - Implementación de modelos predictivos más avanzados.

### Temporales
- Desarrollo, validación y documentación dentro del cronograma académico del curso.

---

# 4. Arquitectura del Sistema

## 4.1 Diagrama de bloques

El siguiente diagrama representa la arquitectura general del sistema IoT desarrollado, incluyendo módulos de alimentación, adquisición de datos, procesamiento y generación de alertas locales.

![Diagrama de bloques](https://github.com/juanitapasu/Challenge-1--Internet-De-Las-Cosas-Informe/blob/main/Diagrama%20de%20bloques.png?raw=true)

El sistema se compone de cuatro subsistemas principales:
- Módulo de alimentación: fuente de 5V y regulación a 3.3V.
- Módulo de adquisición: MQ-135 (ADC) y BME280 (I2C).
- Módulo de procesamiento: ESP32 con clasificación inteligente.
- Módulo de salida: LCD I2C y buzzer de alerta.


## 4.2 Interfaces de comunicación
- I2C: BME280 y LCD (bus compartido)
- ADC: MQ-135 (entrada analógica)
- GPIO: buzzer/LED (salida digital)

---

# 5. Desarrollo Modular (Software y Hardware)

## 5.1 Módulos software (responsabilidades)
- M1 — Adquisición: lectura MQ-135 (ADC) y BME280 (I2C)
- M2 — Preprocesamiento: filtrado (promedio móvil), detección de outliers simples
- M3 — Conversión/Estimación: estimación relativa/ppm de NH₃ (modelo calibrable)
- M4 — Clasificación: asignación de estado (Aceptable/Precaución/Alto/Crítico)
- M5 — UI: actualización LCD (valores + estado)
- M6 — Registro en puerto serial para depuración y validación experimental
- M7 — Alarmas: buzzer según estado

## 5.2 Criterios de diseño adoptados
- Separación por responsabilidades (módulos desacoplados).
- Umbrales parametrizables (fácil ajuste en pruebas).
- Filtrado simple para estabilidad (promedio móvil N=5 o N=10).
- Registro local para trazabilidad y validación.

## 5.3 Estándares/prácticas aplicadas
- Buenas prácticas de sistemas embebidos: estabilidad de alimentación, desacople, registro de datos, pruebas repetibles.
- Referencia de umbrales: OMS (PM) y OSHA/ACGIH/IDLH (NH₃) como guía.

# 5.4 Componentes de Hardware y Justificación Técnica (BOM)

## 5.4.1 Introducción

La selección de los componentes de hardware se realizó bajo criterios de bajo costo, disponibilidad comercial, facilidad de integración con microcontroladores embebidos y cumplimiento de las restricciones técnicas del reto (operación autónoma, sin redes de comunicación externas y con alerta física in situ).

Cada componente fue elegido considerando su contribución directa a los requerimientos funcionales del sistema:

- Medición de contaminantes gaseosos.
- Medición de variables meteorológicas.
- Procesamiento y clasificación en tiempo real.
- Generación de alerta física local.
- Visualización directa de resultados.

---

## 5.4.2 Tabla de Componentes (Bill of Materials – BOM)

| Componente | Modelo | Función en el sistema | Interfaz | Voltaje de operación | Justificación técnica |
|------------|--------|----------------------|----------|----------------------|----------------------|
| Microcontrolador | ESP32 | Procesamiento, adquisición, clasificación y control de alertas | ADC, I2C, GPIO | 3.3V | Integra ADC de 12 bits, múltiples interfaces digitales y capacidad de procesamiento suficiente para filtrado y lógica de clasificación. Bajo costo y amplia documentación. |
| Sensor de gas | MQ-135 | Detección aproximada de NH₃ | Analógico (ADC) | 5V (módulo) | Sensor semiconductor de bajo costo con sensibilidad a amoníaco. Permite estimación relativa de concentración en entornos ambientales. |
| Sensor ambiental | BME280 (GY-BME280) | Medición de temperatura, humedad y presión | I2C | 3.3V | Integra tres variables meteorológicas clave en un solo módulo, facilitando el análisis de condiciones atmosféricas que afectan la dispersión de contaminantes. |
| Actuador de alerta | Buzzer activo 5V | Generación de alerta sonora in situ | GPIO digital | 5V | Permite notificación inmediata ante niveles críticos, cumpliendo la restricción de alerta física sin red de comunicaciones. |
| Fuente de alimentación | Adaptador 5V – 3A | Alimentación estable del sistema | — | 5V | Proporciona margen de corriente suficiente para ESP32, sensores y actuadores, evitando inestabilidad eléctrica. |

---

## 5.4.3 Justificación Ingenieril de Selección

### ESP32

El ESP32 fue seleccionado como sistema embebido principal debido a:

- ADC de 12 bits para lectura analógica del MQ-135.
- Soporte nativo para I2C requerido por el BME280.
- Capacidad de procesamiento suficiente para implementar filtrado por promedio móvil y lógica de clasificación.
- Bajo costo y amplia comunidad técnica.
- Operación a 3.3V compatible con sensores digitales modernos.

Esta selección cumple con la restricción del reto de emplear un microcontrolador embebido y permite procesamiento completamente local sin dependencia de conectividad externa.

---

### MQ-135 (Sensor de NH₃)

El MQ-135 es un sensor de gas basado en óxido metálico (MOS) sensible a NH₃ y otros compuestos volátiles.

Fue seleccionado porque:

- Permite estimación relativa de concentración de amoníaco.
- Es económicamente accesible.
- Se integra fácilmente mediante entrada analógica.

Dado que la región Sabana Centro presenta actividad agropecuaria e industrial, la medición de NH₃ es coherente con posibles fuentes locales de emisión.

El sistema está orientado a monitoreo preventivo y no a certificación metrológica, por lo que el uso de un sensor de bajo costo es técnicamente justificable dentro del alcance del proyecto.

---

### BME280 (Temperatura, Humedad y Presión)

El BME280 mide:

- Temperatura
- Humedad relativa
- Presión atmosférica

Su inclusión responde a criterios técnicos:

1. La humedad influye en la respuesta del MQ-135.
2. La temperatura afecta procesos de dispersión de contaminantes.
3. La presión atmosférica se relaciona con estabilidad del aire e inversiones térmicas.

La medición de estas variables permite contextualizar la concentración de contaminantes y fortalecer la etapa de análisis experimental.

---

### Buzzer Activo 5V

El reto exige notificación in situ sin uso de redes de comunicación.

El buzzer activo 5V permite:

- Generar alerta inmediata.
- Señalización auditiva ante niveles Alto o Crítico.
- Cumplir el requerimiento funcional de alerta física.

---

### Fuente 5V – 3A

El MQ-135 incorpora una resistencia calefactora que incrementa el consumo eléctrico.

La selección de una fuente 5V – 3A garantiza:

- Estabilidad de voltaje.
- Margen de corriente suficiente.
- Reducción de ruido eléctrico.
- Operación continua sin reinicios del sistema.

---

## 5.4.4 Consideraciones Eléctricas y Compatibilidad de Voltajes

El sistema presenta dos dominios de voltaje:

- 3.3V: ESP32 y BME280.
- 5V: MQ-135 y buzzer.

Consideraciones implementadas:

- Tierra común (GND compartido).
- El buzzer de 5V es controlado mediante una etapa de conmutación (transistor o MOSFET), evitando conectar directamente el GPIO de 3.3V a una carga de 5V.
- Filtrado por software para mitigar ruido en la señal analógica.
- Tiempo de precalentamiento del MQ-135 antes de iniciar mediciones válidas.

Estas decisiones mejoran la estabilidad de las lecturas y protegen el microcontrolador.

---

## 5.4.5 Asignación de Pines

| Función | Pin ESP32 | Tipo |
|----------|-----------|------|
| MQ-135 | GPIO configurado como ADC | Entrada analógica |
| BME280 SDA | GPIO I2C | Comunicación I2C |
| BME280 SCL | GPIO I2C | Comunicación I2C |
| Buzzer | GPIO digital | Salida digital |

La asignación fue definida considerando disponibilidad de ADC y compatibilidad con el bus I2C.

---

## 5.4.6 Limitaciones Técnicas del Hardware

Es importante reconocer las siguientes limitaciones:

- El MQ-135 presenta sensibilidad cruzada a múltiples gases.
- Las mediciones no son equivalentes a estaciones certificadas.
- La respuesta del sensor se ve afectada por humedad y temperatura.
- Requiere precalentamiento para estabilización.

El sistema está diseñado como herramienta de monitoreo preventivo comunitario, no como instrumento regulatorio.

---

## 5.4.7 Conexión con el Diseño del Sistema

La combinación de estos componentes permite:

- Capturar señales ambientales críticas.
- Procesarlas localmente.
- Clasificar el nivel de riesgo.
- Generar alerta física inmediata.
- Cumplir la restricción de no utilizar redes externas.

La selección de materiales es coherente con los objetivos técnicos, las restricciones del reto y el enfoque de diseño ingenieril aplicado.

## 5.5 Sistema Inteligente de Clasificación Multivariable

### 5.5.1 Motivación y Enfoque

Aunque el sistema puede operar con umbrales fijos basados en referencias regulatorias (OSHA, NIOSH, OMS), el comportamiento ambiental presenta variabilidad dinámica y relaciones multivariables que no siempre pueden capturarse mediante límites estáticos.

Con el fin de robustecer la clasificación del estado del aire, se implementó un sistema inteligente basado en:

- Clustering no supervisado (K-means).
- Sistema de votación ponderada.
- Índice de cambio dinámico.
- Flags regulatorias de superación crítica.

Este enfoque permite integrar múltiples variables ambientales y adaptar la decisión final a patrones estadísticos reales observados en los datos.

---

### 5.5.2 Dataset y Proceso de Entrenamiento

El modelo fue entrenado utilizando un conjunto de 42.437 registros históricos que contienen variables ambientales tales como:

- NH₃ (estimación relativa).
- PM10.
- PM2.5.
- PM1.
- Humedad relativa.
- Temperatura.
- Presión atmosférica.

Previo al entrenamiento, los datos fueron sometidos a:

- Limpieza y eliminación de valores atípicos extremos.
- Normalización de variables para evitar dominancia por escala.
- Verificación de consistencia estadística.

El entrenamiento del modelo se realizó de manera offline (fuera del microcontrolador) utilizando herramientas de análisis en entorno de cómputo externo. Posteriormente, los centroides resultantes fueron exportados para su implementación en el ESP32.

El conjunto de datos utilizado para el entrenamiento corresponde al DigitalExposome Dataset disponible en Mendeley Data [7], el cual contiene registros multivariables de contaminantes atmosféricos y condiciones meteorológicas.

---

### 5.5.3 Modelo de Clustering (K-means)

Se empleó el algoritmo K-means con k = 3 clusters, buscando segmentar los estados ambientales en tres categorías estadísticas diferenciadas.

El algoritmo minimiza la suma de distancias cuadráticas dentro de cada cluster:

J = Σ ||xᵢ − μⱼ||²

donde:

- xᵢ representa una observación multivariable.
- μⱼ representa el centroide del cluster j.

Cada nueva medición es asignada al cluster cuyo centroide minimiza la distancia euclidiana.

Posteriormente, los clusters fueron ordenados según la magnitud promedio de concentración contaminante y mapeados semánticamente a:

- Cluster 1 → Estado Aceptable
- Cluster 2 → Estado Precaución
- Cluster 3 → Estado Alto

Este proceso transforma una segmentación matemática en una clasificación interpretable para el usuario.

---

### 5.5.4 Sistema de Votación Ponderada

La decisión final del estado no depende únicamente del cluster asignado.

Se implementó un sistema de votación ponderada basado en tres componentes:

1. Puntuación del cluster (ClusterScore).
2. Índice de cambio dinámico.
3. Flags regulatorias críticas.

La puntuación total se calcula como:

Score_total = w1·ClusterScore + w2·IndiceCambio + w3·Flags

donde:

- w1, w2 y w3 son pesos definidos experimentalmente.
- Los pesos fueron ajustados durante la fase de validación.

La clasificación final se determina mediante umbrales sobre Score_total:

- Score < T1 → Aceptable
- T1 ≤ Score < T2 → Precaución
- Score ≥ T2 → Alto

Este mecanismo permite una decisión más robusta frente a ruido o fluctuaciones leves.

---

### 5.5.5 Índice de Cambio Dinámico

El índice de cambio permite detectar incrementos abruptos en las variables ambientales.

Se define como:

IndiceCambio = |X_t − X_{t−1}|

donde X puede representar un vector multivariable o una combinación ponderada de contaminantes.

Este índice incrementa la puntuación total cuando se detectan cambios significativos, incluso si los valores absolutos aún no superan umbrales regulatorios.

De esta manera, el sistema puede anticipar eventos potencialmente críticos.

---

### 5.5.6 Flags Regulatorias Críticas

Independientemente del resultado del clustering, se implementaron flags binarias basadas en referencias regulatorias internacionales.

Ejemplos:

- Si NH₃ ≥ 50 ppm → Flag de advertencia.
- Si NH₃ ≥ 300 ppm → Flag crítica.
- Si PM2.5 supera valores guía OMS → Flag crítica.

Estas flags incrementan directamente el Score_total, garantizando que concentraciones peligrosas no queden subestimadas por el modelo estadístico.

---

### 5.5.7 Adaptación Local del Modelo

Con el fin de permitir que el sistema se adapte a diferentes entornos geográficos, se implementó un mecanismo de recalibración local.

Durante la fase inicial de despliegue:

1. Se recolectan N muestras del entorno específico.
2. Se evalúa la distribución estadística local.
3. Se ajustan centroides o parámetros de decisión si es necesario.

Este proceso permite que el modelo se adapte a condiciones base distintas sin requerir reentrenamiento completo.

La adaptación mejora la representatividad del modelo en contextos ambientales específicos.

---

### 5.5.8 Implementación en ESP32

Debido a limitaciones computacionales del microcontrolador, el entrenamiento no se realiza en el dispositivo.

El ESP32 únicamente ejecuta:

- Cálculo de distancia a centroides.
- Asignación de cluster.
- Cálculo de índice de cambio.
- Aplicación del sistema de votación.
- Activación de estado y alerta.

Esto permite mantener eficiencia computacional y baja latencia.

---

### 5.5.9 Ventajas del Enfoque

- Integración multivariable.
- Mayor robustez frente a ruido.
- Detección temprana de eventos dinámicos.
- Adaptabilidad local.
- Interpretabilidad mediante mapeo semántico de clusters.

---

### 5.5.10 Limitaciones

- Dependencia de la calidad del dataset inicial.
- Sensibilidad a la inicialización del algoritmo K-means.
- No es un modelo predictivo, sino clasificatorio.
- No sustituye sistemas certificados de monitoreo ambiental.

El sistema está orientado a monitoreo preventivo inteligente de bajo costo.

---

# 6. Clasificación y Justificación de Contaminantes

## 6.1 NH₃ — Justificación y clasificación
### 6.1.1 Caracterización físico-química

El amoníaco (NH₃) es un gas incoloro, altamente soluble en agua, con olor penetrante característico. Debido a su alta solubilidad, al entrar en contacto con la humedad de las mucosas respiratorias forma hidróxido de amonio, una sustancia alcalina capaz de generar irritación química directa sobre tejidos biológicos.

De acuerdo con el Toxicological Profile for Ammonia de la Agency for Toxic Substances and Disease Registry (ATSDR), las propiedades fisicoquímicas del NH₃, incluyendo su volatilidad y alta reactividad con el agua, determinan que la vía principal de preocupación toxicológica sea la inhalación (Capítulo 3: Chemical and Physical Information; Capítulo 2: Health Effects).

Estas características explican por qué el sistema respiratorio es el principal órgano blanco en exposiciones ambientales y ocupacionales.

### 6.1.2 Fuentes ambientales y relevancia regional

El amoníaco atmosférico proviene principalmente de actividades antropogénicas asociadas al sector agropecuario. Entre las principales fuentes se encuentran:

Excreciones animales en sistemas de producción ganadera.
Uso y volatilización de fertilizantes nitrogenados.
Descomposición de materia orgánica.
Procesos industriales específicos.

Diversos inventarios ambientales indican que una proporción significativa de las emisiones globales de NH₃ se asocia a actividades agrícolas. En el contexto de Sabana Centro, donde existen actividades agropecuarias relevantes, la selección del NH₃ como gas objetivo es coherente con las características productivas regionales.

Adicionalmente, el NH₃ participa en reacciones atmosféricas con óxidos de nitrógeno y dióxido de azufre, formando nitrato y sulfato de amonio, componentes importantes del material particulado fino secundario (PM2.5). Esto implica que el amoníaco no solo tiene efectos irritantes directos, sino que también contribuye indirectamente a la formación de partículas finas asociadas con enfermedad cardiovascular y respiratoria.

### 6.1.3 Evidencia toxicológica y efectos en salud

La información toxicológica más robusta proviene del Toxicological Profile for Ammonia (ATSDR), particularmente del Capítulo 2: Health Effects, sección 2.1 Inhalation Exposure.

El documento establece que la inhalación es la vía de exposición más relevante y describe efectos diferenciados según concentración y duración.

Mecanismo de daño

Según el Capítulo 2.3 Mechanisms of Action del ATSDR, el NH₃ ejerce su toxicidad principalmente por:

Alta solubilidad en agua y rápida disolución en las superficies húmedas del tracto respiratorio.
Formación de hidróxido de amonio, que produce efecto cáustico local.
Daño epitelial e inflamación de mucosas respiratorias.

El daño es predominantemente irritativo y local, aunque exposiciones intensas pueden desencadenar alteraciones respiratorias severas.

Efectos por concentración

El Capítulo 2.1 del ATSDR describe rangos aproximados de efectos en humanos:

Concentraciones bajas, en el rango aproximado de 5 a 25 ppm, pueden producir irritación leve de ojos y vías respiratorias superiores.

Alrededor de 50 ppm se observan síntomas más evidentes, como tos, sensación de ardor y molestias respiratorias.

Exposiciones en el rango de 100 ppm pueden generar broncoespasmo, inflamación significativa y dificultad respiratoria.

Concentraciones superiores a 300 ppm se consideran inmediatamente peligrosas para la vida o la salud (IDLH), debido al riesgo de daño pulmonar severo.

Exposiciones extremadamente elevadas pueden producir edema pulmonar y compromiso respiratorio grave.

El ATSDR también distingue entre exposición aguda y crónica. Las exposiciones agudas producen irritación inmediata que puede ser reversible si cesa la exposición. Sin embargo, exposiciones repetidas o prolongadas pueden inducir inflamación persistente y alteraciones funcionales del sistema respiratorio.

Esta diferenciación respalda la necesidad de monitoreo continuo y registro temporal de concentraciones ambientales.

### 6.1.4 Clasificación por niveles de riesgo

La clasificación adoptada en este proyecto toma como referencia valores regulatorios y técnicos de organismos internacionales como OSHA y NIOSH, complementados con la información toxicológica del ATSDR (Capítulo 8: Regulations and Advisories).

Entre los valores de referencia más relevantes se encuentran:

OSHA Permissible Exposure Limit (PEL): 50 ppm como promedio ponderado en 8 horas.

NIOSH Recommended Exposure Limit (REL): 25 ppm como promedio ponderado en 8 horas.

NIOSH Immediately Dangerous to Life or Health (IDLH): 300 ppm.

Con base en esta información y considerando que el prototipo está orientado a monitoreo ambiental y no a certificación ocupacional, se establece la siguiente clasificación operativa:

Nivel Aceptable: Concentraciones por debajo de 25 ppm.
Nivel de Precaución: Entre 25 y 50 ppm.
Nivel Alto: Entre 50 y 300 ppm.
Nivel Crítico: Igual o superior a 300 ppm.

Esta clasificación permite traducir datos crudos del sensor en estados comprensibles para el usuario y activar alertas locales cuando el riesgo potencial se incrementa.

### 6.1.5 Implicaciones para el diseño del sistema de alerta

La evidencia toxicológica indica que los efectos del NH₃ pueden manifestarse rápidamente tras la exposición. Por lo tanto, el sistema implementa:

Lectura continua mediante el MQ-135.
Filtrado por promedio móvil para reducir ruido.
Clasificación automática por rangos.
Activación inmediata de alerta sonora y visual ante niveles Alto o Crítico.

El diseño privilegia la detección temprana de incrementos significativos, considerando que el riesgo no depende únicamente de exposiciones extremas, sino también de concentraciones intermedias sostenidas.

## 6.2 PM10 / PM2.5 / PM1 — Marco teórico y clasificación
### 6.2.1 Caracterización física y comportamiento biológico de las fracciones de material particulado

El material particulado (PM) corresponde a una mezcla heterogénea de partículas sólidas y líquidas suspendidas en el aire, cuya peligrosidad depende en gran medida de su diámetro aerodinámico. En términos regulatorios y epidemiológicos se distinguen tres fracciones relevantes:

PM10: partículas con diámetro aerodinámico menor o igual a 10 micrómetros.
PM2.5: partículas con diámetro aerodinámico menor o igual a 2.5 micrómetros.
PM1: partículas con diámetro aerodinámico menor o igual a 1 micrómetro, que incluyen fracción ultrafina.

La relevancia sanitaria de estas fracciones se relaciona con su capacidad de penetración en el sistema respiratorio. Las partículas PM10 pueden depositarse en vías respiratorias superiores y bronquios principales, generando irritación e inflamación local. Las PM2.5 alcanzan la región alveolar profunda, donde pueden atravesar la barrera alveolo capilar. Las PM1 y partículas ultrafinas, debido a su tamaño submicrométrico, tienen mayor probabilidad de interactuar a nivel celular, inducir estrés oxidativo y, potencialmente, facilitar la translocación de componentes hacia el torrente sanguíneo.

La composición química del PM es variable e incluye metales de transición, compuestos orgánicos, hidrocarburos aromáticos policíclicos y otros componentes capaces de generar especies reactivas de oxígeno. Esta combinación de tamaño reducido y composición química reactiva explica su capacidad para inducir procesos inflamatorios sistémicos y alteraciones cardiovasculares.

### 6.2.2 Evidencia epidemiológica del impacto del PM en mortalidad y enfermedad cardiovascular

La asociación entre exposición crónica a PM2.5 y mortalidad ha sido documentada en estudios de cohorte de gran escala. Pope et al. (2002) analizaron aproximadamente 500 000 adultos durante más de 16 años en el estudio Cancer Prevention Study II. Tras ajustar por variables individuales como edad, sexo, tabaquismo, índice de masa corporal y nivel educativo, los autores encontraron que un incremento de 10 microgramos por metro cúbico en la concentración promedio de PM2.5 se asoció con:

* Incremento aproximado del 4 por ciento en mortalidad total.
* Incremento aproximado del 6 por ciento en mortalidad cardiopulmonar.
* Incremento aproximado del 8 por ciento en mortalidad por cáncer de pulmón.

Estos resultados fueron estadísticamente significativos y consistentes, lo que sugiere una relación dosis respuesta entre exposición crónica a partículas finas y aumento en el riesgo de muerte.

Por su parte, la American Heart Association, en su declaración científica actualizada sobre material particulado y enfermedad cardiovascular (Brook et al., 2010), concluye que la evidencia disponible es consistente con una relación causal entre exposición a PM2.5 y morbilidad y mortalidad cardiovascular. Esta conclusión se basa en la convergencia de estudios epidemiológicos, experimentales y mecanísticos.

La evidencia indica que la exposición de corto plazo, incluso de horas a semanas, puede desencadenar eventos cardiovasculares agudos como infarto agudo de miocardio, insuficiencia cardíaca, arritmias y accidente cerebrovascular. La exposición de largo plazo, medida en años, incrementa el riesgo de mortalidad cardiovascular en mayor magnitud y puede reducir la expectativa de vida en poblaciones altamente expuestas.

En conjunto, estos hallazgos muestran que el impacto del PM no es marginal ni limitado a síntomas respiratorios leves, sino que se asocia con desenlaces clínicos graves y aumento medible en la mortalidad poblacional.

### 6.2.3 Mecanismos fisiopatológicos asociados a la exposición a material particulado

La plausibilidad biológica de la asociación entre PM y enfermedad cardiovascular ha sido ampliamente documentada. Según Brook et al. (2010), la exposición a PM activa múltiples vías fisiopatológicas que pueden actuar de forma aguda y crónica.

Uno de los mecanismos principales es el estrés oxidativo pulmonar. Las partículas inhaladas pueden generar especies reactivas de oxígeno directamente por su química superficial o indirectamente mediante activación de sistemas celulares como NADPH oxidasa. Este estrés oxidativo induce inflamación local y liberación de citocinas proinflamatorias.

La inflamación pulmonar puede propagarse sistémicamente, elevando niveles circulantes de mediadores inflamatorios como interleucina 6. Esto favorece un estado proinflamatorio crónico que contribuye a la progresión de aterosclerosis.

Adicionalmente, se ha documentado disfunción endotelial. La exposición a PM se asocia con reducción en la biodisponibilidad de óxido nítrico, deterioro de la vasodilatación dependiente del endotelio y aumento del tono vasoconstrictor. Estas alteraciones favorecen hipertensión, reducción del flujo coronario y vulnerabilidad vascular.

Otro mecanismo relevante es la activación plaquetaria y aumento del estado procoagulante. La inflamación sistémica y el estrés oxidativo pueden incrementar la agregación plaquetaria y la formación de trombos. En individuos con placas ateroscleróticas inestables, esto puede desencadenar eventos isquémicos agudos.

La evidencia experimental en modelos animales también ha mostrado que la exposición repetida a partículas finas y ultrafinas puede acelerar la formación de placas ateroscleróticas y alterar la función vascular, incluso sin necesidad de translocación masiva de partículas hacia el tejido cardiovascular.

Estos mecanismos explican cómo el PM puede actuar tanto como factor que acelera procesos crónicos como la aterosclerosis, como desencadenante de eventos agudos en individuos susceptibles.

### 6.2.4 Implicaciones para el diseño de sistemas de monitoreo

La evidencia epidemiológica y mecanística descrita sustenta la necesidad de sistemas de monitoreo ambiental capaces de:

Registrar concentraciones en tiempo real para identificar picos agudos asociados a riesgo inmediato.
Generar históricos de datos que permitan analizar exposición acumulada y tendencias temporales.
Clasificar niveles de riesgo con base en umbrales internacionales para facilitar interpretación operativa.

Aunque en esta fase del proyecto no se implementa medición directa de PM2.5, PM10 o PM1, el marco teórico presentado fundamenta la relevancia de integrar sensores específicos de partículas en futuras versiones del sistema. La inclusión de estas fracciones permitiría ampliar el alcance del prototipo hacia la evaluación integral de calidad del aire y su potencial impacto en salud pública.

---

# 7. Modelado UML

El modelado UML permite describir formalmente la estructura y el comportamiento del sistema IoT desarrollado. En esta sección se presentan los principales diagramas utilizados para representar las interacciones externas, la arquitectura lógica interna y el flujo dinámico de operación del sistema.

Los diagramas aquí presentados son coherentes con la arquitectura definida en el diagrama de bloques y con el desarrollo modular descrito en la sección 5.

---

## 7.1 Diagrama de Casos de Uso

El diagrama de casos de uso representa las interacciones entre los actores externos y el sistema.

Actores identificados:

- **Usuario:** Persona que consulta las mediciones ambientales y recibe alertas.
- **Técnico:** Responsable de configuración, ajustes de umbrales y validación experimental.

![Diagrama de Casos de Uso](https://github.com/juanitapasu/Challenge-1--Internet-De-Las-Cosas-Informe/blob/main/mpnitoreo_de_aire.png?raw=true)

### Descripción

- El usuario puede visualizar en tiempo real las mediciones ambientales en la pantalla LCD.
- El usuario recibe alertas sonoras cuando el sistema detecta niveles altos o críticos.
- El técnico puede configurar los umbrales de clasificación.
- El técnico puede iniciar pruebas controladas para validar el funcionamiento del prototipo.

Este diagrama evidencia que el sistema opera de manera autónoma, pero permite interacción técnica para calibración y validación.

---

## 7.2 Diagrama de Componentes

El diagrama de componentes representa la estructura lógica interna del sistema y la relación entre sus módulos de software y hardware.

Este modelo muestra:

- Sensores (MQ-135 y BME280).
- ESP32 como unidad central de procesamiento.
- Módulos internos: adquisición, preprocesamiento, clasificación y gestión de actuadores.
- Actuadores: LCD y buzzer.

![Diagrama de Componentes](https://github.com/juanitapasu/Challenge-1--Internet-De-Las-Cosas-Informe/blob/main/monitoreo_calidad_aire.png?raw=true)

### Descripción

El sistema está estructurado en módulos desacoplados:

1. **Adquisición de datos:** Captura señales del MQ-135 (ADC) y BME280 (I2C).
2. **Preprocesamiento:** Aplica filtrado y normalización para estabilizar lecturas.
3. **Clasificación inteligente:** Ejecuta el modelo K-means y el sistema de votación ponderada.
4. **Gestión de actuadores:** Controla la actualización de la LCD y la activación del buzzer.

Esta arquitectura modular facilita el mantenimiento, la escalabilidad y la validación independiente de cada componente.

---

## 7.3 Diagrama de Secuencia

El diagrama de secuencia describe el comportamiento dinámico del sistema ante un evento de variación en la concentración de contaminantes.

Escenario representado: detección de incremento significativo de NH₃.

![Diagrama de Secuencia](https://github.com/juanitapasu/Challenge-1--Internet-De-Las-Cosas-Informe/blob/main/diagrama_secuencia.png?raw=true)

### Descripción del flujo

1. El sensor MQ-135 detecta una variación en la concentración de gas.
2. El ESP32 realiza la lectura analógica.
3. Se ejecuta el filtrado y normalización de la señal.
4. Se calcula la clasificación mediante el modelo implementado.
5. Se determina el estado ambiental.
6. Se actualiza la pantalla LCD.
7. Si el nivel es Alto o Crítico, se activa el buzzer como alerta sonora.

Este diagrama permite visualizar la lógica temporal del sistema y la interacción entre sensores, procesamiento y actuadores.

---

## 7.4 Coherencia del Modelado UML

Los diagramas UML presentados son consistentes con:

- El diagrama de bloques del sistema.
- La arquitectura modular definida en el desarrollo del software.
- La restricción de operación sin redes externas.
- El procesamiento completamente local en el ESP32.

El modelado UML fortalece la documentación técnica del proyecto al proporcionar una representación estructural y comportamental formal del sistema desarrollado.

# 8. Bibliografía

[1] C. A. Pope III, R. T. Burnett, M. J. Thun, E. E. Calle, D. Krewski, K. Ito y G. D. Thurston, “Lung cancer, cardiopulmonary mortality, and long-term exposure to fine particulate air pollution,” Journal of the American Medical Association, vol. 287, no. 9, pp. 1132–1141, 2002.

[2] R. D. Brook et al., “Particulate Matter Air Pollution and Cardiovascular Disease: An Update to the Scientific Statement From the American Heart Association,” Circulation, vol. 121, pp. 2331–2378, 2010.

[3] World Health Organization, WHO Global Air Quality Guidelines: Particulate Matter (PM2.5 and PM10), Ozone, Nitrogen Dioxide, Sulfur Dioxide and Carbon Monoxide, Geneva: WHO, 2021.

[4] Agency for Toxic Substances and Disease Registry (ATSDR), Toxicological Profile for Ammonia, U.S. Department of Health and Human Services. Capítulo 2: Health Effects; Capítulo 2.3: Mechanisms of Action; Capítulo 3: Chemical and Physical Information; Capítulo 8: Regulations and Advisories.

[5] Occupational Safety and Health Administration (OSHA), Permissible Exposure Limits for Ammonia, Code of Federal Regulations.

[6] National Institute for Occupational Safety and Health (NIOSH), Immediately Dangerous to Life or Health Concentrations (IDLH) for Ammonia.

[7] A. Elgendi et al., “DigitalExposome Dataset: Multivariate Environmental Exposure Data Including Particulate Matter and Atmospheric Conditions,” Mendeley Data, vol. 1, 2025. DOI: 10.17632/mbwxy48223.1. Available: https://data.mendeley.com/datasets/mbwxy48223/1. Accessed: Mar. 2026.


# 9. Declaración de Uso de Inteligencia Artificial

## 9.1 Herramientas de IA Utilizadas

Durante el desarrollo del proyecto se emplearon herramientas de Inteligencia Artificial generativa como apoyo en actividades de documentación, estructuración conceptual y revisión técnica.

Herramienta principal utilizada:

- ChatGPT (modelo de lenguaje generativo basado en arquitectura Transformer).

La herramienta fue utilizada como apoyo académico y no como sustituto del análisis ingenieril ni del desarrollo experimental.

---

## 9.2 Propósito del Uso de IA

La IA fue empleada específicamente para:

- Apoyo en redacción técnica y mejora de coherencia documental.
- Estructuración formal de secciones del informe en formato Markdown.
- Generación de borradores iniciales de diagramas UML (descripción textual).
- Revisión de consistencia entre secciones (alcance, arquitectura, requerimientos).
- Sugerencias de mejora en claridad conceptual y estructura académica.

No se utilizó IA para:

- Generar datos experimentales.
- Fabricar resultados.
- Sustituir validación empírica.
- Automatizar el entrenamiento del modelo implementado en el sistema.

---

## 9.3 Ejemplos de Prompts Utilizados

Algunos ejemplos representativos de instrucciones dadas a la herramienta fueron:

- “Redacta la sección de alcance y restricciones corrigiendo inconsistencias.”
- “Crea un prompt para generar un diagrama UML de secuencia formal.”
- “Revisa este diagrama y señala errores UML.”

Los prompts fueron específicos, técnicos y orientados a mejorar la calidad estructural del documento.

---
## 9.4 links de los chats

- Revisión de la wiki: https://chatgpt.com/share/e/69a4a59e-c860-800e-ab1d-667a6d107525
- Creación de Imágenes: https://chatgpt.com/share/e/69a4a5be-1a30-800e-b5fd-ae311af6d521
- Creación de Imágenes: https://chatgpt.com/share/e/69a4a5be-1a30-800e-b5fd-ae311af6d521

---

## 9.5 Validación de la Información Generada

Toda la información producida mediante IA fue sometida a un proceso de validación que incluyó:

1. Revisión manual por los integrantes del equipo.
2. Verificación contra fuentes académicas citadas en la bibliografía.
3. Contraste con documentación oficial de:
   - OMS
   - OSHA
   - NIOSH
   - ATSDR
4. Validación experimental directa en el prototipo físico.
5. Ajustes y correcciones posteriores a cada sugerencia generada por IA.

En ningún caso se incorporó contenido sin revisión crítica previa.

---

## 9.6 Consideraciones Éticas y Académicas

El uso de IA se realizó bajo principios de:

- Transparencia.
- Responsabilidad académica.
- Validación independiente.
- No sustitución del razonamiento ingenieril propio.

El diseño del sistema, la implementación del código, la integración de hardware y la validación experimental fueron desarrollados directamente por el equipo.

La IA fue utilizada exclusivamente como herramienta de apoyo para mejorar la calidad estructural y comunicativa del documento.
