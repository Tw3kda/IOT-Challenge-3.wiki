# 1. Resumen General

## Motivación del Proyecto

Los ríos son un pilar fundamental de la riqueza natural de Colombia, desempeñando un papel clave en la biodiversidad, el equilibrio ecológico y el desarrollo económico del país. Representan una fuente invaluable de recursos, no solo en términos de abastecimiento de agua, sino también en actividades como la **pesca, el turismo y el transporte de mercancías**.

Gracias a su importancia, muchas poblaciones y asentamientos han surgido a lo largo de sus riberas, estableciendo una estrecha relación entre las comunidades y estos cuerpos de agua.

Sin embargo, esta cercanía también conlleva **riesgos significativos**, especialmente debido a las frecuentes lluvias que afectan diversas regiones del país. Las **precipitaciones constantes** pueden provocar el aumento del caudal de los ríos, generando **desbordamientos e inundaciones** que ponen en peligro la vida de las personas y sus viviendas.

A lo largo de los años, estos eventos han causado **pérdidas humanas y materiales considerables**, evidenciando la necesidad de contar con mecanismos efectivos de **monitoreo y prevención**.

## Justificación

Para abordar este problema, se ha desarrollado un sistema funcional que permite la monitorización y detección en tiempo real de crecidas en ríos. El sistema emplea sensores de ultrasonido y de lluvia, junto con un buzzer para alertar sobre el aumento crítico del nivel del agua. Se prioriza una notificación **in situ** mediante alarmas físicas y una visualización en tiempo real a través de una página web, mediante una red Wi-Fi.

Adicionalmente, se ha incorporado una web embebida dentro del microcontrolador para visualizar los datos de los sensores en tiempo real y gestionar los actuadores. Esto permite a los usuarios monitorear el sistema de manera remota sin necesidad de hardware adicional.

Finalmente, en la tercera versión del proyecto, se proporciona conexión a **Ubidots**, una plataforma IoT que permite la monitorización global del sistema y el control de alarmas desde cualquier parte del mundo, facilitando una gestión más eficiente y oportuna de las emergencias.

## Estructura de la Documentación

- Esta documentación presenta el proceso de diseño, desarrollo, implementación y validación del sistema, incluyendo su arquitectura, restricciones de diseño, configuración experimental, resultados y posibles mejoras futuras.

# 2. Diseño del Sistema de Monitoreo de Crecidas de Ríos

## Descripción General

Para abordar el problema de detección temprana de crecidas en ríos, se desarrolló un sistema funcional que permite la monitorización y alerta en tiempo real. El sistema emplea:

- Sensores de ultrasonido para medir el nivel del agua.
- Sensores de lluvia.
- Un buzzer para alertas locales.

Se prioriza una notificación **in situ** mediante alarmas físicas y una visualización en tiempo real accesible a través de una página web alojada en el propio **ESP32** usando Wi-Fi (WLAN).

En la segunda versión del proyecto, se incorporó una web embebida en el microcontrolador, permitiendo a los usuarios visualizar datos de los sensores y gestionar los actuadores remotamente.

En la tercera versión, se integró la conexión a **Ubidots**, transmitiendo datos mediante **MQTT** a un Gateway IoT basado en una **Raspberry Pi 5**.

El **tablero de control** en Ubidots permite:
- Visualizar valores actuales e históricos.
- Recibir notificaciones de eventos críticos.
- Desactivar alarmas físicas si es necesario.

## Restricciones de Diseño

### Técnicas

- Mostrar mediciones precisas del nivel del río y estado de lluvia, tanto en tiempo real como en histórico.
- Sensores operan en hilos independientes para actualización eficiente.

### Económicas

- Componentes de bajo costo: ESP32, sensores de ultrasonido, sensores de lluvia, buzzer y Raspberry Pi 5.

### Espacio

- Prototipo compacto, resistente a humedad y exposición ambiental.

### Escalabilidad

- El diseño permite monitorear múltiples puntos de medición en diferentes ríos.

### Temporales

- Arquitectura modular y simple, capaz de implementarse y evolucionar en fases sucesivas.

## Arquitectura Propuesta

### Módulos del Sistema

1. **Módulo de Censado**
    - Sensor de ultrasonido: mide la distancia al nivel del agua.
    - Sensor de lluvia: detecta presencia y cantidad de precipitación.
   
2. **Módulo de Procesamiento**
    - ESP32: recibe, procesa señales y compara con umbrales críticos.
   
3. **Módulo de Alerta**
    - Buzzer: activa alarma sonora en caso de crecida del agua.
   
4. **Módulo WEB Embebido**
    - Servidor web en el ESP32: permite visualizar datos y gestionar actuadores.
    - Interfaz desarrollada con HTML, CSS y JavaScript básico.

### Diagramas

- **Diagrama de bloques (hardware y software)**

![image](https://github.com/user-attachments/assets/f206337f-65e1-475a-9f3a-bb3a07978889)


- **Arquitectura IoT**

![Mapa mental(1)](https://github.com/user-attachments/assets/8a75e2a6-2c67-4444-a729-d58bfac0a0fe)

# 3. Desarrollo Teórico Modular

## Criterios de Diseño Establecidos

- **Niveles de Alerta según Medición del Sensor**
  - 🚨 Alerta alta: distancia < 6 cm, señal de emergencia activada.
  - ⚠️ Alerta media: distancia entre 6 cm y 10 cm, alerta preventiva.
  - 🟢 Alerta baja: distancia > 10 cm, no se activa alarma.

- **Escalado del Modelo**
  - Sensor de ultrasonido a 2 cm del tope del contenedor.
  - 2 cm representan 1 metro real.

- **Ubicación de Sensores**
  - Ultrasonido: zona estable, protegida del viento y reflejos.
  - Lluvia: expuesto a la intemperie.

- **Activación del Buzzer**
  - Se activa si el nivel de agua alcanza alerta alta (< 6 cm).
  - Duración de la alarma depende del tiempo en nivel crítico.

# 4. Configuración Experimental, Resultados y Análisis

## Entornos de Pruebas

Las pruebas se desarrollaron en un **entorno controlado**, simulando el aumento del nivel del río en un recipiente. Se probó:

- Sensor de ultrasonido (distancia al agua).
- Sensor de lluvia (contacto directo con agua).
- Página web embebida (conexión, visualización de datos y control de alarmas).
- Comunicacion MQTT desde el ESP32 a la raspberry & de la raspberry a ubidots

Esto permitió:
- Evaluar efectividad de la solución.
- Realizar ajustes de precisión.
- Validar sistema de alertas en diferentes escenarios.
- Observar los datos obtenidos y activar alarmas desde cualquier lugar 

## Descripción de Pruebas Realizadas

- Se elaboró un prototipo que permitió aumentar el nivel del agua progresivamente.
- Se montaron display LCD y buzzer en una protoboard.
- La data obtenida se visualizó exitosamente en la web del ESP32.
- Se comprobo que la raspberry funcione como broker MQTT, recibiendo datos del cliente  MQTT (ESP32)

## Comparación de Resultados Esperados vs Obtenidos

- Medición de distancia y activación de alertas fueron correctas.
- Detección de lluvia permitió identificar la causa de amenaza.
- Se identificó un fallo en el sensor de lluvia, corregido ajustando la resistencia.

# 5. Autoevaluación del Protocolo de Pruebas

## Análisis Crítico

- Se llenó el recipiente lentamente y se observaron las mediciones y alertas.
- Verificación del correcto funcionamiento de ambos sensores de forma sincronizada.
- Se observan los cambios de los sensores desde el servidor web embebido y ubidots

## Hallazgos Relevantes

- Las pruebas en ambiente controlado fueron exitosas.
- En entorno real se deberán considerar interferencias externas como animales o ramas.
- Se observo exitosamente desde ubidots y el servidor web los cambios en los sensores.

# 6. Conclusiones

- El sistema permite detección temprana de crecidas efectivamente.
- La web embebida y la plataforma IoT (ubidots) facilita la visualización y control de actuadores.
- Es necesario optimizar el sensor de lluvia para evitar falsas alarmas.

# 7. Trabajo Futuro

Para mejorar el sistema, se plantean las siguientes acciones:

- **Optimización del sensor de lluvia**: implementar un sistema de filtrado para reducir falsas alarmas.
