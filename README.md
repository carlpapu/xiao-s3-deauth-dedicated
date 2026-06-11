# 📡 XIAO S3 - Inyector de Paquetes Deauth de 2.4 GHz

Este proyecto configura una tarjeta de desarrollo **Seeed Studio XIAO ESP32-S3** como un dispositivo dedicado a pruebas de inyección de paquetes en redes de 2.4 GHz. El programa genera tramas de desautenticación (*Deauth Broadcast*) con direcciones MAC de origen aleatorias mientras salta de manera continua entre los canales del 1 al 11.

## ⚠️ Descargo de Responsabilidad / Uso Educativo
Este código fue creado con fines estrictamente educativos, de aprendizaje y para pruebas de penetración en redes propias o con autorización explícita. El uso de herramientas de desautenticación en redes ajenas sin permiso puede ser ilegal en muchas regiones. El desarrollador no se hace responsable de daños o mal uso de este software.

## 🛠️ Hardware Requerido
- **Tarjeta:** Seeed Studio XIAO ESP32-S3 (u otra tarjeta compatible con ESP32-S3).
- **Indicador Visual:** LED naranja integrado en la placa (Pin 21, lógica invertida).

## 🧠 Explicación del Código

El programa aprovecha las funciones internas del chip ESP32 para interactuar de forma directa con la antena de 2.4 GHz:

1. **Modo Promiscuo (`setup`)**: Apaga las conexiones normales del Wi-Fi y activa el modo promiscuo para poder inyectar paquetes crudos (*raw packets*).
2. **Salto de Canales (`Channel Hopping`)**: El código cambia continuamente de frecuencia entre los canales del 1 al 11.
3. **Generación Aleatoria**: Crea ráfagas de 8 paquetes modificando los bytes de origen y el BSSID con números al azar (`random`). Esto simula múltiples dispositivos y evita bloqueos fáciles.
4. **Retroalimentación Visual**: El LED naranja parpadea en cada ráfaga de envío (el pin se pone en `LOW` para encender debido a la electrónica de la XIAO).

## 💻 Configuración del Software

Este código está diseñado para compilarse en entornos basados en **Arduino** o **PlatformIO** con el soporte oficial para placas ESP32 de Espressif.

### Librerías del sistema utilizadas:
- `WiFi.h`
- `esp_wifi.h` (Librería nativa del sistema operativo de Espressif)

### Instrucciones para su uso:
1. Conecta tu XIAO S3 a la computadora mediante un cable USB-C.
2. Sube el código utilizando tu editor favorito.
3. Abre el **Monitor Serie** y configura la velocidad a **115200 baudios**.
4. Verás en la pantalla el registro de los canales en los cuales se están inyectando los paquetes en tiempo real.
