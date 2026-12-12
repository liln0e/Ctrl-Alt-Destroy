# Diseño electrónico del robot

En esta carpeta se incluye la documentación electrónica necesaria para el desarrollo del robot BattleBot del equipo **Ctrl+Alt+Destroy**.

## Contenido

Los siguientes archivos corresponden al diseño electrónico realizado en **KiCad**:

- `sumo_robot.kicad_sch` → Esquemático electrónico del circuito.
- `sumo_robot.kicad_pcb` → Diseño de la PCB del robot.
- `sumo_robot.kicad_pro` → Archivo del proyecto de KiCad.

## Diseño electrónico

La PCB ha sido diseñada para integrar los componentes electrónicos necesarios para el funcionamiento del robot, incluyendo:

- Alimentación del sistema.
- Integración del microcontrolador ESP32.
- Conexiones para sensores.
- Control de actuadores y elementos electrónicos del robot.

El diseño electrónico se ha realizado utilizando **KiCad**, permitiendo la organización de conexiones, distribución de componentes y fabricación de una PCB personalizada.

Las imágenes del diseño de la PCB y de la placa fabricada pueden consultarse en la documentación web del proyecto.

## Conexiones de la ESP32

Pines usados por el código final (`software/sumo_robot_final.ino`):

| Pin (GPIO) | Función |
|------------|---------|
| 22 | TRIG del sensor ultrasónico frontal (HC-SR04) |
| 21 | ECHO del sensor ultrasónico frontal |
| 32 | TRIG del sensor ultrasónico izquierdo |
| 33 | ECHO del sensor ultrasónico izquierdo |
| 25 | TRIG del sensor ultrasónico derecho |
| 26 | ECHO del sensor ultrasónico derecho |
| 34 | Sensor de línea (entrada digital) |
| 15 | STBY del driver de motores TB6612FNG |
| 5 | PWMA: velocidad del motor A |
| 0 | AIN1: sentido del motor A |
| 2 | AIN2: sentido del motor A |
| 17 | PWMB: velocidad del motor B |
| 4 | BIN1: sentido del motor B |
| 16 | BIN2: sentido del motor B |

Durante las pruebas se modificó la conexión del sensor encargado de detectar el suelo, conectándolo al pin **GPIO 34** de la **ESP32**, debido a problemas de detección.

**Responsable principal:** Carmen Sestelo Arias.