# Software del robot

En esta carpeta se incluye el código fuente y la documentación relacionada con el funcionamiento del robot BattleBot del equipo **Ctrl+Alt+Destroy**.

## Contenido

- `sumo_robot_final.ino` → Código principal del robot.

## Descripción

El software del robot se encarga de controlar la lógica general de funcionamiento, permitiendo la comunicación entre sensores, actuadores y componentes electrónicos del sistema.

Entre sus funciones se incluyen:

- Control del movimiento del robot.
- Lectura y gestión de sensores.
- Coordinación del comportamiento general del sistema.
- Pruebas y ajustes del funcionamiento durante el desarrollo.

El código del robot ha sido desarrollado conjuntamente entre los integrantes del equipo y se fue ajustando durante las pruebas del robot.

## Funcionamiento

El programa es una máquina de estados con estas fases:

1. **Espera inicial (`ESPERANDO`):** al arrancar, el driver de motores queda desactivado (pin `STBY` a nivel bajo) y los motores parados durante **5 segundos**. Después se activa el driver y empieza el combate.
2. **Búsqueda (`BUSCANDO`):** el robot gira sobre sí mismo (velocidad 90 de 255), hacia el lado del último giro, hasta que alguno de los **tres sensores ultrasónicos** (frontal, izquierdo y derecho) detecta algo a menos de **80 cm**.
3. **Ataque (`ATACANDO`):** se toma la lectura más cercana de los tres sensores. Si es la frontal, el robot avanza recto (velocidad 120); si es una lateral, avanza girando hacia ese lado, con una rueda a 120 y la otra a un tercio. Si el objetivo pasa a estar a 80 cm o más, vuelve a la búsqueda.
4. **Escape de la línea (`FUGA_RETROCESO` y `FUGA_GIRO`):** en cualquier momento después de la espera inicial, si el sensor de línea (GPIO 34) detecta el borde blanco del ring, el robot retrocede durante **250 ms** y luego gira **300 ms** en sentido contrario al último giro antes de volver a buscar.

Por el monitor serie se imprime cada 200 ms el estado, las tres distancias y la lectura del sensor de línea.

## Cómo cargar el código

1. Instalar el **Arduino IDE** y, desde el gestor de placas, el paquete **esp32** de Espressif en versión **2.x o posterior**: el código usa `analogWrite()` para el PWM de los motores, que no está disponible en versiones anteriores del núcleo. No hacen falta bibliotecas externas.
2. Abrir `sumo_robot_final.ino`. El IDE pide que el archivo esté en una carpeta con su mismo nombre; basta con aceptar para que la cree.
3. Seleccionar la placa **ESP32 Dev Module** y el puerto al que está conectada la ESP32.
4. Subir el programa.
5. Abrir el monitor serie a **115200 baudios** para seguir el funcionamiento del robot.

**Responsables:** Carmen Sestelo Arias y Brais Maciñeiras Pena.