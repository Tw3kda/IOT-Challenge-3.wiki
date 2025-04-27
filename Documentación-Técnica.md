# 1. Resumen General

## Motivación del proyecto

Los ríos son un pilar fundamental de la riqueza natural de Colombia, desempeñando un papel clave en la biodiversidad, el equilibrio ecológico y el desarrollo económico del país. Representan una fuente invaluable de recursos, no solo en términos de abastecimiento de agua, sino también en actividades como la **pesca, el turismo y el transporte de mercancías**.  

Gracias a su importancia, muchas poblaciones y asentamientos han surgido a lo largo de sus riberas, estableciendo una estrecha relación entre las comunidades y estos cuerpos de agua.  

Sin embargo, esta cercanía también conlleva **riesgos significativos**, especialmente debido a las frecuentes lluvias que afectan diversas regiones del país. Las **precipitaciones constantes** pueden provocar el aumento del caudal de los ríos, generando **desbordamientos e inundaciones** que ponen en peligro la vida de las personas y sus viviendas.  

A lo largo de los años, estos eventos han causado **pérdidas humanas y materiales considerables**, evidenciando la necesidad de contar con mecanismos efectivos de **monitoreo y prevención**.  


## Justificación

* Para abordar este problema, se ha desarrollado un sistema  funcional que permite la monitorización y detección en tiempo real de crecidas en ríos. El sistema emplea sensores de ultrasonido y de lluvia, junto con un buzzer para alertar sobre el aumento crítico del nivel del agua. Se prioriza una notificación in situ mediante alarmas físicas y una visualización en tiempo la cual se podra ver desde una pagina web por medio de una red wifi.

Adicionalmente, en esta segunda versión del proyecto, se ha incorporado una web embebida dentro del microcontrolador para visualizar los datos de los sensores en tiempo real y gestionar los actuadores. Esto permite a los usuarios monitorear el sistema de manera remota sin la necesidad de hardware adicional.

## Estructura de la documentación

* Esta documentación presenta el proceso de diseño, desarrollo, implementación y validación del sistema, incluyendo su arquitectura, restricciones de diseño, configuración experimental, resultados y posibles mejoras futuras.

# 2. Solución Propuesta
## Restricciones de Diseño

* **Técnicas:** El sistema debe poder mostrar medidas precisas del nivel del rio a su vez del estado de lluvia. Un historico de esta informacion asi como el valor actual de los sensores se deberan mostrar por medio de una pagina web, cuyo servidor estara almacenado dentro del esp32, y esta se podra acceder por una WLAN. el apartado de sensores operara en un hilo diferente a los demas procesos.

* **Económicas:** Se buscó utilizar componentes accesibles como ESP32, sensores de ultrasonido y de lluvia, y un buzzer para alertas.


* **Espacio:** El prototipo debía ser compacto y resistente a condiciones de humedad y exposición prolongada.

* **Escalabilidad:** Si bien el prototipo funciona para un área específica, el diseño permite adaptaciones para monitorear múltiples ríos.

* **Temporales:** Dado que se requería un desarrollo rápido, se priorizó una arquitectura simple pero efectiva.

## Arquitectura Propuesta

El sistema consta de los siguientes módulos:

1.Módulo de Censado:

- * Sensor de ultrasonido: Mide la distancia entre el sensor y el nivel del agua.

- * Sensor de lluvia: Detecta la presencia y cantidad de precipitación.

2. Módulo de Procesamiento:

- * ESP32: Recibe y procesa las señales de los sensores, comparándolas con umbrales críticos predefinidos.
3. Módulo de Alerta:

- * Buzzer: Activa una alarma sonora en caso de crecida del agua.

4. Módulo WEB Embebido:

- * Se ha incorporado un servidor web embebido en el microcontrolador que permite visualizar el estado de los sensores en tiempo real y activar o desactivar los actuadores según sea necesario. 
- * Esta interfaz se desarrolla con HTML, CSS y JavaScript básico, y se aloja en el microcontrolador para garantizar su funcionamiento sin necesidad de conexión externa.

*  Diagrama de bloques (hardware y software)

![image](https://github.com/user-attachments/assets/45ad5ea7-fc98-4727-bb80-001a8ba7d972)


* Arquitectura IoT
![Mapa mental(1)](https://github.com/user-attachments/assets/8a75e2a6-2c67-4444-a729-d58bfac0a0fe)



## Desarrollo Teórico Modular

###  Criterios de diseño establecidos
* Niveles de Alerta según la Medición del Sensor
* * Alerta alta 🚨: Si la distancia detectada por el sensor es menor a 6 cm, se activa una señal de emergencia.
* * Alerta media ⚠️: Si la distancia está entre 6 cm y 10 cm, se activa una alerta preventiva.
Alerta baja 🟢: Si la distancia es mayor a 10 cm, no se activa ninguna alarma.
* Escalado del modelo
* * El sensor de ultrasonido se colocó a 2 cm del tope del contenedor.
* * A escala del modelo, 2 cm representan 1 metro en la realidad, por lo que el umbral de desbordamiento en la simulación equivaldría a un incremento de 1 metro en un río real.
 * Ubicacion de sensores
* * El sensor de ultrasonido debía estar ubicado en una zona estable y protegida contra interferencias externas como el viento o reflejos de la superficie del agua.
* * El sensor de lluvia debía estar expuesto a la intemperie para captar de manera precisa la cantidad de precipitación.

* Activacion del buzzer
* * Si el nivel del agua alcanza el umbral de alerta alta (menos de 6 cm), se activa el buzzer para emitir una señal sonora de advertencia.
* * La duración de la alarma y la repetición de las alertas dependen del tiempo en que se mantenga el nivel crítico.




# 3. Configuración Experimental, Resultados y Análisis
## Entornos de Pruebas

Las pruebas se desarrollaron en un **entorno controlado**, donde se simuló el aumento del nivel de los ríos virtiendo agua en un **recipiente** que permitió replicar, a escala, las crecidas. El sensor ultrasonico se ubico en la parte superior de este recipiente para poder calcular la distancia de este respecto al agua. El sensor de lluvia se ubico en una posicion que le permitiera estar en contacto con el agua al momento de hacer las pruebas.Ademas se creo una pagina web donde podioamos probar la conexion el servidor embebido, la muestra de datos y el control de alarmas.

Este enfoque permitió:  
- Evaluar la **efectividad** de la solución propuesta  
- Realizar **ajustes** necesarios para mejorar su precisión  
- Validar el sistema de **alertas** en diferentes escenarios  

Gracias a este método, se pudo comprobar el funcionamiento del sistema antes de su implementación en un entorno real.

## Descripción de pruebas realizadas  
Para las pruebas de funcionamiento, se elaboró un prototipo que permitió aumentar progresivamente el nivel del agua y comprobar la precisión del sensor ultrasónico. Las mediciones obtenidas fueron correctas, con un pequeño margen de error. En una protoboard se montaron un display LCD y un buzzer, los cuales generaron alertas cuando se detectó un cambio considerable en el nivel del agua o la presencia de lluvia, adicionalmente toda la data que obtuvimos se representa satisfactoriamente en la web alojada dentro del microcontrolador.  

## Comparación de resultados esperados vs. obtenidos  
- Durante el período de prueba, los resultados fueron acertados, logrando medir correctamente la distancia entre el agua y el sensor y, con base en ello, mostrar las alertas apropiadas, además de detectar la presencia de lluvia. La combinación de ambos sensores permitió reconocer el nivel de amenaza y su causa, ya sea lluvia u otro elemento externo.  
- Se identificó un fallo en el sensor de lluvia, que enviaba señales cuando estaba mojado, aunque no estuviera lloviendo. Para solucionar este problema, se ajustó la resistencia del sensor, logrando una mejor precisión en la detección.  

# 4. Autoevaluación del Protocolo de Pruebas  

### Análisis crítico del protocolo de pruebas  
Para estas pruebas, se llenó el recipiente lentamente con agua y se observaron las mediciones obtenidas y las alertas correspondientes. Además, se verificó que el sensor de lluvia tuviera contacto con el agua vertida, asegurando el correcto funcionamiento de ambos sensores de forma síncrona.  

### Hallazgos relevantes  
Las pruebas en un ambiente controlado fueron exitosas; sin embargo, en un entorno real se deben considerar factores externos que puedan afectar las mediciones, como animales o partes de árboles que puedan entrar en contacto con los sensores.  

# 5. Conclusiones  
- La implementación del sistema de monitoreo ha sido efectiva, permitiendo la detección temprana de crecidas.

- La integración de la web embebida mejoró la visualización y control de los actuadores.

- Se identificó la necesidad de optimizar el sensor de lluvia para evitar falsas alarmas.

# 6. Trabajo futuro  
Para mejorar el sistema, se plantean las siguientes mejoras:  
- **Optimización del sensor de lluvia**: Implementar un sistema de filtrado de señales para evitar falsas alarmas cuando el sensor esté húmedo pero no haya precipitación.   
- **Optimización en sistema WEB**: que incluya funcionalidades adicionales como registro de datos históricos, mejora visual de los diferentes apartados.
- **Consumo energético**: Optimizar el consumo energético del sistema para que pueda operar de manera autónoma con energía solar o baterías de larga duración.  

# 7. Anexos
* Código Fuente

```
#include <LiquidCrystal.h>
#include <WiFi.h>
#include <WebServer.h>
#include <ArduinoJson.h>
#include "ESPAsyncWebServer.h"
#include "SPIFFS.h"

const char* ssid = "Santiago's S24";
const char* password = "87654321";

AsyncWebServer server(80);

#define PIN_TRIGGER 22
#define PIN_ECHO 23
#define PIN_SENSOR_LLUVIA 35
#define PIN_BUZZER 32

const int rs = 19, en = 18, d4 = 4, d5 = 2, d6 = 15, d7 = 13;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

const float VelSon = 34000.0;
const float AlturaSensor = 20.0;

bool alarmaActiva = true; 



unsigned long ultimoIntentoConexion = 0;  // Guarda el tiempo del último intento de conexión
const unsigned long intervaloReconexion = 60000;

QueueHandle_t sensorQueue;

struct SensorData {
  float nivelAgua;
  int lluvia;
};
void checkWiFiConnection() {
    if (WiFi.status() != WL_CONNECTED) {
      Serial.println("WiFi desconectado. Intentando reconectar...");

      // Si ha pasado 1 minuto desde el último intento
      if (millis() - ultimoIntentoConexion >= intervaloReconexion) {
        Serial.println("Reiniciando WiFi...");
        WiFi.disconnect(true);  // Desconecta completamente
        WiFi.mode(WIFI_OFF);    // Apaga el WiFi
        delay(1000);
        WiFi.mode(WIFI_STA);    // Enciende el WiFi en modo estación
        WiFi.begin(ssid, password);  // Intenta conectarse de nuevo

        unsigned long startAttemptTime = millis();
        while (WiFi.status() != WL_CONNECTED && millis() - startAttemptTime < 15000) {
          Serial.print(".");
          delay(500);
        }

        if (WiFi.status() == WL_CONNECTED) {
          Serial.println("\nWiFi reconectado exitosamente, IP: " + WiFi.localIP().toString());
        } else {
          Serial.println("\nError: No se pudo reconectar a WiFi.");
        }

        ultimoIntentoConexion = millis();
      }
    }
  }
  float medirDistancia() {
    digitalWrite(PIN_TRIGGER, LOW);
    delayMicroseconds(2);
    digitalWrite(PIN_TRIGGER, HIGH);
    delayMicroseconds(10);
    digitalWrite(PIN_TRIGGER, LOW);

    unsigned long tiempo = pulseIn(PIN_ECHO, HIGH);
    return tiempo * 0.000001 * VelSon / 2.0;
  }


void tareaSensores(void *pvParameters) {


  SensorData data;
  while (1) {


    float distancia = medirDistancia();
    data.nivelAgua = AlturaSensor - distancia;
    if (data.nivelAgua < 0) data.nivelAgua = 0;

    data.lluvia = digitalRead(PIN_SENSOR_LLUVIA);

    xQueueSend(sensorQueue, &data, portMAX_DELAY);
    vTaskDelay(pdMS_TO_TICKS(1000));

  }


}

void tareaTablero(void *pvParameters) {
  SensorData receivedData;

  while (1) {
    checkWiFiConnection();

    if (xQueueReceive(sensorQueue, &receivedData, portMAX_DELAY)) {
      Serial.print("Nivel de Agua: ");
      Serial.print(receivedData.nivelAgua);
      Serial.println(" cm");

      Serial.println(receivedData.lluvia);

      lcd.setCursor(0, 0);
      lcd.print("Agua: ");
      lcd.print(receivedData.nivelAgua);
      lcd.print(" cm ");

      lcd.setCursor(0, 1);
      if (receivedData.nivelAgua > 14) {
        lcd.print("ALERTA: INUNDACION");
      } else if (receivedData.nivelAgua > 10) {
        lcd.print("ALERTA: Precaucion ");
      } else {
        lcd.print("Estado: Normal  ");
      }

      if (WiFi.status() != WL_CONNECTED && receivedData.nivelAgua > 14) {
        digitalWrite(PIN_BUZZER, HIGH);
      }else if (WiFi.status() != WL_CONNECTED && receivedData.nivelAgua < 14){
        digitalWrite(PIN_BUZZER, LOW);
      }
    }

    vTaskDelay(pdMS_TO_TICKS(500));
  }
}

  void setup() {
    Serial.begin(9600);
    sensorQueue = xQueueCreate(5, sizeof(SensorData));

    if (!SPIFFS.begin(true)) {
      Serial.println("Error al montar SPIFFS");
      return;
    }

    WiFi.begin(ssid, password);
    unsigned long tiempoInicio = millis();
    while (WiFi.status() != WL_CONNECTED && millis() - tiempoInicio < 20000) {
      delay(1000);
      Serial.println("Conectando a WiFi...");
    }

    if (WiFi.status() != WL_CONNECTED) {
      Serial.println("Error: No se pudo conectar a WiFi");
    } else {
      Serial.println("Conectado a WiFi, IP: " + WiFi.localIP().toString());
    }

    lcd.begin(16, 2);
    lcd.setCursor(2, 0);
    lcd.print("Bienvenido!");
    lcd.setCursor(0, 1);
    lcd.print("Iniciando...");
    delay(1000);
    lcd.clear();

    pinMode(PIN_TRIGGER, OUTPUT);
    pinMode(PIN_ECHO, INPUT);
    pinMode(PIN_BUZZER, OUTPUT);
    pinMode(PIN_SENSOR_LLUVIA, INPUT);

     xTaskCreatePinnedToCore(tareaSensores, "TareaSensores", 4096, NULL, 1, NULL, 0);
     xTaskCreatePinnedToCore(tareaTablero, "TareaTablero", 4096, NULL, 1, NULL, 1);

    server.on("/", HTTP_GET, [](AsyncWebServerRequest * request) {
      request->send(SPIFFS, "/index.html", "text/html");
    });

 
    server.on("/data", HTTP_GET, [](AsyncWebServerRequest * request) {
    SensorData data;
    if (xQueueReceive(sensorQueue, &data, pdMS_TO_TICKS(1000))) {
        Serial.println("Sending JSON data...");  // ✅ Debug Message

        DynamicJsonDocument doc(256);
        doc["nivelAgua"] = data.nivelAgua;
        doc["lluvia"] = (data.lluvia == 0) ? 1 : 0;

        String response;
        serializeJson(doc, response);

        Serial.print("JSON Sent: ");  // ✅ Debug Message
        Serial.println(response); 

        request->send(200, "application/json", response);
    } else {
        Serial.println("Error: No data available!");
        request->send(500, "application/json", "{\"error\":\"No data available\"}");
    }
});

    server.on("/disableAlarm", HTTP_GET, [](AsyncWebServerRequest * request) {
      Serial.println("Alarma desactivada");
      digitalWrite(PIN_BUZZER, LOW);
      request->send(200, "text/plain", "Alarma desactivada");
    });

    server.on("/enableAlarm", HTTP_GET, [](AsyncWebServerRequest * request) {
      Serial.println("Alarma activada");
      digitalWrite(PIN_BUZZER, HIGH);
      request->send(200, "text/plain", "Alarma activada");
    });

    server.begin();
  }

  void loop() {}










  // Función para medir distancia con el sensor ultrasónico


  

```

# 8. Tabla de Responsabilidades

| Tarea                          | Responsable  |
|--------------------------------|-------------|
| Diseño del hardware           | Integrante 1 |
| Implementación de sensores     | Integrante 2 |
| Programación del Arduino       | Integrante 1 |
| Desarrollo de la web embebida  | Integrante 2|
| Pruebas experimentales        | Integrante 1 |
| Análisis de resultados        | Integrante 2 |
| Redacción de documentación    | Integrante 1 |
| Optimización y mejoras        | Integrante 2 |


* Material complementario
# 9. Video de Validación


https://github.com/user-attachments/assets/1d896132-3fc0-4855-91ce-f74dac834e71


https://github.com/user-attachments/assets/23fa3386-34ca-48fd-8932-826c7b81e823



