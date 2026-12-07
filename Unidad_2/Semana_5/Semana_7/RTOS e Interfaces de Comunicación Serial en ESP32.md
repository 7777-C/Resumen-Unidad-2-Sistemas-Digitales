# Sistemas Digitales · Semana 7: RTOS e Interfaces de Comunicación Serial en ESP32

Este resumen unifica los conceptos de **FreeRTOS** (Sistema Operativo de Tiempo Real) y las **interfaces de comunicación serial (UART, I2C y SPI)** aplicados al microcontrolador **ESP32**.

---

## Parte 1: FreeRTOS y Arquitectura Embebida en ESP32

### 1. ¿Qué es un RTOS?
* **Real-Time Operating System:** Un sistema operativo ligero para microcontroladores donde lo urgente se atiende **primero y a tiempo (determinista)**. No busca ser más rápido en promedio, sino **predecible**.
* **Superloop (`setup()`/`loop()`) vs. RTOS:**
  * *Superloop:* Todo corre en fila; `delay()` bloquea todo el programa, no hay prioridades y es difícil de escalar. El orden del código decide qué va primero.
  * *RTOS:* Divide el programa en **Tareas (Tasks)** independientes. Usa `vTaskDelay()` (espera sin bloquear las demás tareas) y un **Planificador (Scheduler)** que asigna el procesador según **prioridades** (número más alto = mayor prioridad).

### 2. Arquitectura Dual-Core del ESP32
FreeRTOS viene incluido de forma nativa y gestiona los dos núcleos iguales del ESP32:
* **Core 0 (`PRO_CPU`):** Encargado de protocolos inalámbricos (Wi-Fi, Bluetooth) y tareas del sistema.
* **Core 1 (`APP_CPU`):** Ejecuta la aplicación del usuario (`loopTask = setup() + loop()`).
* *Funciones clave:* `xTaskCreate()` (el RTOS elige el núcleo) y `xTaskCreatePinnedToCore(..., 0 o 1)` (fija la tarea a un núcleo específico).

### 3. Estados de una Tarea y Sincronización
* **Estados:**
  1. **Running:** Usando la CPU en ese instante.
  2. **Ready:** Lista para ejecutarse, esperando su turno.
  3. **Blocked:** Esperando un evento o tiempo (ej. `vTaskDelay()`).
  4. **Suspended:** Pausada explícitamente hasta que otra tarea la reactive.
* **Memoria de pila (Stack):** Espacio privado (LIFO) asignado a cada tarea.
* **Colas (Queues):** Permiten pasar datos de forma segura (orden FIFO) entre tareas (`xQueueCreate`, `xQueueSend`, `xQueueReceive`).
* **Mutex (Exclusión Mutua):** Mecanismo de "llave" (`xSemaphoreTake` / `xSemaphoreGive`) para evitar que dos tareas usen un mismo bus (I2C, SPI, UART) al mismo tiempo y corrompan los datos.

---

## Parte 2: Fundamentos de Comunicación Serial

* **Niveles lógicos (ESP32):** $3,3\text{ V} = 1$ lógico (alto), $0\text{ V} = 0$ lógico (bajo).
* **Bit y Byte:** Un byte son 8 bits. **MSB** es el bit más significativo ($b_7$) y **LSB** el menos significativo ($b_0$).
* **GND común (Obligatorio):** Dos dispositivos que se comunican deben compartir tierra ($0\text{ V}$) para tener la misma referencia de voltaje.
* **Paralela vs. Serial:** La paralela envía 8 bits a la vez (gasta muchos pines); la serial envía 1 bit detrás de otro por un mismo cable (ideal para el ESP32).
* **Síncrono vs. Asíncrono:**
  * *Síncrono:* Usa un cable de reloj para marcar cuándo leer cada bit (ej. **I2C, SPI**).
  * *Asíncrono:* Sin cable de reloj; ambos lados acuerdan la velocidad previamente (ej. **UART**).
* **Baudios y tiempo de bit:** $\text{Tiempo de bit} = \frac{1}{\text{baudios}}$ (ej. a $9600\text{ bps}$, cada bit dura $\approx 104\ \mu\text{s}$; a $115200\text{ bps}$, $\approx 8,7\ \mu\text{s}$).
* **Sentido de comunicación:**
  * *Simplex:* Un solo sentido.
  * *Half-duplex:* Ambos sentidos, pero por turnos (ej. **I2C**).
  * *Full-duplex:* Ambos sentidos simultáneamente (ej. **UART, SPI**).
* **Componentes internos:** **TX** (transmisor), **RX** (receptor) y **Buffer** (memoria temporal donde esperan los bytes recibidos).

---

## Parte 3: Interfaces Seriales en Detalle

### 1. UART (*Universal Asynchronous Receiver-Transmitter*)
* **Conexión:** Punto a punto (solo 2 dispositivos). Se cruzan los cables: **TX $\rightarrow$ RX** y **RX $\leftarrow$ TX** (+ GND).
* **Trama estándar `8N1`:** 1 bit de inicio (`0`), 8 bits de datos (**LSB primero**), sin paridad (`N`), 1 bit de parada (`1`). En reposo la línea está en alto (`1`). Cada byte ocupa **10 bits** en el cable.
* **Lectura sin reloj:** Detecta la bajada del bit de inicio, espera medio tiempo de bit para posicionarse en el centro y muestrea cada tiempo de bit.
* **Cuidado de voltajes:** El ESP32 trabaja a **$3,3\text{ V}$**. Conectar directamente un Arduino UNO ($5\text{ V}$) o RS-232 ($\pm 15\text{ V}$) daña los pines; requiere divisor de voltaje o conversor de nivel.
* **Periféricos en ESP32:**
  * `UART0` (`Serial`): GPIO1 (TX) / GPIO3 (RX) — Reservado para Monitor Serie y carga de código (mediante el chip conversor USB-Serie como CP2102 o CH340).
  * `UART1` (`Serial1`): Pines por defecto chocan con la memoria Flash (GPIO9/10); siempre deben reasignarse.
  * `UART2` (`Serial2`): GPIO16 (RX2) / GPIO17 (TX2) — Libre para periféricos externos (GPS, GSM, otro MCU).

### 2. I2C (*Inter-Integrated Circuit*)
* **Conexión:** Bus compartido de 2 cables (+ GND), **no se cruzan**:
  * **SDA:** Datos bidireccionales.
  * **SCL:** Reloj generado siempre por el Maestro (*Controller*).
* **Drenaje abierto (*Open-Drain*) y Pull-up:** Los dispositivos solo pueden bajar la línea a $0\text{ V}$ o soltarla. Se requieren resistencias *pull-up* ($4,7\text{ k}\Omega$ a $10\text{ k}\Omega$) a $3,3\text{ V}$ para devolver la línea a `1` y evitar cortocircuitos.
* **Direcciones y Trama:**
  * Direcciones de **7 bits** (hasta ~112 dispositivos útiles en hexadecimal, ej. LCD `0x27` o `0x3F`, sensor `0x76`).
  * Secuencia: `START` $\rightarrow$ `Dirección (7 bits) + R/W` $\rightarrow$ `ACK` $\rightarrow$ `Dato (8 bits, MSB primero)` $\rightarrow$ `ACK/NACK` $\rightarrow$ `STOP`.
  * **ACK / NACK:** En el 9.º pulso de reloj, el receptor baja SDA (`0`) para confirmar recepción (**ACK**). Si queda en `1` (**NACK**), nadie respondió o finalizó la lectura. Cada byte ocupa **9 bits** en el cable.
  * **Regla del reloj:** SDA solo cambia cuando SCL está en bajo, y se lee cuando SCL está en alto (excepto en `START` y `STOP`).
* **En ESP32:** Pines por defecto **GPIO21 (SDA)** y **GPIO22 (SCL)** (reasignables por software). Velocidades típicas: $100\text{ kHz}$ (estándar) y $400\text{ kHz}$ (rápido). Limitado a distancias cortas por capacitancia del bus (máx. $400\text{ pF}$).

### 3. SPI (*Serial Peripheral Interface*)
* **Conexión:** Bus síncrono de alta velocidad (varios $\text{MHz}$) con **4 señales** (+ GND), **no se cruzan**:
  * **SCK:** Reloj (Maestro $\rightarrow$ Esclavo).
  * **MOSI (COPI):** Datos Maestro $\rightarrow$ Esclavo.
  * **MISO (CIPO):** Datos Esclavo $\rightarrow$ Maestro.
  * **CS / SS (*Chip Select*):** Selección individual por esclavo, activo en bajo ($0\text{ V}$). Si hay 3 esclavos, se usan $3\text{ cables compartidos} + 3\text{ CS} = 6\text{ pines}$.
* **Funcionamiento interno:** Dos registros de desplazamiento en anillo. En cada pulso de reloj se intercambia 1 bit simultáneamente (**Full-duplex real**, **MSB primero**). Para que el maestro lea datos, debe enviar un byte de relleno (`0x00` o `0xFF`) para generar pulsos de reloj.
* **Características:** **No tiene** direcciones, ni `ACK`, ni bits de inicio/parada (el encuadre lo marca la bajada y subida de `CS`).
* **Modos SPI:** Combinaciones de **CPOL** (polaridad del reloj en reposo: `0` o `1`) y **CPHA** (flanco de lectura: `0` primer flanco, `1` segundo flanco). El **Modo 0** (`CPOL=0, CPHA=0`) es el más común.
* **En ESP32:** `SPI0` y `SPI1` están ocupados por la memoria Flash interna (GPIO6–11 prohibidos). Se usan `SPI2 (HSPI)` y **`SPI3 (VSPI)`** (por defecto: `SCK=GPIO18`, `MISO=GPIO19`, `MOSI=GPIO23`, `CS=GPIO5`).

---

## Parte 4: Tabla Comparativa y Guía de Selección

| Criterio | UART | I2C | SPI |
| :--- | :--- | :--- | :--- |
| **Cables (sin GND)** | 2 (`TX`, `RX`) | 2 (`SDA`, `SCL`) | 3 + 1 `CS` por esclavo |
| **Sincronización** | Asíncrona (sin reloj) | Síncrona (`SCL`) | Síncrona (`SCK`) |
| **Sentido** | Full-duplex | Half-duplex | Full-duplex real |
| **Topología / Destino** | Punto a punto (2 equipos) | Bus por dirección (7 bits) | Bus por cable `CS` individual |
| **Confirmación (ACK)** | No | Sí (`ACK`/`NACK`) | No |
| **Orden de bits** | LSB primero | MSB primero | MSB primero |
| **Velocidad típica** | $9600 - 115200\text{ bps}$ | $100 - 400\text{ kHz}$ | Varios $\text{MHz}$ ($1 - 20+\text{ MHz}$) |
| **¿Se cruzan cables?** | **Sí** (`TX` $\rightarrow$ `RX`) | **No** (`SDA-SDA`, `SCL-SCL`) | **No** (`MOSI-MOSI`, `MISO-MISO`) |

### ¿Cuál interfaz elegir?
1. **Elige UART:** Para comunicar **dos equipos** entre sí (PC/Monitor Serie, módulos GPS, GSM, Bluetooth externo u otro microcontrolador).
2. **Elige I2C:** Cuando tienes **muchos dispositivos lentos y pocos pines libres** (sensores ambientales/inerciales, pantallas LCD con adaptador PCF8574, pantallas OLED, relojes RTC).
3. **Elige SPI:** Cuando **necesitas alta velocidad** y transferencia masiva de datos (tarjetas microSD, pantallas TFT a color, memorias Flash externas, lectores RFID).