# Maker Campus Microscopio UDD


#### Créditos: Mattias Morales
---

## Cómo usar

### 1) Configurar nombre y contraseña del WiFi
Edita **solo** este archivo:
- `maker_config.h`

Arriba del archivo cambia estas dos líneas:

```cpp
#define MAKER_DEFAULT_AP_SSID "MAKER-CAMPUS-CAM"
#define MAKER_DEFAULT_AP_PASSWORD "InsecurePassword"
```

### 2) Cargar firmware
Compila y sube el firmware a la ESP32-CAM.

### 3) Conectarte
- Conéctate al WiFi que configuraste.
- Abre en el navegador:
- `http://192.168.4.1/`

