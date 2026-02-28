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

## 3.2 Fuera de alcance 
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

## 4.1 Diagrama de bloques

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
```

# 8. Bibliografía

[1] C. A. Pope III, R. T. Burnett, M. J. Thun, E. E. Calle, D. Krewski, K. Ito y G. D. Thurston, “Lung cancer, cardiopulmonary mortality, and long-term exposure to fine particulate air pollution,” Journal of the American Medical Association, vol. 287, no. 9, pp. 1132–1141, 2002.

[2] R. D. Brook et al., “Particulate Matter Air Pollution and Cardiovascular Disease: An Update to the Scientific Statement From the American Heart Association,” Circulation, vol. 121, pp. 2331–2378, 2010.

[3] World Health Organization, WHO Global Air Quality Guidelines: Particulate Matter (PM2.5 and PM10), Ozone, Nitrogen Dioxide, Sulfur Dioxide and Carbon Monoxide, Geneva: WHO, 2021.