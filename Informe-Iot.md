

# Sistema IoT de Bajo Costo para Monitoreo de Calidad del Aire en la Región Sabana Centro

## Universidad de La Sabana  
Facultad de Ingeniería  
Programa de Ingeniería Informática  
Curso: Internet de las Cosas (IoT)  
Semestre: 2026-1  

### Integrantes

- Juanita Parra Suárez  0000325708
- Daniel Felipe Pallares Klein  0000322826
- Juan Sebastián Ulloa Mejía  0000271579

Docente: Juan Manuel Aranda López King 
Fecha: Marzo 2026  

---

# Resumen Ejecutivo

La contaminación atmosférica representa una de las principales amenazas para la salud pública a nivel mundial. En la región Sabana Centro (Cundinamarca), la actividad agropecuaria, industrial y el crecimiento urbano han incrementado la presencia de contaminantes como el material particulado (PM10, PM2.5) y gases como el amoníaco (NH₃), los cuales afectan directamente el sistema respiratorio y cardiovascular de la población.

El presente proyecto desarrolla un prototipo funcional de un sistema IoT de bajo costo para el monitoreo ambiental in situ, utilizando un microcontrolador ESP32, un sensor MQ-135 para detección de gases (enfocado en NH₃), un sensor BME280 para variables meteorológicas (temperatura, humedad y presión), una pantalla LCD para visualización en tiempo real y un sistema de alerta sonora.

El sistema permite clasificar los niveles de contaminación según estándares internacionales (OMS y OSHA) y generar alertas tempranas cuando se superan umbrales críticos. La solución propuesta cumple con las restricciones técnicas del reto académico, al operar de manera autónoma sin redes externas de comunicación.

Este trabajo integra principios de diseño ingenieril, análisis ambiental y desarrollo de sistemas embebidos, contribuyendo a la vigilancia comunitaria de la calidad del aire y promoviendo la prevención de riesgos para la salud pública.

---

# Abstract

Air pollution represents one of the most significant global public health challenges. In the Sabana Centro region (Cundinamarca, Colombia), agricultural and industrial activities contribute to increased concentrations of particulate matter (PM10, PM2.5) and harmful gases such as ammonia (NH₃), directly impacting respiratory and cardiovascular health.

This project presents the design and implementation of a low-cost IoT-based prototype for in situ environmental monitoring. The system is built using an ESP32 microcontroller, an MQ-135 gas sensor (focused on NH₃ detection), a BME280 sensor for meteorological variables (temperature, humidity, and pressure), an LCD display for real-time visualization, and a local alarm mechanism.

The system classifies pollution levels according to international standards (WHO and OSHA) and generates early warnings when critical thresholds are exceeded. The solution complies with the technical constraints of the academic challenge by operating autonomously without external communication networks.

This work integrates engineering design principles, environmental analysis, and embedded system development to support community-level air quality monitoring and risk prevention.

---

# 1. Introducción

## 1.1 Contexto del Problema

La contaminación del aire es una problemática ambiental crítica que impacta directamente la salud pública y la calidad de vida de las comunidades. En Colombia, se estima que miles de muertes anuales están asociadas a enfermedades respiratorias y cardiovasculares derivadas de la exposición prolongada a contaminantes atmosféricos.

En la región Sabana Centro, factores como:

- Actividad agrícola intensiva
- Uso de fertilizantes nitrogenados
- Emisiones industriales
- Tráfico vehicular
- Procesos de combustión

contribuyen al incremento de material particulado (PM10, PM2.5) y gases como el amoníaco (NH₃).

El monitoreo oficial suele concentrarse en estaciones fijas de medición, lo que dificulta la identificación de microclimas urbanos y variaciones locales en tiempo real. Esto evidencia la necesidad de soluciones tecnológicas distribuidas, accesibles y de bajo costo.

---

## 1.2 Planteamiento del Problema

¿Cómo diseñar un sistema IoT autónomo, de bajo costo, capaz de medir y clasificar en tiempo real variables ambientales críticas como NH₃, PM y condiciones meteorológicas, generando alertas tempranas in situ sin depender de redes externas de comunicación?

---

## 1.3 Objetivo General

Diseñar e implementar un prototipo funcional de sistema IoT de bajo costo para el monitoreo de calidad del aire en la región Sabana Centro, que permita clasificar niveles de contaminación y generar alertas tempranas locales.

---

## 1.4 Objetivos Específicos

- Seleccionar sensores adecuados para la medición de gases y variables ambientales.
- Implementar un sistema embebido basado en ESP32.
- Establecer umbrales de clasificación según estándares internacionales.
- Diseñar un sistema de alerta visual y sonora.
- Validar el funcionamiento del prototipo mediante pruebas experimentales.
- Documentar el proceso en formato técnico tipo Wiki.

---

## 1.5 Justificación

El desarrollo de sistemas IoT aplicados a monitoreo ambiental permite:

- Democratizar el acceso a información sobre calidad del aire.
- Generar conciencia ambiental.
- Proteger poblaciones vulnerables.
- Implementar soluciones bajo restricciones económicas reales.

Este proyecto integra conocimientos de electrónica, programación, sistemas embebidos y análisis ambiental, cumpliendo con los criterios de diseño ingenieril establecidos por la Facultad de Ingeniería de la Universidad de La Sabana.
## 4. Justificación de la medición de Amoníaco (NH₃)

### 4.1 Caracterización del gas NH₃

El amoníaco (NH₃) es un gas incoloro con un olor intenso y acre, ampliamente utilizado en entornos industriales y agrícolas. Se emplea en:

- Producción de fertilizantes
- Industria alimentaria (refrigeración y almacenamiento)
- Procesos agrícolas
- Productos de limpieza
- Fabricación de explosivos y fármacos

En condiciones de alta temperatura, puede descomponerse formando óxidos de nitrógeno (NOx), los cuales también son contaminantes atmosféricos.

Según organismos regulatorios como OSHA y ACGIH, el NH₃ es considerado un gas:

- Inflamable (difícil de encender)
- Extremadamente tóxico a altas concentraciones
- Irritante para ojos y vías respiratorias

---

### 4.2 Justificación ambiental en Sabana Centro

Se decidió monitorear NH₃ debido a:

#### 1️ Actividad agropecuaria

La región Sabana Centro presenta alta actividad agrícola, donde el uso de fertilizantes nitrogenados genera emisiones de amoníaco al ambiente.

#### 2️ Procesos industriales

Zonas industriales pueden liberar amoníaco en refrigeración y almacenamiento de alimentos.

#### 3️ Formación secundaria de material particulado

El NH₃ reacciona en la atmósfera con compuestos ácidos formando partículas finas (PM2.5), lo cual contribuye indirectamente al aumento del material particulado respirable.

Por lo tanto, aunque el prototipo no mida directamente PM2.5 en esta fase, el monitoreo de NH₃ permite identificar condiciones que favorecen su formación.

---

### 4.3 Tabla de clasificación de niveles de NH₃

A partir de los límites regulatorios internacionales (OSHA, ACGIH, IDLH) y los efectos documentados en humanos, se propone la siguiente tabla de clasificación para el sistema IoT.

> Valores expresados en ppm (partes por millón)

| Rango (ppm) | Clasificación | Nivel de Riesgo | Efectos en Salud | Acción del Sistema IoT |
|-------------|--------------|----------------|------------------|------------------------|
| 0 – 25 ppm | Aire Aceptable | Bajo | Irritación leve en ojos y tracto respiratorio | Visualización normal en LCD |
| 25 – 50 ppm | Precaución | Moderado | Límite permisible OSHA (PEL = 50 ppm TWA) | Advertencia visual (mensaje preventivo) |
| 50 – 100 ppm | Riesgo Alto | Alto | Hinchazón de párpados, vómitos, irritación severa | Activación de alerta visual y sonora |
| 100 – 500 ppm | Crítico | Muy Alto | Riesgo grave, exposición prolongada puede ser mortal | Activación inmediata de alarma sonora continua |
| > 500 ppm | Peligro Inminente | Extremo | IDLH (Inmediatamente peligroso para la vida) | Alarma máxima y señal crítica |

---

### 4.4 Justificación de la selección del NH₃ en el prototipo

La elección del amoníaco como variable principal de contaminación se fundamenta en:

#### Disponibilidad tecnológica

El sensor MQ-135 permite la detección de NH₃ en rangos bajos y es compatible con el ESP32 mediante lectura analógica.

#### Bajo costo

El MQ-135 es económicamente accesible, cumpliendo con la restricción del reto de desarrollar un sistema IoT de bajo costo.

#### Impacto en salud pública

Concentraciones superiores a 25 ppm ya generan efectos fisiológicos medibles. A partir de 50 ppm se alcanza el límite permisible de exposición laboral según OSHA.

#### Relevancia ambiental regional

En zonas agrícolas y periurbanas, el NH₃ es un contaminante frecuente y precursor de partículas finas.

#### Aplicabilidad comunitaria

El monitoreo in situ permite advertir a comunidades cercanas a zonas agrícolas o industriales sobre incrementos peligrosos.

---

### 4.5 Integración con lógica de alerta del sistema

El sistema implementa la siguiente lógica:

- Si NH₃ ≤ 25 ppm → Estado: “Aire Aceptable”
- Si 25 < NH₃ ≤ 50 ppm → Estado: “Precaución”
- Si 50 < NH₃ ≤ 100 ppm → Estado: “Alerta Alta”
- Si NH₃ > 100 ppm → Estado: “Peligro”

En niveles superiores a 50 ppm se activa buzzer.  
En niveles superiores a 100 ppm la alarma es continua.

---

### 4.6 Relación con criterios de diseño ingenieril

La selección del NH₃ cumple con:

- Restricciones económicas (sensor de bajo costo)
- Restricciones técnicas (integración simple con ESP32)
- Impacto en salud pública
- Enfoque ambiental regional
- Sistema autónomo sin red

Esto demuestra aplicación del diseño ingenieril bajo limitaciones reales, alineado con la rúbrica del Challenge.

## 6. Clasificación y Justificación del Material Particulado (PM10, PM2.5 y PM1)

### 6.1 Caracterización del Material Particulado

El material particulado (PM, Particulate Matter) es una mezcla de partículas sólidas y líquidas suspendidas en el aire. Se clasifica según su diámetro aerodinámico:

- **PM10:** partículas ≤ 10 micrómetros.
- **PM2.5:** partículas ≤ 2.5 micrómetros.
- **PM1:** partículas ≤ 1 micrómetro.

Mientras menor es el tamaño de la partícula, mayor es su capacidad de penetrar en el sistema respiratorio humano.

Según estudios de calidad del aire, PM2.5 es considerado el contaminante más peligroso debido a su capacidad de ingresar al torrente sanguíneo.

---

### 6.2 Fuentes de PM10 y PM2.5

#### Fuentes antropogénicas (humanas)

- Emisiones industriales
- Gases de escape vehiculares
- Calefacción residencial
- Combustión de combustibles fósiles
- Obras de construcción (principal fuente de PM10)
- Quema agrícola

#### Fuentes naturales

- Incendios forestales
- Erupciones volcánicas
- Tormentas de polvo
- Procesos naturales del suelo

En zonas urbanas predominan las PM2.5 por tráfico e industria.  
En zonas rurales puede haber mayor presencia de PM10 por polvo agrícola.

---

## 6.3 Clasificación de PM2.5 (según OMS)

La Organización Mundial de la Salud (OMS) establece:

- **Límite diario:** 25 µg/m³  
- **Límite anual:** 10 µg/m³  

A partir de estos valores se propone la siguiente clasificación para el sistema IoT:

| Rango (µg/m³) | Clasificación | Nivel de Riesgo | Efectos en Salud | Acción del Sistema |
|---------------|--------------|----------------|------------------|-------------------|
| 0 – 10 | Buena | Bajo | Sin efectos apreciables | Visualización normal |
| 10 – 25 | Moderada | Medio | Afecta población sensible | Advertencia preventiva |
| 25 – 50 | Dañina | Alto | Agravamiento de asma, problemas pulmonares | Activar alerta visual |
| 50 – 100 | Muy Dañina | Muy Alto | Riesgo cardiovascular y respiratorio | Activar buzzer intermitente |
| > 100 | Peligrosa | Crítico | Alto riesgo para toda la población | Alarma sonora continua |

---

## 6.4 Clasificación de PM10 (según OMS)

La OMS establece:

- **Límite diario:** 50 µg/m³  
- **Límite anual:** 20 µg/m³  

| Rango (µg/m³) | Clasificación | Nivel de Riesgo | Efectos en Salud | Acción del Sistema |
|---------------|--------------|----------------|------------------|-------------------|
| 0 – 20 | Buena | Bajo | Sin efectos relevantes | Visualización normal |
| 20 – 50 | Moderada | Medio | Irritación leve | Advertencia visual |
| 50 – 100 | Dañina | Alto | Tos, sibilancias, problemas respiratorios | Activar alerta |
| 100 – 200 | Muy Dañina | Muy Alto | Riesgo cardiovascular | Activar buzzer |
| > 200 | Crítica | Extremo | Riesgo severo para la salud | Alarma continua |

> Nota: En muchos países las alertas oficiales solo se emiten cuando PM10 supera 200 µg/m³, lo cual puede generar falsa sensación de seguridad.

---

## 6.5 Clasificación Propuesta para PM1

Aunque la OMS no establece un estándar específico para PM1, se propone una clasificación proporcional debido a su alta capacidad de penetración pulmonar.

| Rango (µg/m³) | Clasificación | Nivel de Riesgo | Acción del Sistema |
|---------------|--------------|----------------|-------------------|
| 0 – 10 | Buena | Bajo | Visualización normal |
| 10 – 25 | Moderada | Medio | Advertencia preventiva |
| 25 – 50 | Alta | Alto | Activar alerta |
| > 50 | Crítica | Muy Alto | Alarma sonora |

---

## 6.6 Impacto en Salud Pública

### PM2.5 (más peligrosa)

- Penetra hasta los alveolos pulmonares
- Puede ingresar al torrente sanguíneo
- Aumenta riesgo de:
  - Cáncer pulmonar
  - Arritmias
  - Aterosclerosis
  - Bajo peso al nacer

### PM10

- Afecta principalmente vías respiratorias superiores
- Provoca:
  - Tos
  - Irritación
  - Empeoramiento del asma
  - Mayor riesgo de infartos y ACV

### PM1

- Penetración profunda
- Potencial impacto sistémico
- Riesgo elevado a largo plazo

---

## 6.7 Integración con el Sistema IoT

El sistema implementa umbrales de activación:

- Nivel "Buena" → Solo visualización en LCD
- Nivel "Moderada" → Advertencia preventiva
- Nivel "Dañina" → Activación de alerta visual
- Nivel "Muy Dañina / Crítica" → Activación de buzzer continuo

La combinación de:

- PM elevado
- NH₃ elevado
- Alta humedad

incrementa el nivel de alerta mediante lógica de fusión ambiental.

---

## 6.8 Justificación de Monitoreo en el Proyecto

La inclusión de clasificación para PM10, PM2.5 y PM1:

- Está alineada con estándares OMS.
- Responde a problemática real de salud pública.
- Permite generar alertas tempranas comunitarias.
- Cumple con el criterio de diseño ingenieril bajo restricciones.

El monitoreo del material particulado es esencial para evaluar la calidad del aire y proteger a poblaciones vulnerables.

### Referencias

Detectores de gas de amoníaco NH3 | Industrial Scientific. (n.d.). https://www.indsci.com/es/industrial-scientific-typos-de-gases-amon%C3%ADaco-nh3

Revista. (2008, September 1). ¿Qué son las PM2,5 y cómo afectan a nuestra salud? Ecologistas En Acción. https://www.ecologistasenaccion.org/17842/que-son-las-pm25-y-como-afectan-a-nuestra-salud/

Directrices mundiales de la OMS sobre la calidad del aire. (n.d.). https://www.who.int/es/news-room/questions-and-answers/item/who-global-air-quality-guidelines
