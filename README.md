# Práctica 7B — Lectura de micrófono I2S (INMP441) con ESP32

## Descripción

Este ejercicio lee datos de audio en tiempo real desde un micrófono digital **INMP441** conectado al ESP32 mediante el bus **I2S**. Las muestras de audio capturadas se envían por el puerto serie, lo que permite visualizarlas en el **Serial Plotter** de PlatformIO como una forma de onda en vivo.

## Hardware necesario

| Componente | Cantidad |
|---|---|
| ESP32 (DevKit) | 1 |
| Micrófono I2S INMP441 | 1 |
| Cables jumper | 5 |

## Conexionado

| INMP441 | ESP32 |
|---|---|
| WS (L/R) | GPIO 15 |
| SD (datos) | GPIO 32 |
| SCK | GPIO 14 |
| VDD | 3.3V |
| GND | GND |
| L/R | GND (canal izquierdo) |

> ⚠️ El INMP441 opera exclusivamente a **3.3V**. No conectar a 5V.
> El pin L/R determina si el micrófono responde al canal izquierdo (GND) o derecho (VDD).

## Software y dependencias

- **PlatformIO** con framework Arduino
- Driver I2S nativo del ESP-IDF (`driver/i2s.h`), incluido en el core ESP32, no requiere librería externa.

```ini
[env:esp32dev]
platform = espressif32
board = esp32dev
framework = arduino
monitor_speed = 115200
monitor_filters = esp32_exception_decoder
```

## Funcionamiento del código

### Configuración I2S (`setup`)

El driver I2S se configura directamente con la API de bajo nivel del ESP-IDF:

| Parámetro | Valor | Motivo |
|---|---|---|
| Modo | `MASTER + RX` | El ESP32 genera el reloj y recibe datos |
| Sample rate | 44100 Hz | Calidad CD |
| Bits por muestra | 32 bits | El INMP441 transmite 24 bits en tramas de 32 |
| Formato de canal | `ONLY_LEFT` | Un único micrófono mono |
| DMA buffers | 8 buffers × 64 muestras | Lectura fluida sin pérdidas |

Los pines se asignan con `i2s_set_pin()` y el driver se arranca con `i2s_start()`.

### Lectura en tiempo real (`loop`)

1. Se llama a `i2s_read()` para leer una muestra de 32 bits del buffer DMA.
2. El valor raw del INMP441 es de 24 bits justificados a la izquierda en una trama de 32, por lo que se desplaza `>> 14` para obtener un valor de 16 bits con rango legible.
3. El valor se imprime por `Serial.println()`, lo que permite visualizarlo en el **Serial Plotter**.

## Salida esperada

### Puerto serie (monitor)
```
342
-128
1024
-512
87
...
```
Valores numéricos continuos que representan la amplitud de la señal de audio captada por el micrófono.

### Serial Plotter
Abriendo el Serial Plotter (`Monitor > Plotter`) se visualiza la **forma de onda** del audio en tiempo real. En silencio los valores oscilan cerca de 0; con sonido se aprecian picos proporcionales a la intensidad.

## Fotos del montaje

![alt text](<../../Downloads/WhatsApp Image 2026-05-04 at 19.53.34.jpeg>)

## Explicación del protocolo I2S en este ejercicio

A diferencia de la Práctica 7A donde el ESP32 transmitía audio (modo TX), aquí opera en modo **RX (recepción)**:

- **SCK / BCLK (GPIO 14)**: reloj de bit generado por el ESP32 (maestro). A 44100 Hz con 32 bits por muestra: 44100 × 32 = **1.411 MHz**.
- **WS / LRC (GPIO 15)**: Word Select. El ESP32 lo genera para indicar al micrófono qué canal debe transmitir.
- **SD (GPIO 32)**: línea de datos en la que el INMP441 envía las muestras digitalizadas, MSB primero, en complemento a 2.

El INMP441 actúa como **esclavo I2S**: espera el reloj del maestro para sincronizar la transmisión. Internamente tiene un ADC de 24 bits que digitaliza la presión sonora y la envía serialmente por la línea SD.