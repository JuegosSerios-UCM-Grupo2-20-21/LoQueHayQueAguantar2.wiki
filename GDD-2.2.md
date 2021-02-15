# Lo Que Hay Que Aguantar 2
## Resumen
- **Género**: juego serio de aventura gráfica
- **Modos:** un jugador
- **Público Objetivo**: a partir de 13 años
- **Plataforma**: PC (teclado y ratón)
- **V2.2**
 
Desarrollado por [Ana Martín](https://github.com/anmartan), [Paula Martínez](https://github.com/pamart24) y [Stiven Arias](https://github.com/StAincrad) para la asignatura de Juegos Serios de la Universidad Complutense de Madrid.
 
## Descripción
Esta es la segunda parte del juego inicial [Lo que hay que aguantar](https://github.com/JuegosSerios-UCM-Grupo2-20-21/LoQueHayQueAguantar), un juego serio narrativo desarrollado por Paula Martínez, Ana Martín y Stiven Arias para la asignatura de Juegos Serios del grado de Desarrollo de videojuegos de la Universidad Complutense de Madrid.
 
En esta segunda parte, Alexis Fernández, la protagonista, se enfrenta a su primer día de trabajo. Tendrá que hacer frente a la presión de trabajar en un entorno mayormente masculino.
 
El juego está completamente desarrollado mediante [uAdventure](https://github.com/e-ucm/uAdventure/releases), una herramienta implementada en Unity para mejorar el desarrollo de juegos narrativos. 
 
## Versiones del documento
- Versión 1.0 12/01/2021
- Versión 2.0 07/12/2021
- Versión 2.1 10/12/2021
- Versión 2.2 14/02/2021
 
## 1. Jugabilidad
### 1.1. Mecánicas
- **Click izquierdo del ratón**: sirve para interactuar con el mundo. Esto incluye:
  - **Hablar con personas**: al clicar sobre ellas y después sobre el botón "Hablar".
  - **Interactuar con objetos**: al clicar sobre ellos y después sobre el botón "Inspeccionar".
  - **Moverse entre escenas**: al clicar sobre puertas o escaleras que estén desbloqueadas.
 
### 1.2. Dinámicas
#### 1.2.1. Objetivo principal

Al igual que en la primera parte de Lo que hay que aguantar, en este capítulo queremos exponer diversas situaciones machistas que se dan en el día a día. Una vez el jugador ha superado la entrevista de trabajo, en este título nos centramos más en el entorno social de la protagonista que en el laboral. 

Para ello, el jugador podrá escoger entre una serie de temas de conversación, donde aparecerán comentarios sexistas frecuentes en la sociedad actual. A lo largo de la conversación, el jugador puede escoger entre denunciar estos comentarios o ignorarlos. 

En general, el jugador puede escoger entre dos opciones: criticar las palabras de sus compañeros, o no hacerlo. Con esto, se puede intuir, de manera general, la actitud del jugador frente a estas cuestiones. 


### 1.2.2. Ganar/Perder
 
No existe un concepto de ganar o perder en este juego. Lo que se intenta desde el principio es exponer al jugador a una situación de sexismo, que vivirá en primera persona, y con una completa indefensión. 
 
Por tanto, la partida está pensada para que el jugador pueda llegar hasta el final, independientemente de sus elecciones.
 
### 1.3. Estética
Se usan elementos 2D que representan lo mejor posible la realidad.

### 1.4. Analíticas
La partida recoge datos generales sobre el tiempo de partida, el avance del jugador a lo largo de la partida y las respuestas que da sobre cada pregunta que se le hace.

A través de estas respuestas, podremos analizar, de una forma general, si el jugador tiene un comportamiento más o menos feminista. Existen dos caminos que el jugador puede tomar: responder a los comentarios sexistas, o callarse y soportarlos (o, incluso, apoyarlos). La contestación se guarda para poder analizarla después, y extraer conclusiones sobre el camino que ha seguido el jugador.

En un futuro, se podrían añadir más opciones de respuesta, para que estas analíticas fueran más fiables y se pudiesen extraer conclusiones más precisas.
 
## 2. Contenido
### 2.1. Personajes
 
- **La protagonista**: es el papel de la protagonista en la historia. Es controlada por el jugador. Es una recién graduada en el grado de Desarrollo de Videojuegos, ha superado la entrevista de trabajo y se va a enfrentar a su primer día como desarrolladora. A medida que pasa el día, su irritación crece, en la misma proporción que su ilusión desaparece.
 
Los personajes secundarios cobran una importancia vital en este juego. Es a través de ellos que se van a exponer todas las situaciones sexistas que vive la protagonista. Ninguno tiene nombre, ni es relevante para la historia. Junto a las ubicaciones de cada uno, se indican las situaciones que se quieren poner de manifiesto.
Están repartidos en dos grupos:
- **Grupo de Jonathan**: *Jonathan*,*Jason* y *Diego*
 
  - <a name = "Jony"></a>**Jonathan**: pese a su apariencia tranquila, Jonathan demuestra cierto baboseo por las mujeres, se le ve en la mirada. En ocasiones parece obsesionado por ellas, creyendo que necesitan ayuda constante llegando a situaciones de agobio y malestar. Es una buena persona, pero no entiende que las chicas pueden hacer las cosas por ellas mismas. Lleva 6 meses en la empresa y, de momento, lo que se dice de él son rumores. Es uno de los becarios en el sector de hardware.
 
  - **Jason**: representa el *orgullo de machito*. Es intimidador y materialista. Lleva un par de años en la empresa y parece un tipo serio. No le gusta que hurguen en sus asuntos y menos cuando se trata de una chica recién incorporada en la empresa. Su código es, según él, impecable y nunca comete un error. Se sienta en la misma que la protagonista y que Luis, a quien le tiene un poco de tirria.
 
  - **Diego**: es un dramático, constantemente piensa que el mundo le ataca, se lo toma todo a pecho y se ofende por todo. A menudo, recurre al victimismo para conseguir lo que quiere. Se lleva muy bien con Jason, pues comparten muchos ideales; ambos creen que el Feminismo no ayuda y lo único que van a conseguir es acabar con los hombres. Está implicado en el sistema de controles y cuenta con 1 año de experiencia en la empresa.
 
- **Grupo de Luis**: *Luis*,*Gloria* y *Anass*
 
- <a name = "luis_"></a>**Luis**: es el veterano de la mesa en la que se sienta la protagonista, lleva 5 años en la empresa y entiende bastante de programación. Alguna que otra vez se ha enfrentado a Jason, debido a que éste no deja que le digan nada sobre su código, a pesar de que tenga fallos. Se cree muy gracioso y, alguna que otra vez, suelta chistes de mal gusto, sobre todo cuando son machistas. Normalmente, es él quien se encarga de ayudar a los nuevos, pero su actitud condescendiente provoca que trate a los novatos con superioridad, pues piensa que éstos no saben muchas de las cosas, a pesar de que le digan que sí.
 
- **Gloria**: a pesar de ser mujer, no cree en el Machismo, piensa que es una excusa de aquellas mujeres feministas que no tienen otra cosa que hacer más que quejarse y vaguear; piensa que las mujeres deben verse impolutas y que si no se depilan son unas cochinas, que se quejan de los hombres porque no son capaces de encontrar novio. Pese a su ideología, es una persona trabajadora y competente en su trabajo. Al igual que la protagonista es nueva  en el trabajo.
 
- **Anass**: entiende el Feminismo como un concepto muy estereotipado, ya que, al contrario que Gloria, cree que aquellas mujeres que *no se comportan como debería hacer una feminista* no son feministas. Dice que entiende a las mujeres, ya que, como todos, él tiene una madre, además que convive con ella y la *ayuda* con la cocina y la limpieza de la casa los domingos. Al igual que Gloria y la protagonista, Anass es nuevo en el trabajo, solo que lleva un par de días más.
 
### 2.2. Historia y guión
 
Alexis Fernández, protagonista del capítulo anterior _**Lo que hay que aguantar**_, se enfrenta a su primer día de trabajo para la empresa de desarrollo donde la habían entrevistado. 
 
- **Escena 0**: es una escena donde se le pregunta al jugador respecto al final de la entrega anterior, para saber si empieza con un pensamiento interno o directamente en el lugar de trabajo.
 
  - **Si te cogieron**: empieza directamente en la entrada del edificio.
  - **Si no te cogieron/ya te llamarán**:  empieza en una escena en negro donde recibes una llamada para decirte que al final te cogen, por lo que, posteriormente, comienza la escena de la entrada del edificio.
 
- **Escena 1**: entrada al edificio. Solo se puede interactuar con la puerta para acceder al edificio.
 
- **Escena 2**: hall del edificio, donde se puede interactuar con las escaleras o con el portero; en cualquier caso, el portero te hablará y te dirá que qué quieres y quién eres. Luego, aparece _Baltasar Manjón_ el jefe, quien te llevará a tu puesto de trabajo.
 
- **Escena 3**: puesto de trabajo, donde Balta te introduce a la mesa donde vas a trabajar y te presenta a uno de tus nuevos compañeros [Luis](#luis_). Tras esta conversación, el jefe se va y llega el nuevo compañero, [Jonathan](#Jony). A partir de este momento se puede interactuar tanto con Luis, como con Jonathan. Ambos harán sus respectivas presentaciones y te invitarán a ir a tomar algo con el grupo de compañeros con los que se juntan en la cafetería en el descanso. El jugador tomará la decisión de ir con el grupo que quiera.
 
- **Escena 4**: escena de elección de grupo, donde saltará una pregunta para el jugador donde se le preguntará con qué grupo quiere ir a la cafetería.
 
- **Escena 5**: cafetería, donde tendrán lugar las conversaciones con los grupos.
 
### 2.2. Interfaces y escenarios
 
 
## 3. Referencias
- [Gamer Girl](http://www.gamergirl.games)
- [Conectado](https://www.e-ucm.es/es/portfolio-item/conectado/)

## 4.Agradecimientos
Queremos agradecer especialmente a [Baltasar](https://twitter.com/baltafm?lang=es) (nuestro profesor de la asignatura), a [Víctor](https://github.com/Victorma) y a Cristina por habernos guiado y ayudado con todas las herramientas y consejos que hemos usado en el proyecto.

También agradecer a nuestros compañeros de clase, quienes nos han aportado _feedback_ respecto al juego, además de haber estado siempre disponibles para resolver dudas y a aquellas personas externas que también nos aportaron su ayuda probando el juego y dándonos nuevas ideas.