# 🌡️ Sistema de Extracción de Aire Caliente — Gabinete de Telecomunicaciones

> **Evaluación Técnica — Ingeniero de Sistemas Embebidos Jr.**  
> Carlos Eduardo Flores Ramírez | Lic. en Matemáticas Aplicadas y Computación  
> Jaguar de México | Julio 2026

---

## ⚡ Quick Start — Sesión en Vivo

```bash
# 1. Clonar el repositorio
git clone https://github.com/TU_USUARIO/ETISEJr-CarlosFlores.git
cd ETISEJr-CarlosFlores

# 2. Abrir Thonny IDE → conectar XIAO RP2350 → subir firmware/main.py
# 3. Ejecutar: Run (F5)
```

---

## 🗂️ Estructura del Repositorio

```
ETISEJr-CarlosFlores/
├── README.md                    ← Este archivo
├── firmware/
│   ├── main.py                  ← Firmware principal MicroPython
│   ├── test_firmware.py         ← Suite 52 pruebas unitarias (Python 3)
│   └── README.md                ← Instrucciones de instalación
├── hardware/
│   ├── pin_mapping.md           ← Mapa de pines XIAO RP2350 vs Pi Pico
│   ├── wiring_guide.md          ← Guía de conexión física paso a paso
│   └── bom.md                   ← Lista de materiales completa
└── docs/
    ├── fsm_diagram.md           ← Diagrama de estados del firmware
    ├── ntc_theory.md            ← Teoría NTC y ecuación Steinhart-Hart
    └── troubleshooting.md       ← Diagnóstico de problemas comunes
```

---

## 🔧 Herramientas Necesarias — Sesión en Vivo

### Software (llevar instalado en laptop)

| Herramienta | Versión | Descarga | Para qué |
|---|---|---|---|
| **Thonny IDE** | ≥ 4.1.4 | [thonny.org](https://thonny.org) | Flashear y depurar el firmware en el XIAO |
| **MicroPython UF2 RP2350** | ≥ 1.23.0 | [micropython.org/download/RPI_PICO2](https://micropython.org/download/RPI_PICO2/) | Firmware base del XIAO RP2350 |
| **Python 3.12+** | ≥ 3.12 | [python.org](https://python.org) | Ejecutar pruebas unitarias sin hardware |
| **Google Chrome / Firefox** | Actual | — | Simulación en Wokwi |
| **VS Code** (opcional) | ≥ 1.85 | [code.visualstudio.com](https://code.visualstudio.com) | Editor alternativo con resaltado MicroPython |

### Hardware (Jaguar lo provee — verificar al llegar)

| Componente | Cantidad | Especificación | ¿Para qué lo uso? |
|---|---|---|---|
| Seeed XIAO RP2350 | 1 | RP2350 dual-core 150MHz | MCU principal |
| Cable USB-C | 1 | USB-C a USB-A o USB-C | Conectar XIAO a laptop |
| TB6612FNG (módulo) | 1 | SparkFun o DFRobot breakout | Puente H actuador |
| FIT0803 (actuador) | 1 | 5V / 128N / 10mm | Abre/cierra compuertas |
| NTC TT05-10KC8 | 2 | 10kΩ @ 25°C | Sensores temperatura |
| Protoboard 830p | 1 | Full-size | Montaje del circuito |
| Cables Dupont | ≥ 20 | M-M y M-F | Conexiones |
| Resistores | varios | 10kΩ (×4), 1kΩ (×3), 100Ω (×1) | Divisores y protecciones |
| Condensadores | varios | 100nF (×2) | Filtros ADC |
| DIP switch 3p | 1 | Through-hole | Configuración setpoint |
| Multímetro | 1 | Cualquier digital | Verificar tensiones y continuidad |

### Herramientas físicas

| Herramienta | ¿Imprescindible? | Uso |
|---|---|---|
| Multímetro digital | ✅ Sí | Verificar 3.3V, 5V, señales GPIO |
| Pinzas para Dupont | Opcional | Ajustar cables en protoboard |
| Etiquetas / masking tape | Recomendado | Marcar cables por color/función |

---

## 📌 Mapa de GPIOs — Referencia Rápida

```
┌─────────────────────────────────────────────────────────────┐
│              MAPA DE GPIOS — FIRMWARE main.py               │
├──────────────┬──────────────┬──────────────┬────────────────┤
│ Señal        │ GPIO Lógico  │ Tipo         │ Conectar a     │
├──────────────┼──────────────┼──────────────┼────────────────┤
│ TEMP_INT     │ GPIO26/ADC0  │ Entrada ADC  │ Divisor NTC1   │
│ TEMP_EXT     │ GPIO27/ADC1  │ Entrada ADC  │ Divisor NTC2   │
│ SW1          │ GPIO6        │ Entrada dig. │ DIP switch p1  │
│ SW2          │ GPIO7        │ Entrada dig. │ DIP switch p2  │
│ SW3          │ GPIO0        │ Entrada dig. │ DIP switch p3  │
│ AIN1         │ GPIO2        │ Salida dig.  │ TB6612 AIN1    │
│ AIN2         │ GPIO1        │ Salida dig.  │ TB6612 AIN2    │
│ MOTOR_EN     │ GPIO3        │ Salida dig.  │ TB6612 STBY    │
│ VENT         │ GPIO4        │ Salida dig.  │ LED/MOSFET     │
└──────────────┴──────────────┴──────────────┴────────────────┘
```

> ⚠️ **XIAO RP2350**: los GPIO numbers son los mismos que en Pi Pico, pero el pad físico en el PCB del XIAO es diferente. Consulta `hardware/pin_mapping.md` antes de conectar.

---

## 🧠 Lógica del Sistema — Resumen

```
SI  TEMP_INT > TEMP_EXT
AND TEMP_INT > setpoint (DIP switch)
→   Abrir compuertas (motor FWD 1.6s) → Encender ventilador

SI  TEMP_INT ≤ TEMP_EXT
O   TEMP_INT ≤ (setpoint − 2°C)      ← histéresis anti-chattering
→   Apagar ventilador → Cerrar compuertas (motor REV 1.6s)

SI  cualquier sensor NTC inválido
→   VEN=OFF + Motor=STOP → SAFE (reintento cada 5s)
```

### Setpoints DIP Switch

| SW3 | SW2 | SW1 | Setpoint |
|-----|-----|-----|----------|
| 0   | 0   | 0   | 40°C     |
| 0   | 0   | 1   | **45°C** ← predeterminado |
| 0   | 1   | 0   | 50°C     |
| 0   | 1   | 1   | 55°C     |
| 1   | 0   | 0   | 60°C     |
| 1   | 0   | 1   | 65°C     |
| 1   | 1   | 0   | 70°C     |
| 1   | 1   | 1   | 75°C     |

---

## 🚀 Instrucciones de Flasheo — XIAO RP2350

### Paso 1 — Instalar MicroPython en el XIAO

```
1. Descarga el .uf2 de MicroPython para RP2350:
   https://micropython.org/download/RPI_PICO2/

2. Mantén presionado el botón BOOT del XIAO

3. Conecta el cable USB mientras sigues presionando BOOT

4. Suelta BOOT — aparece una unidad USB llamada "RPI-RP2"

5. Arrastra el archivo .uf2 a esa unidad

6. El XIAO se reinicia solo — ya tiene MicroPython ✅
```

### Paso 2 — Subir el firmware

```
En Thonny IDE:
1. Menú: Run → Configure interpreter
2. Seleccionar: MicroPython (Raspberry Pi Pico)
3. Puerto: el que aparezca (COMx en Windows, /dev/ttyACM0 en Linux/Mac)
4. Abrir firmware/main.py
5. Botón "Upload to /" o F5 para ejecutar directo
6. Ver salida en la terminal de Thonny
```

### Salida esperada en consola

```
============================================================
  Jaguar de México — Extracción de Aire / Telecomunicaciones
  Firmware v1.0 | MicroPython | GPIO RP2040 / RP2350
============================================================
[INIT] Sistema iniciado. Setpoint = 45°C
[IDLE          ] T_INT= +28.50°C | T_EXT= +25.10°C | SP=45°C | VEN=OFF
```

---

## 🧪 Ejecutar Pruebas Unitarias (sin hardware)

```bash
# Requiere Python 3.12+ en tu laptop
cd firmware
python3 test_firmware.py

# Salida esperada:
# ======================================================================
# TOTAL: 52 pruebas | PASARON: 52 | FALLARON: 0 | ERRORES: 0
# ======================================================================
```

---

## 🔗 Recursos de Referencia

| Recurso | URL |
|---|---|
| Simulación Wokwi | https://wokwi.com/projects/468207977283145729 |
| XIAO RP2350 Pinout | https://wiki.seeedstudio.com/xiao-rp2350-gpio/ |
| MicroPython RP2350 | https://micropython.org/download/RPI_PICO2/ |
| Thonny IDE | https://thonny.org |
| Datasheet TB6612FNG | https://toshiba.semicon-storage.com/ |
| Datasheet FIT0803 | https://www.dfrobot.com/product-1833.html |
| Jaguar de México | https://www.jaguar.mx |

---

## 📄 Licencia

Documento de uso exclusivo para la evaluación técnica de la vacante ISE Jr.  
© Jaguar de México S.A. de C.V. 2026 — Carlos Eduardo Flores Ramírez
