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
- **Mejorar el plan Ubidots**: subir la opciones, ya que en la lógica necesitábamos del uso de eventos en la plataforma de Ubidots. lo que permitirá tener un relacionamiento de variables presentes en nuestro dashboard. 

# 8. Anexos 
Video de funcionamiento

https://youtu.be/SJWXawvIGQg

Codigo de la ESP32 

``` 
#include <Arduino.h>
#include <LiquidCrystal.h>
#include <WiFi.h>
#include <ESPAsyncWebServer.h>
#include <SPIFFS.h>
#include <ArduinoJson.h>
#include <PubSubClient.h>

// WiFi credentials
const char* ssid = "Santiago's S24";
const char* password = "87654321";

// MQTT Broker
const char* mqtt_server = "192.168.137.192"  ; // IP de la Raspberry Pi con Mosquitto
const int mqtt_port = 1883;
const char* mqtt_client_id = "ESP32_River_Monitor";

unsigned long ultimoIntentoMQTT = 0;
const unsigned long intervaloMQTT = 5000;

// Sensor pins
#define PIN_TRIGGER 22
#define PIN_ECHO 23
#define PIN_SENSOR_LLUVIA 35
#define PIN_BUZZER 32

// LCD setup
const int rs = 19, en = 18, d4 = 4, d5 = 2, d6 = 15, d7 = 13;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

// Constants
const float VelSon = 34000.0;
const float AlturaSensor = 20.0;
const float WATER_LEVEL_THRESHOLD = 14.0; // cm

// Web server
AsyncWebServer server(80);

// MQTT client
WiFiClient espClient;
PubSubClient client(espClient);

// Sensor data queue
QueueHandle_t sensorQueue;

// Historical data
#define MAX_HISTORY 100
float waterLevelHistory[MAX_HISTORY];
int rainHistory[MAX_HISTORY];
int historyIndex = 0;

// WiFi reconnection
unsigned long ultimoIntentoConexion = 0;
const unsigned long intervaloReconexion = 60000;

// MQTT publication interval
const unsigned long INTERVALO_PUBLICACION_MQTT = 10000; // 10 segundos
unsigned long ultimaPublicacionMQTT = 0;

// Alarm state
int alarmState = 0; // 0 = apagada, 1 = encendida

// Sensor data structure
struct SensorData {
  float nivelAgua;
  int lluvia; // Ahora representa un valor digital (0 o 1)
};

void checkWiFiConnection() {
  if (WiFi.status() != WL_CONNECTED) {
    Serial.println("WiFi desconectado. Intentando reconectar...");
    if (millis() - ultimoIntentoConexion >= intervaloReconexion) {
      Serial.println("Reiniciando WiFi...");
      WiFi.disconnect(true);
      WiFi.mode(WIFI_OFF);
      delay(1000);
      WiFi.mode(WIFI_STA);
      WiFi.begin(ssid, password);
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

void intentarReconectarMQTT() {
  if (!client.connected() && millis() - ultimoIntentoMQTT > intervaloMQTT) {
    Serial.print("Intentando conectar al broker MQTT...");
    if (client.connect(mqtt_client_id)) {
      Serial.println("Conectado al broker MQTT");
      client.subscribe("river/alarm_control");
    } else {
      Serial.print("Error al conectar al broker MQTT, rc=");
      Serial.print(client.state());
      Serial.println(" Se reintentará...");
    }
    ultimoIntentoMQTT = millis();
  }
}

void callback(char* topic, byte* payload, unsigned int length) {
  String message;
  for (int i = 0; i < length; i++) {
    message += (char)payload[i];
  }
  if (String(topic) == "river/alarm_control") {
    if (message == "OFF") {
      digitalWrite(PIN_BUZZER, LOW);
      alarmState = 0;
      Serial.println("Alarma desactivada por MQTT");
    } else if (message == "ON") {
      digitalWrite(PIN_BUZZER, HIGH);
      alarmState = 1;
      Serial.println("Alarma activada por MQTT");
    }
  }
}

void tareaSensores(void *pvParameters) {
  SensorData data;
  while (1) {
    float distancia = medirDistancia();
    data.nivelAgua = AlturaSensor - distancia;
    if (data.nivelAgua < 0) data.nivelAgua = 0;

    data.lluvia = digitalRead(PIN_SENSOR_LLUVIA); // Lectura digital (0 o 1)

    // Store in history
    waterLevelHistory[historyIndex] = data.nivelAgua;
    rainHistory[historyIndex] = data.lluvia;
    historyIndex = (historyIndex + 1) % MAX_HISTORY;

    xQueueSend(sensorQueue, &data, portMAX_DELAY);
    vTaskDelay(pdMS_TO_TICKS(1000));
  }
}

void tareaTablero(void *pvParameters) {
  SensorData receivedData;
  while (1) {
    checkWiFiConnection();
    intentarReconectarMQTT();
    client.loop();

    if (xQueueReceive(sensorQueue, &receivedData, portMAX_DELAY)) {
      Serial.print("Nivel de Agua: ");
      Serial.print(receivedData.nivelAgua);
      Serial.println(" cm");
      Serial.print("Lluvia: ");
      Serial.println(receivedData.lluvia == 0 ? "Lluvia detectada" : "Sin lluvia");

      lcd.setCursor(0, 0);
      lcd.print("Agua: ");
      lcd.print(receivedData.nivelAgua);
      lcd.print(" cm ");

      if (WiFi.status() != WL_CONNECTED) {
        lcd.setCursor(0, 1);
      if (receivedData.nivelAgua > WATER_LEVEL_THRESHOLD) {
        lcd.print("ALERTA: INUNDACION");
        digitalWrite(PIN_BUZZER, HIGH);
        alarmState = 1;
      } else if (receivedData.nivelAgua > 10) {
        lcd.print("ALERTA: Precaucion ");
        digitalWrite(PIN_BUZZER, LOW);
        alarmState = 0;
      } else {
        lcd.print("Estado: Normal  ");
        digitalWrite(PIN_BUZZER, LOW);
        alarmState = 0;
      }
      
  // Aquí va el código que se ejecuta si NO hay conexión a internet
  Serial.println("No hay conexión a Internet");
}


      lcd.setCursor(0, 1);
      if (receivedData.nivelAgua > WATER_LEVEL_THRESHOLD) {
        lcd.print("ALERTA: INUNDACION");
        alarmState = 1;
      } else if (receivedData.nivelAgua > 10) {
        lcd.print("ALERTA: Precaucion ");
        alarmState = 0;
      } else {
        lcd.print("Estado: Normal  ");
        alarmState = 0;
      }

      // Publish to MQTT every 10 seconds
      if (millis() - ultimaPublicacionMQTT >= INTERVALO_PUBLICACION_MQTT) {
        StaticJsonDocument<200> doc;
        doc["nivelAgua"] = receivedData.nivelAgua;
        doc["lluvia"] = receivedData.lluvia == 0 ? 1 : 0; // 1 para lluvia, 0 para sin lluvia
        doc["alarmState"] = alarmState; // Estado de la alarmaa
        char buffer[256];
        serializeJson(doc, buffer);
        if (client.connected()) {
          client.publish("river/levels", buffer);
          Serial.println("Datos publicados a MQTT");
        }
        ultimaPublicacionMQTT = millis();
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

  // Initialize MQTT
  client.setServer(mqtt_server, mqtt_port);
  client.setCallback(callback);

  xTaskCreatePinnedToCore(tareaSensores, "TareaSensores", 4096, NULL, 1, NULL, 0);
  xTaskCreatePinnedToCore(tareaTablero, "TareaTablero", 4096, NULL, 1, NULL, 1);

  server.on("/", HTTP_GET, [](AsyncWebServerRequest *request) {
    request->send(SPIFFS, "/index.html", "text/html");
  });

  server.on("/data", HTTP_GET, [](AsyncWebServerRequest *request) {
    SensorData data;
    if (xQueueReceive(sensorQueue, &data, pdMS_TO_TICKS(1000))) {
      DynamicJsonDocument doc(512);
      doc["nivelAgua"] = data.nivelAgua;
      doc["lluvia"] = data.lluvia == 0 ? 1 : 0; // 1 para lluvia, 0 para sin lluvia
      doc["alarmState"] = alarmState; // Estado de la alarma

      // Add historical data
      JsonArray history = doc.createNestedArray("history");
      for (int i = 0; i < MAX_HISTORY; i++) {
        int idx = (historyIndex - 1 - i + MAX_HISTORY) % MAX_HISTORY;
        if (waterLevelHistory[idx] != 0) {
          JsonObject entry = history.createNestedObject();
          entry["nivelAgua"] = waterLevelHistory[idx];
          entry["lluvia"] = rainHistory[idx] == 0 ? 1 : 0;
          entry["alarmState"] = alarmState; // Opcional, si quieres histórico del estado
        }
      }

      String response;
      serializeJson(doc, response);
      request->send(200, "application/json", response);
    } else {
      request->send(500, "application/json", "{\"error\":\"No data available\"}");
    }
  });

  server.on("/disableAlarm", HTTP_GET, [](AsyncWebServerRequest *request) {
    digitalWrite(PIN_BUZZER, LOW);
    alarmState = 0;
    client.publish("river/alarm", "OFF");
    request->send(200, "text/plain", "Alarma desactivada");
  });

  server.on("/enableAlarm", HTTP_GET, [](AsyncWebServerRequest *request) {
    digitalWrite(PIN_BUZZER, HIGH);
    alarmState = 1;
    client.publish("river/alarm", "ON");
    request->send(200, "text/plain", "Alarma activada");
  });

  server.begin();
}

void loop() {}

```

Codigo de la Raspberry Pi

```
import paho.mqtt.client as mqtt
import sqlite3
import json
import time
import os
import threading

# Local MQTT Broker (Raspberry Pi - Mosquitto)
MQTT_BROKER = "localhost"
MQTT_PORT = 1883
MQTT_TOPIC = "river/levels"
MQTT_ALARM_TOPIC = "river/alarm_control"

# Ubidots MQTT Broker
UBIDOTS_TOKEN = "BBUS-KM9l4FTFaXqFiFpnvmELe07QxJfUO3"  # Tu token de Ubidots
UBIDOTS_DEVICE = "river_monitor"
UBIDOTS_MQTT_BROKER = "industrial.api.ubidots.com"
UBIDOTS_MQTT_TOPIC = f"/v1.6/devices/{UBIDOTS_DEVICE}"
UBIDOTS_ALARM_TOPIC = f"/v1.6/devices/{UBIDOTS_DEVICE}/alarm_control"

# SQLite Database
DB_FILE = "/home/pi/mqtt_project/river_data.db"

# Interval for sending data to Ubidots
SEND_INTERVAL = 30  # 30 segundos

def init_db():
    db_dir = os.path.dirname(DB_FILE)
    if not os.path.exists(db_dir):
        os.makedirs(db_dir)
    
    conn = sqlite3.connect(DB_FILE)
    c = conn.cursor()
    c.execute('''CREATE TABLE IF NOT EXISTS river_data
                 (timestamp TEXT, nivelAgua REAL, lluvia INTEGER, alarmState INTEGER)''')
    conn.commit()
    conn.close()

def store_data(nivelAgua, lluvia, alarmState):
    conn = sqlite3.connect(DB_FILE)
    c = conn.cursor()
    timestamp = time.strftime("%Y-%m-%d %H:%M:%S")
    c.execute("INSERT INTO river_data (timestamp, nivelAgua, lluvia, alarmState) VALUES (?, ?, ?, ?)",
              (timestamp, nivelAgua, lluvia, alarmState))
    conn.commit()
    conn.close()
    print(f"Dato almacenado en SQLite: timestamp={timestamp}, nivelAgua={nivelAgua}, lluvia={lluvia}, alarmState={alarmState}")

def get_max_nivelAgua():
    conn = sqlite3.connect(DB_FILE)
    c = conn.cursor()
    c.execute("""
        SELECT nivelAgua, lluvia, alarmState
        FROM river_data
        ORDER BY timestamp DESC
        LIMIT 1
    """)
    result = c.fetchone()
    conn.close()
    return result  # Retorna (nivelAgua, lluvia, alarmState) o None

def send_to_ubidots(nivelAgua, lluvia, alarmState):
    client = mqtt.Client()
    client.username_pw_set(UBIDOTS_TOKEN)
    try:
        print("Intentando conectar al broker MQTT de Ubidots...")
        client.connect(UBIDOTS_MQTT_BROKER, 1883, 60)
        payload = {
            "nivelAgua": nivelAgua,
            "lluvia": lluvia,
            "alarmState": alarmState
        }
        client.publish(UBIDOTS_MQTT_TOPIC, json.dumps(payload), qos=1)
        client.disconnect()
        print(f"Datos enviados a Ubidots: {payload}")
    except Exception as e:
        print(f"Error al enviar a Ubidots: {e}")

def on_connect_local(client, userdata, flags, rc):
    print(f"Conectado al broker MQTT local con código {rc}")
    client.subscribe(MQTT_TOPIC)

def on_message_local(client, userdata, msg):
    try:
        data = json.loads(msg.payload.decode())
        nivelAgua = data["nivelAgua"]
        lluvia = data["lluvia"]
        alarmState = data.get("alarmState", 0)
        
        print(f"Datos recibidos (local): nivelAgua={nivelAgua}, lluvia={lluvia}, alarmState={alarmState}")
        
        # Almacenar en SQLite
        store_data(nivelAgua, lluvia, alarmState)
        
        # Actualizar el estado del switch en Ubidots
        send_to_ubidots(nivelAgua, lluvia, alarmState)
        
    except Exception as e:
        print(f"Error al procesar mensaje local: {e}")

def on_connect_ubidots(client, userdata, flags, rc):
    print(f"Conectado al broker MQTT de Ubidots con código {rc}")
    client.subscribe(UBIDOTS_ALARM_TOPIC)

def on_message_ubidots(client, userdata, msg):
    try:
        # Parsear el mensaje JSON de Ubidots
        message = json.loads(msg.payload.decode())
        value = message.get("value")
        
        # Convertir el valor a ON o OFF
        command = "ON" if value == 1.0 else "OFF" if value == 0.0 else None
        
        if command:
            print(f"Mensaje recibido de Ubidots en {msg.topic}: {command}")
            
            # Reenviar el comando al broker local
            local_client = mqtt.Client()
            local_client.connect(MQTT_BROKER, MQTT_PORT, 60)
            local_client.publish(MQTT_ALARM_TOPIC, command, qos=1)
            local_client.disconnect()
            
            print(f"Mensaje reenviado a local {MQTT_ALARM_TOPIC}: {command}")
        else:
            print(f"Valor no válido recibido de Ubidots: {message}")
    except Exception as e:
        print(f"Error al procesar mensaje de Ubidots: {e}")

def send_max_data_periodically(local_client):
    while True:
        try:
            # Obtener el último registro de la base de datos
            result = get_max_nivelAgua()
            if result:
                nivelAgua, lluvia, alarmState = result
                print(f"Último dato en la base de datos: nivelAgua={nivelAgua}, lluvia={lluvia}, alarmState={alarmState}")
                
                # Enviar a Ubidots
                send_to_ubidots(nivelAgua, lluvia, alarmState)
                
                # Verificar condición de inundación
                if nivelAgua > 14.0 or lluvia == 1:
                    local_client.publish(MQTT_ALARM_TOPIC, "ON", qos=1)
                    print("Condición de inundación detectada, publicado ON a river/alarm_control")
            else:
                print("No hay datos en la base de datos")
            
        except Exception as e:
            print(f"Error en send_max_data_periodically: {e}")
        
        time.sleep(SEND_INTERVAL)

def main():
    init_db()
    
    # Cliente para el broker local (Mosquitto)
    local_client = mqtt.Client()
    local_client.on_connect = on_connect_local
    local_client.on_message = on_message_local
    
    try:
        local_client.connect(MQTT_BROKER, MQTT_PORT, 60)
        local_client.loop_start()  # Iniciar loop en segundo plano
    except Exception as e:
        print(f"Error al conectar al broker MQTT local: {e}")
    
    # Cliente para el broker de Ubidots
    ubidots_client = mqtt.Client()
    ubidots_client.username_pw_set(UBIDOTS_TOKEN)
    ubidots_client.on_connect = on_connect_ubidots
    ubidots_client.on_message = on_message_ubidots
    
    try:
        ubidots_client.connect(UBIDOTS_MQTT_BROKER, 1883, 60)
        ubidots_client.loop_start()  # Iniciar loop en segundo plano
    except Exception as e:
        print(f"Error al conectar al broker MQTT de Ubidots: {e}")
    
    # Iniciar hilo para enviar datos cada 30 segundos
    threading.Thread(target=send_max_data_periodically, args=(local_client,), daemon=True).start()
    
    # Mantener el programa corriendo
    try:
        while True:
            time.sleep(1)
    except KeyboardInterrupt:
        print("Deteniendo el programa...")
        local_client.loop_stop()
        ubidots_client.loop_stop()

if _name_ == "_main_":
    main()
```
