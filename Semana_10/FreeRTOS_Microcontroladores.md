# Semana 10: Introducción a FreeRTOS y FreeRTOS para microcontroladores

## 1. Introducción

En los sistemas embebidos, un microcontrolador puede necesitar realizar
varias actividades, como leer sensores, controlar motores, actualizar
pantallas y enviar información. Cuando estas actividades deben
organizarse y ejecutarse de manera coordinada, se puede utilizar un
Sistema Operativo de Tiempo Real (RTOS).

FreeRTOS es una herramienta que permite administrar tareas y organizar
su ejecución en microcontroladores compatibles. En esta semana se
estudian sus conceptos básicos, componentes principales y aplicaciones
en proyectos embebidos.

## 2. ¿Qué es FreeRTOS?

FreeRTOS es un sistema operativo de tiempo real diseñado para sistemas
embebidos y microcontroladores. Permite organizar un programa en
diferentes tareas, asignar prioridades y coordinar la comunicación entre
ellas.

Está diseñado para trabajar en dispositivos con recursos limitados, por
lo que resulta útil en proyectos que necesitan realizar varias
actividades de manera organizada.

**Ejemplo:** Un dispositivo puede utilizar una tarea para leer la
temperatura, otra para mostrar el valor en una pantalla y una tercera
para controlar un ventilador.

## 3. ¿Para qué sirve FreeRTOS?

FreeRTOS permite:

-   Crear y administrar tareas.
-   Asignar prioridades a las tareas.
-   Organizar la ejecución mediante un planificador.
-   Establecer tiempos de espera y retrasos.
-   Intercambiar información mediante colas.
-   Coordinar tareas utilizando semáforos y mutex.
-   Utilizar temporizadores de software.
-   Dividir programas complejos en actividades más pequeñas.

## 4. Componentes principales de FreeRTOS

### 4.1. Kernel

Es el núcleo del sistema operativo. Se encarga de administrar las tareas
y proporcionar los mecanismos básicos de planificación y sincronización.

### 4.2. Tareas (Tasks)

Son unidades de ejecución que realizan actividades específicas dentro
del programa. FreeRTOS permite crear varias tareas y administrar su
ejecución.

**Ejemplo:** Una tarea puede leer un sensor mientras otra actualiza una
pantalla LCD.

### 4.3. Planificador (Scheduler)

Es el componente que decide qué tarea lista debe utilizar el procesador,
teniendo en cuenta las prioridades y los estados de las tareas.

### 4.4. Prioridades

Cada tarea puede tener una prioridad que determina su importancia frente
a otras tareas. En general, una tarea de mayor prioridad tiene
preferencia cuando está lista para ejecutarse.

### 4.5. Colas (Queues)

Son mecanismos que permiten intercambiar información entre tareas. Los
datos se envían a una cola y otra tarea puede recibirlos cuando los
necesite.

**Ejemplo:** Una tarea envía la temperatura medida a una cola y otra
tarea obtiene ese valor para mostrarlo en una pantalla.

### 4.6. Semáforos (Semaphores)

Permiten coordinar tareas y señalizar que ocurrió un evento. También
pueden utilizarse para controlar el acceso a determinados recursos.

### 4.7. Mutex

Es un mecanismo de exclusión mutua que protege los recursos compartidos.
Ayuda a evitar que varias tareas utilicen simultáneamente un mismo
recurso de forma conflictiva.

### 4.8. Temporizadores de software (Software Timers)

Permiten ejecutar una acción después de un tiempo determinado o de
manera periódica, sin necesidad de crear una tarea dedicada únicamente a
contar el tiempo.

## 5. Funcionamiento general de FreeRTOS

El funcionamiento de una aplicación con FreeRTOS puede organizarse de la
siguiente manera:

1.  Se inicializa el microcontrolador y los periféricos necesarios.
2.  Se crean las tareas que realizarán las diferentes actividades.
3.  Se asignan prioridades y se configuran los recursos necesarios.
4.  Se inicia el planificador.
5.  El planificador selecciona las tareas que pueden ejecutarse.
6.  Las tareas realizan su trabajo, esperan eventos o se bloquean
    durante determinados intervalos.
7.  Las tareas intercambian información y se sincronizan cuando es
    necesario.

Una tarea no tiene que utilizar permanentemente el procesador. Puede
esperar un evento o un tiempo determinado para permitir que otras tareas
se ejecuten.

## 6. FreeRTOS en microcontroladores

Un microcontrolador es un circuito integrado que contiene un procesador,
memoria y periféricos, y que está diseñado para controlar dispositivos
electrónicos.

FreeRTOS puede ejecutarse en microcontroladores compatibles para
organizar distintas actividades dentro de un mismo proyecto.

Algunos ejemplos de plataformas utilizadas en proyectos embebidos son:

-   ESP32.
-   Algunas familias de microcontroladores STM32.
-   Microcontroladores de la familia AVR, dependiendo del modelo y los
    recursos disponibles.
-   Otras plataformas compatibles con FreeRTOS.

La compatibilidad depende de la arquitectura, el soporte disponible y
los recursos del dispositivo.

## 7. Recursos que se deben considerar en un microcontrolador

### 7.1. Memoria RAM

Cada tarea necesita memoria para almacenar su información de ejecución y
su pila (stack). Por eso es importante controlar la cantidad de tareas y
el tamaño de sus pilas.

### 7.2. Procesador

La capacidad de procesamiento limita la cantidad y complejidad de las
actividades que puede realizar el microcontrolador.

### 7.3. Temporización

Las tareas deben diseñarse considerando la frecuencia con la que se
ejecutan y los tiempos máximos de respuesta que requiere el sistema.

### 7.4. Periféricos

Se deben administrar correctamente los sensores, motores, pantallas,
puertos de comunicación y demás componentes conectados al
microcontrolador.

### 7.5. Consumo energético

En dispositivos que funcionan con baterías puede ser necesario reducir
el consumo de energía mediante el uso adecuado de los modos de bajo
consumo y los tiempos de espera.

### 7.6. Recursos compartidos

Cuando varias tareas utilizan un mismo periférico o dato, es necesario
coordinar su acceso para evitar conflictos.

## 8. Ejemplo práctico: monitoreo de temperatura con FreeRTOS

Imaginemos un sistema que utiliza un ESP32, un sensor de temperatura,
una pantalla LCD y un ventilador.

El programa puede dividirse en tres tareas:

  -----------------------------------------------------------------------
  Tarea                               Función
  ----------------------------------- -----------------------------------
  Tarea 1: Lectura                    Obtiene la temperatura del sensor.

  Tarea 2: Visualización              Muestra la temperatura en la
                                      pantalla LCD.

  Tarea 3: Control                    Compara la temperatura con un
                                      límite y activa o desactiva el
                                      ventilador.
  -----------------------------------------------------------------------

### Funcionamiento

1.  La tarea de lectura obtiene el valor del sensor.
2.  El valor medido se envía mediante una cola.
3.  La tarea de visualización recibe el dato y lo muestra en la
    pantalla.
4.  La tarea de control utiliza la temperatura para decidir si activa el
    ventilador.
5.  El planificador administra la ejecución de las tareas según sus
    estados y prioridades.

Esta organización permite separar las responsabilidades y facilita
modificar o mantener cada parte del programa.

## 9. Ventajas de utilizar FreeRTOS

-   Permite dividir un programa en tareas independientes.
-   Facilita organizar actividades concurrentes.
-   Ofrece mecanismos de comunicación y sincronización.
-   Permite asignar prioridades a las tareas.
-   Está diseñado para sistemas con recursos limitados.
-   Facilita el mantenimiento y la ampliación de los proyectos cuando se
    utiliza correctamente.

## 10. Dificultades y consideraciones

-   **Uso de memoria:** cada tarea necesita memoria, por lo que crear
    demasiadas tareas puede agotar los recursos.
-   **Prioridades incorrectas:** una mala asignación puede retrasar
    actividades importantes.
-   **Bloqueos:** el uso inadecuado de recursos compartidos puede
    impedir que una tarea continúe.
-   **Condiciones de carrera:** pueden aparecer cuando varias tareas
    acceden y modifican datos compartidos sin coordinación.
-   **Consumo del procesador:** una tarea que ocupa el procesador
    continuamente puede afectar a las demás.
-   **Pruebas:** es necesario comprobar los tiempos de respuesta, el uso
    de memoria y el funcionamiento general.

Utilizar FreeRTOS no garantiza automáticamente que todas las tareas
cumplan sus plazos. El resultado depende del diseño del sistema, las
prioridades, los recursos disponibles y las pruebas realizadas.

## 11. Buenas prácticas al trabajar con FreeRTOS

1.  Asignar una función específica a cada tarea.
2.  Evitar crear tareas innecesarias.
3.  Definir prioridades de acuerdo con la importancia de cada actividad.
4.  Utilizar colas para intercambiar datos entre tareas cuando sea
    conveniente.
5.  Proteger los recursos compartidos mediante mecanismos adecuados.
6.  Controlar el tamaño de las pilas y el uso de memoria.
7.  Evitar que una tarea consuma el procesador sin necesidad.
8.  Probar cada tarea antes de integrar el sistema completo.
9.  Verificar el comportamiento ante errores y eventos inesperados.

## 12. Preguntas de repaso

**1. ¿Qué es FreeRTOS?**

Es un sistema operativo de tiempo real diseñado para sistemas embebidos
y microcontroladores, que permite organizar y administrar diferentes
tareas.

**2. ¿Cuál es la función del kernel?**

Administrar las tareas y proporcionar los mecanismos básicos de
planificación y sincronización.

**3. ¿Qué es una tarea en FreeRTOS?**

Es una unidad de ejecución que realiza una actividad específica dentro
del programa.

**4. ¿Para qué sirve el scheduler?**

Para seleccionar qué tarea lista debe ejecutarse en el procesador.

**5. ¿Para qué se utilizan las colas?**

Para intercambiar información entre diferentes tareas.

**6. ¿Cuál es la función de los semáforos?**

Coordinar tareas y señalizar eventos o controlar el acceso a
determinados recursos.

**7. ¿Qué diferencia existe entre un semáforo y un mutex?**

Un semáforo se utiliza principalmente para señalización y coordinación;
un mutex se utiliza para proteger el acceso exclusivo a un recurso
compartido.

**8. ¿Qué función tienen los temporizadores de software?**

Permiten ejecutar acciones después de un tiempo determinado o de manera
periódica.

**9. ¿Qué recursos debe considerar FreeRTOS en un microcontrolador?**

Memoria RAM, capacidad del procesador, temporización, periféricos y
consumo energético.

**10. ¿FreeRTOS garantiza que todas las tareas cumplan sus plazos?**

No. Es necesario diseñar correctamente las tareas, asignar prioridades y
comprobar el comportamiento temporal del sistema.

## 13. Conclusión

FreeRTOS es una herramienta importante para desarrollar sistemas
embebidos porque permite organizar diferentes actividades mediante
tareas, prioridades y mecanismos de comunicación. Su utilización en
microcontroladores facilita la creación de proyectos que necesitan leer
sensores, controlar actuadores y actualizar dispositivos de salida de
manera coordinada. Sin embargo, es necesario administrar correctamente
la memoria, el procesador y los recursos compartidos para conseguir un
funcionamiento estable y cumplir los tiempos requeridos.

## 14. Ideas clave para recordar

-   FreeRTOS es un sistema operativo de tiempo real para sistemas
    embebidos.
-   El kernel administra las funciones principales del sistema.
-   Las tareas realizan actividades específicas.
-   El scheduler selecciona qué tarea se ejecuta.
-   Las prioridades determinan la preferencia de ejecución.
-   Las colas permiten intercambiar información.
-   Los semáforos ayudan a coordinar tareas.
-   Los mutex protegen recursos compartidos.
-   Los temporizadores de software permiten programar acciones
    temporales.
-   La memoria y la capacidad del microcontrolador deben considerarse al
    diseñar el proyecto.
