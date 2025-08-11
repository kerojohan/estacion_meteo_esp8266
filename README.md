## Estación Meteo con Wemos D1 mini (ESP8266) + AHT20 + BMP280 + OLED SSD1306

Este proyecto usa ESPHome para crear una estación meteorológica basada en un Wemos D1 mini (ESP8266) con:
- Sensor de temperatura y humedad AHT20
- Sensor de presión BMP280 (I2C, dirección 0x77)
- Pantalla OLED SSD1306 128x64 (I2C, dirección 0x3C)

El archivo principal de configuración es `meteo_estacio_esp8266.yaml`.

### Características
- Lectura de temperatura, humedad y presión cada 60 segundos
- Indicador de estado WiFi en la pantalla (fijo conectado, parpadeo cuando reconectando)
- API y OTA habilitados para integración con Home Assistant y actualizaciones sin cable

### Conexiones (I2C)
El bus I2C está configurado en el YAML como:
- `SDA` → `D2` (GPIO4)
- `SCL` → `D1` (GPIO5)

Conecta todos los módulos I2C en paralelo al mismo bus (SDA y SCL compartidos) y alimentación a 3V3 y GND del Wemos.

Tabla de cableado típico:

| Módulo | VCC | GND | SDA | SCL | Dirección I2C |
|---|---|---|---|---|---|
| AHT20 | 3V3 | G | D2 | D1 | 0x38 (por defecto) |
| BMP280 | 3V3 | G | D2 | D1 | 0x77 (configurado en YAML) |
| SSD1306 128x64 | 3V3 | G | D2 | D1 | 0x3C (configurado en YAML) |

Notas:
- Usa siempre 3.3V; no aplicar 5V a los pines del ESP8266.
- Si tu BMP280 está en 0x76, cambia la dirección en el YAML (`sensor: bmp280_i2c -> address: 0x76`).
- Evita colisiones de direcciones I2C; las del proyecto actual son 0x38, 0x77 y 0x3C.

### Estructura del repositorio
- `meteo_estacio_esp8266.yaml`: configuración ESPHome del dispositivo
- `fonts/`: fuentes para la pantalla OLED
- `secrets.yaml`: credenciales sensibles (ignoradas por git)
- `.gitignore`: ignora `.esphome/` y `secrets.yaml`

### Variables sensibles con secrets.yaml
Para no subir credenciales a Git, el YAML usa `!secret`:

```yaml
wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
```

Define los valores en `secrets.yaml` (este archivo ya está en `.gitignore`):

```yaml
wifi_ssid: "TU_SSID"
wifi_password: "TU_PASSWORD"
```

En este repo se inicializa con placeholders que puedes reemplazar localmente.

### Cómo compilar y flashear (ESPHome CLI)
1. Instala ESPHome (elige una opción):
   - pipx: `pipx install esphome`
   - pip: `pip install esphome`
   - Docker: `docker run --rm -v "$PWD":/config -it ghcr.io/esphome/esphome meteo_estacio_esp8266.yaml run`
2. Conecta el Wemos D1 mini por USB para el primer flasheo.
3. Ejecuta:
   - `esphome run meteo_estacio_esp8266.yaml`
   - Sigue las indicaciones para seleccionar el puerto serie la primera vez.
4. Tras el primer flasheo, las actualizaciones pueden ser OTA desde la misma orden.

### Integración con Home Assistant
- Con `api:` habilitado en el YAML, Home Assistant detectará el dispositivo automáticamente en Red.
- También puedes añadirlo desde Ajustes → Dispositivos e Integraciones → Agregar Integración → ESPHome y usar el host `estacion_meteo_esp8266.local`.

### Resolución de problemas
- Si la pantalla no muestra nada, verifica VCC (3.3V), GND y direcciones I2C.
- Si no conecta al WiFi, revisa `secrets.yaml` y la potencia de emisión `output_power` (en dB).
- Puedes activar el escaneo I2C (`i2c: scan: true`) que ya viene habilitado para ver direcciones detectadas en logs.

### Licencia
MIT, si no se indica lo contrario.


