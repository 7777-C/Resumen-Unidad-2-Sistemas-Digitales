# Resumen y Reflexión · Práctica AP5–AP6: Monitoreo de Temperatura con LM35 y LCD 16x2 (ESP32)

## 1. Resumen de la Práctica

La práctica consistió en diseñar, montar y programar un sistema embebido en un **ESP32 DevKit V1** para medir temperatura mediante un sensor analógico **LM35**, acondicionar digitalmente la señal, visualizarla en una pantalla **LCD 16x2 por I2C** y activar una alarma visual con **histéresis**, validando los resultados tanto en hardware físico como en simulaciones en **Wokwi**.

* **Adquisición analógica y escalado:** El sensor LM35 entrega una señal proporcional de $10\text{ mV}/^\circ\text{C}$ y se alimenta desde **VIN** ($\approx 5\text{ V}$). Mediante la atenuación `ADC_0db` y la función `analogReadMilliVolts()` en el pin **GPIO34**, se aprovecha mejor la resolución del ADC en rangos bajos de voltaje frente a atenuaciones mayores.
* **Muestreo y filtro de media móvil:** Se implementó un muestreo no bloqueante con `millis()` cada $100\text{ ms}$ ($10\text{ Hz}$, frecuencia adecuada según el teorema de Nyquist para variaciones térmicas ambientales) y un búfer circular de tamaño $N$ ($N=1$, $10$ y $30$) para suavizar fluctuaciones.
* **Bus I2C y visualización:** A través de un escáner I2C en **GPIO21 (SDA)** y **GPIO22 (SCL)** se identificó la dirección `0x27` del módulo adaptador **PCF8574T**. La pantalla LCD 16x2 se actualiza cada $500\text{ ms}$ sin emplear `lcd.clear()` dentro del bucle principal, evitando parpadeos y residuos de texto.
* **Control de alarma con histéresis:** El LED conectado en **GPIO19** (con resistencia limitadora de $330\ \Omega$) se activa al alcanzar o superar los $28\,^\circ\text{C}$ y se desactiva únicamente al descender a $26\,^\circ\text{C}$ o menos, manteniendo su estado previo entre ambos umbrales.

---

## 2. Lo que se Entendió en la Práctica

* **El compromiso del tamaño de ventana ($N$):** Aumentar el número de muestras $N$ reduce el ruido y estabiliza la lectura, pero introduce un retardo proporcional ante cambios bruscos de temperatura (por ejemplo, con $N=30$ y $T_s=100\text{ ms}$, la ventana abarca $\approx 3\text{ s}$). Seleccionar $N$ implica equilibrar estabilidad frente a rapidez de respuesta.
* **La utilidad práctica de la histéresis:** Utilizar un único umbral de comparación (como $27\,^\circ\text{C}$) provocaría que el LED parpadee o conmute erráticamente por el ruido natural de la señal. Establecer una banda muerta entre $26\,^\circ\text{C}$ y $28\,^\circ\text{C}$ garantiza estabilidad en el accionamiento.
* **Importancia de la validación modular:** Probar por separado cada bloque (LCD, escáner I2C, lectura del sensor y salida del LED) antes de integrar el sistema completo permitió aislar y corregir rápidamente fallos como la asignación incorrecta del pin GPIO del LED.

---

## 3. Reflexión

Más allá de lograr que un sensor mida temperatura o que un indicador se encienda, esta experiencia evidencia que el diseño de sistemas embebidos reales requiere **equilibrios de ingeniería**: configurar correctamente la atenuación del ADC para no perder precisión en señales pequeñas, dimensionar un filtro digital sin volver lento el sistema, evitar oscilaciones en los actuadores mediante histéresis y verificar cada componente de forma aislada antes de integrarlo. Asimismo, combinar montaje físico, simulación en Wokwi y criterios de sostenibilidad (como optimizar la frecuencia de muestreo o el uso de la retroiluminación) consolida una metodología ordenada, segura y confiable para el desarrollo de prototipos electrónicos.