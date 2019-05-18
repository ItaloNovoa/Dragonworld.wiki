# Escenarios de calidad

### Escenario de latencia

El sistema deberá diseñarse de forma que si a través del tiempo la cantidad de usuarios aumentase la disponibilidad y rendimiento no se vea altamente afectado


> **Fuente:** Jugador del sistema.
>
> **Estimulo:** Al iniciar juego dando click en el botón Play
>
> **Entorno:** Aplicación con un tráfico normal de máximo 30 usuarios.
>
> **Artefacto:** Página web
>
> **Respuesta:** No hay retardo excesivo al momento de responder peticiones.
>
> **Medida de la Respuesta:** tiempo bajo de respuesta a peticiones por recursos (menos de 4000 ms).

### Escenario de Disponibilidad

El sistema deberá facilitar una alta disponibilidad, el portal será accesible el 70% del tiempo.

> **Fuente:** Interacción de los usuarios con otros usuarios y con la aplicación
>
> **Estímulo:** Interacción de los usuarios dentro la pagina
>
> **Entorno:** Aplicación siendo probada con un pico de usuarios accediendo a diversas  Salas
>
> **Artefacto:** Salas dentro de la aplicación
>
> **Respuesta:** Recurso solicitado o aviso satisfactorio de error (400)
>
> **Medida de la Respuesta**: El sistema no muestra errores no planeados o manejados al usuario


### Escenario de Concurrencia:

“Los usuarios pueden interactuar con otros jugadores al mismo tiempo sin que ocurran fallos.”

> **Fuente:** Jugadores
>
> **Estímulo:** Acción de ataque y alimentación
>
> **Entorno:** Maquina bajo  éstas condiciones
> 
> **Artefacto:** Canvas del juego
>
> **Respuesta:** Se da respuesta a todas las peticiones del juego con la implementación de elementos concurrentes de forma en que no haya inconsistencias.
> 
>**Medida de la Respuesta:** Jugadores atacándose y consumiendo esferas al mismo tiempo con datos consisten

Condiciones : Un usuario con una red sin problemas de conexión con un delay de 5000 ms o menor y con un navegador compatible con la herramienta usada para el despliegue como se muestra en la lista de Navegadores Compatibles y unas condiciones minimas de la maquina como las siguientes:
- memoria mínimo de 2 GB de RAM
- internet con 5MB de velocidad de Internet
- Intel Core i3 4170 3.7GHz como mínimo
- sin necesidad de una Tarjeta gráfica independiente.

### Escenario de Usabilidad:

“Cualquier usuario podrá jugar fácilmente al ser un juego intuitivo”

>  **Fuente:** Jugador inexperto
> 
>  **Estímulo:** Un usuario jugando por primera vez
> 
>  **Entorno:** módulo de Juego, después de dar clic  en el botón Play
> 
>  **Respuesta:** Se especifican bien las instrucciones de juego al iniciar y tiene una estructura sencilla y fácil de  utilizar
> 
>  **Medida de la Respuesta:**  El numero de clics al iniciar el juego es menor a 4 sin contar el cambio de color. Obtiene al menos 50 puntos en menos de un minuto y en sus próximas partidas aumenta paulatinamente su puntaje


### Escenario de Adaptabilidad

“El juego podrá ser usado desde los navegadores más conocidos en sus versiones más resientes. Para mayor información de compatibilidad de exploradores leer: Navegadores compatibles.”

>  **Fuente:** Usuario que usa navegador que está en la lista de Navegadores compatibles
> 
>  **Estímulo:** Ingreso al juego desde cualquier explorador (incluido en la lista de abajo)
> 
> **Entorno:** Página web
> 
> **Respuesta:** El sistema permite jugar sin problemas de navegabilidad en los navegadores más usados por los usuarios ya que usa herramientas que no son funcionales en navegadores muy desactualizados.
> 
> **Medida de la Respuesta:** Pueden jugar usuarios que usan Opera, Vivaldi o UC Browser, los cuales son los navegadores menos usados de la lista de compatibles.
> 

#### Navegadores Compatibles:

• Firefox a partir de versión 51

• Chrome a partir de versión 9.0.597

• UC Browser a partir de versión 7.0.185.1002

• Opera a partir de versión 43

• Vivaldi a partir de versión 1.3.551.30

• Internet explorer 11.735.