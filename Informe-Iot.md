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

Este proyecto presenta un prototipo IoT **autónomo** y **de bajo costo** para monitoreo **in situ**, basado en un **ESP32** y sensores ambientales. El sistema integra: (i) **MQ-135** para gases (en esta fase se analiza principalmente **NH₃** como gas objetivo), (ii) **BME280** para variables meteorológicas (temperatura, humedad y presión), (iii) **LCD** para visualización local en tiempo real, (iv) almacenamiento local en **microSD**, y (v) mecanismo de alerta local (buzzer/indicador).

La solución clasifica el riesgo según umbrales de referencia (OMS/OSHA) y genera alertas tempranas localmente, cumpliendo con la restricción del reto: **sin redes externas de comunicación**.

---

# 2. Introducción

## 2.1 Contexto del problema
La calidad del aire se ve afectada por fuentes antropogénicas (industria, transporte, combustión, construcción, agricultura) y naturales (incendios forestales, tormentas de polvo). Las partículas finas (PM2.5) y gases irritantes pueden ingresar al sistema respiratorio y generar efectos adversos, especialmente en población vulnerable.

## 2.2 Planteamiento del problema
¿Cómo diseñar un sistema IoT autónomo y de bajo costo capaz de medir variables ambientales relevantes, clasificar niveles de riesgo y emitir alertas tempranas **in situ** sin depender de redes externas?

## 2.3 Objetivos
### Objetivo general
Diseñar e implementar un prototipo IoT de bajo costo para monitoreo de calidad del aire en Sabana Centro con clasificación de riesgo y alertas in situ.

### Objetivos específicos
- Integrar sensores MQ-135 y BME280 con ESP32.
- Implementar visualización local (LCD) y registro local (microSD).
- Definir umbrales de clasificación para NH₃ y marco de referencia para PM.
- Validar el funcionamiento mediante pruebas controladas y repetibles.
- Documentar el diseño y validación en formato Wiki.

---

# 3. Alcance y Restricciones

## 3.1 Alcance (incluye)
- Medición in situ de:
  - NH₃ (aproximación mediante MQ-135)
  - Temperatura, humedad y presión (BME280)
- Clasificación de riesgo para NH₃ por rangos.
- Visualización local en LCD.
- Registro local en microSD (timestamp + variables).
- Alerta local (buzzer/indicador) ante niveles críticos.
- Operación autónoma sin conectividad externa.

## 3.2 Fuera de alcance (no incluye en esta fase)
- Medición directa de PM2.5/PM10/PM1 (requiere sensor dedicado de partículas).
- Reporte a nube / app móvil / panel web en tiempo real.
- Certificación metrológica o cumplimiento regulatorio oficial.

## 3.3 Requerimientos funcionales (RF)
- RF-01: Leer MQ-135 y estimar concentración relativa/ppm de NH₃.
- RF-02: Leer BME280 (T, HR, P) y actualizar en pantalla.
- RF-03: Clasificar estado del aire según umbrales configurables.
- RF-04: Activar alerta local ante estado “Alto/Crítico”.
- RF-05: Guardar mediciones en microSD con formato CSV.

## 3.4 Requerimientos no funcionales (RNF)
- RNF-01: Bajo costo y fácil replicación (componentes comerciales).
- RNF-02: Robustez ante variaciones de alimentación (regulación LM2596).
- RNF-03: Lecturas estables (filtrado por promedio móvil).
- RNF-04: Latencia de actualización ≤ 2 s (LCD/alarma).

## 3.5 Restricciones de diseño
- Técnicas: ESP32 como MCU, sin Raspberry Pi; sin redes externas.
- Económicas: sensores y módulos de bajo costo (MQ-135, BME280, LCD).
- Regulatorias: usar umbrales como referencia (OMS/OSHA) sin afirmar certificación.
- Espacio: montaje en protoboard/caja compacta para pruebas.
- Escalabilidad: permitir añadir sensor PM dedicado en versión futura.
- Temporales: entregar prototipo funcional + documentación + validación según cronograma del curso.

---

# 4. Arquitectura del Sistema

## 4.1 Diagrama de bloques (texto)

**Alimentación**
- Fuente 5V → Botón → LM2596 (buck) → 3.3V estable

**Procesamiento**
- ESP32 (adquisición, procesamiento, clasificación, UI, logging)

**Sensores**
- MQ-135 → ADC (lectura analógica)
- BME280 → I2C (SDA/SCL)

**Actuación/Salida**
- LCD I2C (visualización)
- Buzzer/indicador (alarma local)

**Persistencia**
- MicroSD → SPI (MISO/MOSI/SCK/CS)

## 4.2 Interfaces de comunicación
- I2C: BME280 y LCD (bus compartido)
- SPI: microSD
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
- M6 — Logging: escritura CSV a SD (timestamp, NH₃, T, HR, P, estado)
- M7 — Alarmas: buzzer según estado

## 5.2 Criterios de diseño adoptados
- Separación por responsabilidades (módulos desacoplados).
- Umbrales parametrizables (fácil ajuste en pruebas).
- Filtrado simple para estabilidad (promedio móvil N=5 o N=10).
- Registro local para trazabilidad y validación.

## 5.3 Estándares/prácticas aplicadas
- Buenas prácticas de sistemas embebidos: estabilidad de alimentación, desacople, registro de datos, pruebas repetibles.
- Referencia de umbrales: OMS (PM) y OSHA/ACGIH/IDLH (NH₃) como guía.

---

# 6. Clasificación y Justificación de Contaminantes

## 6.1 NH₃ — Justificación y clasificación
(Usar la sección que ya construiste: caracterización, causas, tabla, lógica de alerta)

## 6.2 PM10 / PM2.5 / PM1 — Marco teórico y clasificación
**Nota importante:** En esta fase se presenta la clasificación como marco de referencia para diseño y trabajo futuro. La medición directa de PM requiere sensor específico.

(Usar la sección que ya construiste de PM: fuentes, riesgos, tablas y cómo se integrará cuando haya sensor PM.)

---

# 7. UML

## 7.1 Casos de uso (UML)
```mermaid
usecaseDiagram
actor Usuario as U
actor Tecnico as T

U --> (Ver mediciones en LCD)
U --> (Recibir alerta local)

T --> (Configurar umbrales)
T --> (Iniciar prueba de validación)
T --> (Extraer archivo CSV de SD)

(Ver mediciones en LCD) ..> (Medir variables) : incluye
(Recibir alerta local) ..> (Clasificar calidad) : incluye
(Extraer archivo CSV de SD) ..> (Registrar en SD) : incluye