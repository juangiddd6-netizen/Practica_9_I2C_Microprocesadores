# Practica_9_I2C_Microprocesadores# Práctica 8 — Interfaz OLED I2C y Telemetría Local

**Curso:** Microprocesadores  
**Tarjeta:** STM32F103 (Blue Pill)  

## Descripción

Sistema de visualización local y telemetría para el robot SumoBot. Integra una pantalla OLED SSD1306 de 0.96" y el sensor MPU6050 mediante el bus I2C1, junto con un sensor ultrasónico HC-SR04 para medición de distancia.

El sistema opera con dos modos seleccionables mediante un botón físico:
- **Modo Técnico:** muestra en tiempo real la distancia (HC-SR04) y los valores del acelerómetro (MPU6050) tanto en la pantalla OLED como por UART.
- **Modo Competencia:** despliega expresiones gráficas en la OLED según el estado del robot (cara neutra, cara de lucha, cara de dolor al detectar impacto).

## Hardware

| Dispositivo     | Interfaz | Dirección / Pin       |
|-----------------|----------|-----------------------|
| OLED SSD1306    | I2C1     | 0x3C                  |
| MPU6050         | I2C1     | 0x68                  |
| HC-SR04 TRIG    | GPIO     | PB6                   |
| HC-SR04 ECHO    | GPIO     | PB7                   |
| Sensor impacto  | GPIO     | PB8                   |
| Botón modo      | GPIO     | PA0                   |

## Archivos principales

| Archivo       | Descripción                                      |
|---------------|--------------------------------------------------|
| `main.c`      | Loop principal, maquina de estados, sensores     |
| `ssd1306.c`   | Driver completo de la pantalla OLED              |
| `ssd1306.h`   | Declaraciones y definiciones del driver OLED     |

## Ejercicios implementados

1. Inicialización del periférico I2C → mensaje `I2C Ready` por UART
2. Escaneo del bus I2C → detecta y reporta dispositivos en 0x3C y 0x68
3. Inicialización SSD1306 → mensaje `OLED Ready` por UART
4. Escritura de texto en pantalla con fuente 5x7
5. Lectura de acelerómetro MPU6050 por I2C
6. Telemetría en modo técnico (distancia + aceleración en OLED y UART)
7. Tres expresiones gráficas: cara neutra, cara de lucha, cara de dolor
8. Integración completa con máquina de estados y cambio de modo por botón

## Cómo compilar

1. Abrir el proyecto en STM32CubeIDE
2. Copiar `ssd1306.h` en `Core/Inc/`
3. Copiar `ssd1306.c` en `Core/Src/`
4. Reemplazar `main.c` en `Core/Src/`
5. Build → Flash → conectar terminal serial a 115200 baud