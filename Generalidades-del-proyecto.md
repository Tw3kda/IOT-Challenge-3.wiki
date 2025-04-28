# IOT Proyecto 
## Miembros del Equipo #9
* Santiago Navarro Cuy
* Andrey Esteban Conejo Gómez

## Caso de uso 
Colombia enfrenta crecidas de ríos debido a lluvias intensas, lo que puede causar inundaciones y afectar a comunidades enteras. Este proyecto propone un sistema de detección temprana de crecidas utilizando un microcontrolador ESP32, sensor de ultrasonido, sensor de lluvia, pantalla LCD y un buzzer.

El sistema monitorea en tiempo real el nivel del agua y la presencia de lluvia. Cuando se detectan niveles críticos, se generan alertas visuales en la pantalla y sonoras a través del buzzer, permitiendo una respuesta rápida e inmediata de alerta para poder mitigar riesgos.

## Componentes Requeridos
### Hardware
* ESP32 – Microcontrolador principal.
* Sensor de ultrasonido (HC-SR04) – Mide la distancia del agua.
* Sensor de lluvia – Detecta la presencia de precipitación.
* Pantalla LCD 16x2 – Muestra información en tiempo real.
* Buzzer – Alarma sonora en caso de alerta alta.
* Cables y protoboard – Para las conexiones.
* Fuente de alimentación (ARDUINO UNO) – Para energizar el sistema.
* Raspberry pi 5
* Tarjeta microSD de GB

### **Software Utilizado para la ESP32**

#### **Arduino IDE**  
- Entorno de desarrollo para programar y cargar código en el ESP32.  

#### **Librerías**  

- **LiquidCrystal** → Controla pantallas LCD (HD44780).  
- **WiFi** → Conecta el ESP32 a redes WiFi.
- **ArduinoJson** → Maneja datos en formato JSON.  
- **ESPAsyncWebServer** → Servidor web asíncrono para mejor rendimiento.  
- **SPIFFS** → Almacena archivos web (HTML, CSS, JS) en la memoria del ESP32.  
- **PubSubClient** → Implementa comunicacion MQTT en la ESP32

#### **Plugin ESP32FS**  
- Permite subir archivos al SPIFFS desde Arduino IDE.  


### **Software Utilizado Para la ESP32**

#### **Entorno de Desarrollo**
- **Arduino IDE**: Entorno de desarrollo para programar y cargar código en el ESP32.

#### **Librerías**
- **LiquidCrystal** → Controla pantallas LCD (HD44780).
- **WiFi** → Conecta el ESP32 a redes WiFi.
- **ArduinoJson** → Maneja datos en formato JSON.
- **ESPAsyncWebServer** → Servidor web asíncrono para mejor rendimiento.
- **SPIFFS** → Almacena archivos web (HTML, CSS, JS) en la memoria del ESP32.

#### **Plugin ESP32FS**
- Permite subir archivos al SPIFFS desde Arduino IDE.

### **Software Utilizado Para la Raspberry Pi**

#### **Entorno de Desarrollo**
Python ejecutándose en una Raspberry Pi (o cualquier Linux que soporte Mosquitto, SQLite, y librerías Python).

#### **Software Adicional**
- **Mosquitto**: Servidor/broker MQTT instalado localmente en la Raspberry Pi.
- **SQLite**: Motor de base de datos ligera, usado para almacenar datos históricos.

#### **Librerías de Python**
- **paho-mqtt**: Permite conectarse a brokers MQTT (como Mosquitto o Ubidots) para enviar y recibir mensajes.
- **sqlite3**: Maneja bases de datos SQLite de forma local (inserciones, consultas, creación de tablas).
- **json**: Codifica y decodifica datos en formato JSON (útil para comunicación con Ubidots y MQTT).
- **time**: Gestiona tiempos, fechas, y pausas (sleep) en el programa.
- **os**: Maneja directorios y archivos (verifica si existe la carpeta de la base de datos).
- **threading**: Permite ejecutar tareas en paralelo (como enviar datos periódicamente sin detener la recepción MQTT).

#### **Servicios en la Nube**
- **Ubidots**: Plataforma IoT que recibe los datos enviados desde el ESP32/Raspberry y permite visualizar niveles, alarmas, etc.

---





## Implementación
1. Conexión de sensores y actuadores:
* El sensor de ultrasonido se instala sobre el agua para medir su nivel.
* El sensor de lluvia se coloca en un área expuesta para detectar precipitaciones.
* La pantalla LCD se conecta AL ESP32 para mostrar los niveles en tiempo real.
* El buzzer se activa si la alerta es alta.
* Se configura la conexion a una red WIFI especifica
* Se inicia un servidor que va a permitir mostrar una pagina web con los datos de los sensores.

### **Configuración de Umbrales**

Dado que el contenedor del prototipo tiene una altura de **20 cm**, hemos establecido una escala en la que **2 cm de nivel de agua representan 1 metro en la realidad**. Así, cuando el agua alcance los **20 cm**, equivaldrá a **10 metros** en un entorno real, indicando un posible desbordamiento.

#### **Niveles de Alerta:**
- **Estado Normal** → Menos de **10 cm** de agua.  
- **Alerta Baja** → Entre **10 cm y 14 cm** (precaución).  
- **Alerta Alta** → Más de **14 cm** → Se activa el buzzer.  
- **Nivel Crítico** → **20 cm (equivalente a 10 m reales)** → Indica posible desbordamiento. 

1. Lógica de programación en Arduino:
* Lectura continua de sensores.
* Procesamiento de datos y comparación con umbrales.
* Activación del buzzer en caso de alerta. 
* Actualización de data en la pantalla LCD.
* Actualización de data en servidor web.
* Activación del buzzer en caso de alerta.

## Salidas del sistema
### Pantalla LCD y Servidor Web:
* Muestra el nivel del agua en centímetros.
* Indica el estado de alerta: Baja, Media o Alta.
* Si hay lluvia, se muestra en pantalla.
### Buzzer:
* Se activa en alerta alta, advirtiendo sobre posible desbordamiento.
### Datos Procesados:
* Se puede registrar la evolución del nivel del agua en intervalos de tiempo.
* El sistema reacciona dinámicamente ante cambios en el nivel del agua
