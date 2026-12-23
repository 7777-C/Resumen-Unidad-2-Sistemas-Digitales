# Semana 8: Real Time Operating Systems (RTOS) y desarrollo de proyectos embebidos

## 1. Introducción a los sistemas embebidos

Un sistema embebido es un sistema electrónico que combina hardware y
software para realizar una función específica. Se encuentra integrado
dentro de dispositivos como electrodomésticos, automóviles, equipos
médicos y sistemas de seguridad.

**Ejemplo:** Un sistema de alarma recibe información de sensores y
activa una sirena cuando detecta movimiento.

### Características principales

-   Realizan funciones específicas.
-   Trabajan con recursos limitados de memoria y procesamiento.
-   Interactúan con sensores y actuadores.
-   Deben funcionar de manera estable y confiable.
-   Pueden necesitar respuestas en tiempos determinados.

## 2. ¿Qué es un RTOS?

Un RTOS (Real Time Operating System) o Sistema Operativo de Tiempo Real
es un software que administra los recursos de un dispositivo y organiza
la ejecución de diferentes tareas.

Su principal objetivo es garantizar que las actividades respondan dentro
de los tiempos establecidos. No se caracteriza únicamente por ser
rápido, sino por ofrecer respuestas predecibles.

**Ejemplo:** Un sistema de control de temperatura debe leer los datos de
un sensor y activar un ventilador cuando se supera una temperatura
determinada.

## 3. Características de un RTOS

-   **Determinismo:** permite obtener respuestas predecibles.
-   **Multitarea:** organiza varias actividades dentro del dispositivo.
-   **Prioridades:** establece qué tareas tienen mayor importancia.
-   **Planificación:** determina qué tarea debe ejecutarse.
-   **Sincronización:** coordina las actividades que comparten recursos.
-   **Comunicación:** permite intercambiar información entre tareas.
-   **Tiempo de respuesta:** busca cumplir los tiempos establecidos.

## 4. Tipos de sistemas de tiempo real

Existen tres tipos principales:

  -----------------------------------------------------------------------
  Tipo                    Descripción             Ejemplo
  ----------------------- ----------------------- -----------------------
  Hard Real-Time          No cumplir el tiempo    Sistemas de control
                          establecido puede       aeronáutico.
                          provocar una falla      
                          grave.                  

  Soft Real-Time          Los retrasos afectan la Reproducción
                          calidad, pero no        multimedia.
                          provocan necesariamente 
                          una falla total.        

  Firm Real-Time          Los resultados que      Procesamiento periódico
                          llegan tarde pierden su de información.
                          utilidad.               
  -----------------------------------------------------------------------

## 5. Diferencia entre RTOS y un sistema operativo convencional

  -----------------------------------------------------------------------
  RTOS                                Sistema operativo convencional
  ----------------------------------- -----------------------------------
  Prioriza los tiempos de respuesta.  Prioriza el rendimiento general y
                                      la experiencia del usuario.

  Busca respuestas predecibles.       No garantiza tiempos específicos de
                                      respuesta.

  Se utiliza frecuentemente en        Se utiliza en computadoras y
  sistemas embebidos.                 dispositivos generales.

  Administra tareas con prioridades   Administra aplicaciones y procesos
  temporales.                         generales.
  -----------------------------------------------------------------------

## 6. ¿Qué es un proyecto embebido?

Un proyecto embebido consiste en desarrollar un sistema electrónico que
combina componentes físicos y programación para cumplir una función
determinada.

Sus elementos principales son:

-   **Microcontrolador:** procesa la información y controla el sistema.
-   **Sensores:** reciben información del entorno.
-   **Actuadores:** realizan acciones físicas.
-   **Software:** contiene las instrucciones del dispositivo.
-   **Alimentación:** proporciona energía al circuito.

## 7. Etapas del desarrollo de proyectos embebidos

1.  **Identificación del problema:** determinar qué necesidad se quiere
    resolver.
2.  **Análisis de requisitos:** establecer las funciones que tendrá el
    sistema.
3.  **Selección del hardware:** elegir el microcontrolador, sensores y
    actuadores.
4.  **Diseño del software:** desarrollar la programación del
    dispositivo.
5.  **Implementación:** integrar los componentes físicos y el código.
6.  **Pruebas:** verificar que el sistema funcione correctamente.
7.  **Documentación:** registrar el funcionamiento y los resultados.

## 8. Ejemplo práctico: sistema de monitoreo de temperatura

Un sistema de monitoreo de temperatura permite medir la temperatura del
ambiente y mostrarla en una pantalla.

Su funcionamiento es el siguiente:

1.  El sensor LM35 mide la temperatura.
2.  El microcontrolador ESP32 recibe los datos.
3.  El programa procesa la información.
4.  La pantalla LCD muestra el valor obtenido.
5.  Si se supera un límite establecido, se puede activar un ventilador.

Este proyecto demuestra cómo se relacionan el hardware y el software en
un sistema embebido.

## 9. Preguntas de repaso

**1. ¿Qué es un sistema embebido?**

Es un sistema electrónico que combina hardware y software para realizar
una función específica.

**2. ¿Qué significa RTOS?**

Real Time Operating System, que significa Sistema Operativo de Tiempo
Real.

**3. ¿Cuál es el objetivo principal de un RTOS?**

Administrar las tareas y garantizar respuestas predecibles dentro de los
tiempos establecidos.

**4. ¿Qué es el determinismo?**

Es la capacidad de ofrecer respuestas predecibles en el tiempo.

**5. ¿Cuál es la diferencia entre Hard Real-Time y Soft Real-Time?**

En Hard Real-Time incumplir un plazo puede provocar una falla grave; en
Soft Real-Time los retrasos afectan principalmente la calidad del
servicio.

**6. ¿Qué elementos forman un sistema embebido?**

Microcontrolador, sensores, actuadores, software y alimentación.

## 10. Conclusión

Los sistemas embebidos permiten desarrollar dispositivos electrónicos
capaces de realizar funciones específicas mediante la integración de
hardware y software. Los sistemas operativos de tiempo real (RTOS)
facilitan la organización de las actividades del dispositivo,
priorizando que las tareas respondan dentro de los tiempos establecidos.
Estos conocimientos son fundamentales para desarrollar proyectos
embebidos confiables y eficientes.
