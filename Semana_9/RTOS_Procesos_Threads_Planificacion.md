# Semana 9: Sistemas Operativos de Tiempo Real (RTOS), procesos, threads y conceptos de planificación

## 1. Introducción

En los sistemas embebidos, un dispositivo puede necesitar realizar
varias actividades, como leer sensores, actualizar una pantalla,
controlar motores o enviar información. Para organizar estas actividades
se utilizan los Sistemas Operativos de Tiempo Real (RTOS).

Para comprender su funcionamiento es importante conocer los conceptos de
proceso, hilo (thread), tarea y planificación. Estos conceptos explican
cómo se ejecutan los programas y cómo se distribuye el tiempo del
procesador entre diferentes actividades.

## 2. ¿Qué es un proceso?

Un proceso es un programa que se encuentra en ejecución. Cuenta con su
propio contexto de ejecución y con recursos que necesita para funcionar,
como memoria y datos.

En los sistemas operativos convencionales, cada proceso puede tener un
espacio de memoria independiente de los demás.

**Ejemplo:** Cuando se abre un navegador en una computadora, el sistema
operativo crea un proceso para ejecutarlo.

En microcontroladores que utilizan un RTOS, el funcionamiento suele
organizarse principalmente mediante tareas, en lugar de utilizar
procesos como los sistemas operativos de propósito general.

## 3. ¿Qué es un thread o hilo?

Un thread o hilo es una secuencia de ejecución dentro de un programa. Un
proceso puede contener uno o varios hilos que comparten determinados
recursos, pero cada hilo mantiene su propio estado de ejecución.

**Ejemplo:** Un programa puede utilizar un hilo para recibir información
y otro para procesarla.

Los hilos permiten organizar diferentes actividades que pueden
ejecutarse de forma concurrente.

## 4. ¿Qué es una tarea (Task)?

Una tarea es una unidad de ejecución administrada por un Sistema
Operativo de Tiempo Real. En FreeRTOS, las aplicaciones se organizan
principalmente mediante tareas.

Cada tarea puede encargarse de una actividad específica y el
planificador decide cuándo puede utilizar el procesador.

**Ejemplo:** En un sistema de monitoreo se pueden crear tareas para:

-   Leer la temperatura de un sensor.
-   Mostrar los datos en una pantalla LCD.
-   Controlar el encendido de un ventilador.
-   Enviar información mediante Wi-Fi.

## 5. Diferencias entre proceso, thread y tarea

  -----------------------------------------------------------------------
  Concepto                            Descripción
  ----------------------------------- -----------------------------------
  Proceso                             Programa en ejecución que dispone
                                      de recursos y contexto propios.

  Thread o hilo                       Flujo de ejecución dentro de un
                                      proceso. Puede compartir recursos
                                      con otros hilos del mismo proceso.

  Task o tarea                        Unidad de ejecución administrada
                                      por un RTOS, como FreeRTOS.
  -----------------------------------------------------------------------

Aunque están relacionados, estos conceptos no son exactamente iguales.
Su uso y definición pueden variar según el sistema operativo.

## 6. Estados de una tarea

Durante su funcionamiento, una tarea puede pasar por diferentes estados:

-   **Running (ejecutando):** la tarea está utilizando el procesador.
-   **Ready (lista):** la tarea está preparada para ejecutarse, pero
    espera que el planificador le asigne el procesador.
-   **Blocked (bloqueada):** la tarea espera un evento, un recurso o que
    transcurra un tiempo determinado.
-   **Suspended (suspendida):** la tarea permanece detenida hasta que
    otra parte del programa la reactive.

**Ejemplo:** Una tarea que lee un sensor cada segundo puede quedar
bloqueada durante el tiempo de espera. Mientras tanto, el procesador
puede ejecutar otra tarea.

## 7. ¿Qué es la planificación (Scheduling)?

La planificación es el mecanismo que utiliza un sistema operativo para
decidir qué tarea o hilo debe ejecutarse y cuándo debe utilizar el
procesador.

El componente encargado de tomar esta decisión se denomina planificador
o scheduler.

En un RTOS, la planificación permite organizar las tareas de acuerdo con
sus prioridades, estados y necesidades de tiempo.

## 8. Conceptos principales de planificación

### 8.1. Prioridad

Es el nivel de importancia asignado a una tarea. En muchos RTOS, cuando
varias tareas están listas, se ejecuta primero la que tiene mayor
prioridad.

**Ejemplo:** Una tarea encargada de controlar un sistema de seguridad
puede tener mayor prioridad que una tarea que actualiza información
secundaria en una pantalla.

### 8.2. Planificación preventiva (Preemptive Scheduling)

Es un tipo de planificación que permite interrumpir una tarea para
ejecutar otra de mayor prioridad que se encuentre lista.

**Ejemplo:** Si una tarea está actualizando una pantalla y aparece una
tarea de mayor prioridad que debe atender una señal de emergencia, el
sistema puede interrumpir la primera para ejecutar la segunda.

### 8.3. Planificación cooperativa (Cooperative Scheduling)

En este tipo de planificación, una tarea continúa utilizando el
procesador hasta que cede voluntariamente su ejecución o se bloquea,
permitiendo que otra tarea pueda ejecutarse.

**Ejemplo:** Una tarea termina de procesar los datos y después cede el
procesador para que se ejecute otra actividad.

### 8.4. Cambio de contexto (Context Switch)

Es el proceso mediante el cual el sistema deja de ejecutar una tarea y
comienza a ejecutar otra. Para realizarlo, guarda el estado necesario de
la tarea anterior y recupera el de la siguiente.

Este mecanismo permite alternar la ejecución de diferentes tareas.

### 8.5. Tick del sistema (System Tick)

Es una interrupción periódica utilizada por muchos RTOS para llevar el
control del tiempo. Permite gestionar retrasos, esperas y
temporizadores.

### 8.6. Latencia

Es el tiempo que transcurre desde que ocurre un evento hasta que el
sistema comienza a responder.

En los sistemas de tiempo real es importante reducir y controlar la
latencia para atender los eventos oportunamente.

### 8.7. Deadline o plazo

Es el tiempo límite en el que una tarea debe completar su ejecución.

**Ejemplo:** Si un sistema debe procesar una señal antes de un límite
establecido, terminar después de ese plazo puede provocar un
funcionamiento incorrecto.

## 9. Comunicación y sincronización entre tareas

En un sistema multitarea, varias tareas pueden necesitar compartir
información o utilizar un mismo recurso. Para evitar conflictos se
utilizan mecanismos de comunicación y sincronización.

### 9.1. Colas (Queues)

Son estructuras que permiten enviar y recibir datos entre tareas de
manera organizada.

**Ejemplo:** Una tarea lee la temperatura de un sensor y envía el valor
a una cola. Otra tarea recibe ese dato y lo muestra en una pantalla.

### 9.2. Semáforos (Semaphores)

Son mecanismos que permiten coordinar tareas mediante señales o
controlar el acceso a determinados recursos.

**Ejemplo:** Una tarea puede esperar una señal que indique que una
operación terminó antes de continuar.

### 9.3. Mutex

Es un mecanismo de exclusión mutua que permite proteger recursos
compartidos. Su objetivo es evitar que varias tareas accedan
simultáneamente a un recurso de manera conflictiva.

**Ejemplo:** Si dos tareas necesitan utilizar el mismo puerto de
comunicación, un mutex puede asegurar que solo una lo utilice a la vez.

### 9.4. Notificaciones de tareas

Permiten comunicar directamente a una tarea que ocurrió un evento o que
debe realizar una actividad.

**Ejemplo:** Una interrupción puede notificar a una tarea que llegaron
nuevos datos y que debe procesarlos.

## 10. Ejemplo práctico de planificación

Imaginemos un sistema embebido que realiza tres actividades:

  Tarea     Actividad                        Prioridad
  --------- -------------------------------- -----------
  Tarea A   Leer un sensor de temperatura.   Alta
  Tarea B   Actualizar la pantalla LCD.      Media
  Tarea C   Enviar datos por Wi-Fi.          Baja

Cuando las tres tareas están listas para ejecutarse, el planificador
puede dar preferencia a la tarea A por tener mayor prioridad.

Cuando la tarea A termina o queda bloqueada, el procesador puede
ejecutar la tarea B y posteriormente la tarea C, según sus estados y las
reglas de planificación.

Este mecanismo permite organizar las actividades y atender primero
aquellas que son más importantes.

## 11. Importancia de la planificación en un RTOS

La planificación es fundamental porque permite:

-   Organizar la ejecución de varias tareas.
-   Dar prioridad a las actividades más importantes.
-   Aprovechar mejor el tiempo del procesador.
-   Atender eventos dentro de los tiempos requeridos.
-   Evitar que una tarea retrase innecesariamente a las demás.
-   Mejorar la organización y el funcionamiento del sistema embebido.

Una planificación incorrecta puede provocar retrasos, bloqueos o
incumplimiento de los plazos establecidos.

## 12. Preguntas de repaso

**1. ¿Qué es un proceso?**

Es un programa en ejecución que dispone de recursos y un contexto
propio.

**2. ¿Qué es un thread o hilo?**

Es una secuencia de ejecución dentro de un proceso que puede compartir
recursos con otros hilos.

**3. ¿Qué es una tarea en FreeRTOS?**

Es una unidad de ejecución administrada por el RTOS que realiza una
actividad específica.

**4. ¿Cuál es la función del scheduler?**

Decidir qué tarea debe ejecutarse y cuándo debe utilizar el procesador.

**5. ¿Qué significa planificación preventiva?**

Es un tipo de planificación que permite interrumpir una tarea para
ejecutar otra de mayor prioridad.

**6. ¿Qué es un cambio de contexto?**

Es el proceso de pasar la ejecución de una tarea a otra, guardando y
recuperando sus estados.

**7. ¿Para qué sirven las colas?**

Para intercambiar información entre tareas de manera organizada.

**8. ¿Cuál es la función de un mutex?**

Proteger un recurso compartido para evitar accesos simultáneos
conflictivos.

**9. ¿Qué es la latencia?**

Es el tiempo que transcurre entre la ocurrencia de un evento y el inicio
de la respuesta del sistema.

**10. ¿Qué es un deadline?**

Es el tiempo límite en el que una tarea debe completar su ejecución.

## 13. Conclusión

Los procesos, hilos y tareas son conceptos fundamentales para comprender
cómo se ejecutan las actividades dentro de un sistema operativo. En los
RTOS, la planificación permite organizar estas actividades mediante
prioridades y estados de ejecución, determinando qué tarea utiliza el
procesador. Además, mecanismos como las colas, los semáforos y los mutex
facilitan la comunicación y sincronización entre tareas. Estos conceptos
permiten desarrollar sistemas embebidos más organizados y capaces de
responder dentro de los tiempos requeridos.
