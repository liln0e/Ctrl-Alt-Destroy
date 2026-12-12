---
layout: page
title: Costes y materiales
---

## Costes del proyecto

A continuación se muestra el desglose aproximado de materiales empleados para la construcción del robot del equipo **Ctrl+Alt+Destroy**.

La mayor parte de los componentes fueron adquiridos mediante **AliExpress** y **Amazon**, priorizando opciones económicas y con entrega antes de mayo.

### Desglose de materiales

| Componente | Cantidad | Precio (€) | Comentarios |
|------------|-----------|-------------|--------------|
| **ESP32 DevKitC** | 1 | 4,19 | Microcontrolador principal |
| **Motores TT 130 DC** | 2 | 2,44 | Sistema de tracción |
| **Ruedas 65×27 mm** | 2 | 3,38 | 1,69 € por unidad |
| **Rueda loca / apoyo** | 1 | 1,65 | Estabilidad del robot |
| **Interruptor ON/OFF** | 1 | 0,98 | Encendido del sistema |
| **Sensores TCRT5000 IR** | 4 | 2,00 | Sensores de detección |
| **Sensor ultrasónico HC-SR04** | 1 | 5,09 | Sensor de distancia |
| **Conector PCB 3 pines** | 1 | 1,79 | Conexión electrónica |
| **Conector PCB 2 pines** | 1 | 1,59 | Conexión electrónica |
| **Resistencias 2K (pack)** | 1 | 2,17 | Componentes electrónicos |
| **Resistencias 1K (pack)** | 1 | 2,23 | Componentes electrónicos |
| **Batería LiPo 2S 7.4V 2200mAh** | 1 | 28,99 | Alimentación principal |
| **Componentes comprados a compañera** | Varios | 5,00 | Material reutilizado adquirido a una compañera |
| **Tornillería y fijaciones** | Varios | 5,00 | Tornillos y montaje |
| **Fabricación PCB + envío** | 1 | 20,00 | Producción de la PCB y costes de envío |
| **Chasis impreso en 3D** | 1 | 0,00 | Impreso gratuitamente en la universidad |

**Nota:** la tabla recoge el material comprado, que no coincide del todo con el diseño final del esquemático de KiCad (`electronica/sumo_robot.kicad_sch`) y del código (`software/sumo_robot_final.ino`):

- El diseño usa **3 sensores ultrasónicos HC-SR04** (frontal, izquierdo y derecho); en la tabla figura 1.
- El código lee **un único sensor de línea**, en el pin GPIO 34; en la tabla figuran 4 sensores TCRT5000.
- El esquemático tiene **3 conectores de 2 pines** y **1 de 3 pines**; en la tabla figura 1 de cada tipo.
- No aparecen en la tabla el **driver de motores TB6612FNG** (módulo SparkFun ROB-14450), el **regulador LM7805** ni los **condensadores** (2 de 0,22 µF y 1 de 0,1 µF) del esquemático.

No consta de dónde salieron estos componentes (por ejemplo, si formaban parte del material comprado a la compañera), así que el coste total no los desglosa.

### Coste total aproximado

**Coste estimado total del proyecto:** **86,50 €**

#### Reparto aproximado entre integrantes

El coste total del material se divide entre los **3 integrantes del equipo**:

**Coste aproximado por persona:** **28,83 €**

> El precio final puede variar ligeramente debido a gastos de envío o posibles costes adicionales de importación.

### Notas

- Parte de los materiales fueron comprados mediante **AliExpress** para reducir costes y asegurar la llegada antes de mayo.
- Algunos componentes electrónicos fueron comprados a una compañera del grado por un coste reducido de **5 €**, permitiendo ahorrar dinero respecto a una compra individual.
- El **chasis del robot ha sido impreso gratuitamente en la universidad**, reduciendo considerablemente el coste de fabricación.
- La **PCB fue diseñada por el equipo y enviada a fabricar externamente**, incluyendo costes de transporte.
- Existe la posibilidad de costes extra de **aduanas/importación**, aunque no se incluyen en el cálculo final por no ser seguros.
