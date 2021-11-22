* Fundamentos de Requisitos de Software. ****1.****

a) Definición de un requisito de software.
Son una condición o necesidad de un usuario para resolver un problema o alcanzar un objetivo. 

b) Requisitos del producto y de proceso.
   -Requisitos del producto: es una necesidad o restricción en el software que se desarrolla. 
   Ejemplo: “El software verificará que un estudiante cumple con todos los requisitos previos antes de que él o ella se registre en un curso”.
   -Requisitos del proceso: es un constraint en el desarrollo del software.
   Ejemplo: “El software se desarrolla utilizando un proceso RUP”.

* Requisitos funcionales y no funcionales.
  -Requisitos funcionales: conjunto de pasos de prueba para validar el comportamiento del software.
  -Requisitos no funcionales: son propiedades que debe tener el sistema;
a) Usabilidad: La interfaz debe ser familiar para el usuario.
b) Seguridad: Nombres de usuarios y contraseñas.
c) Desempeño y escalabilidad: Adaptable a cualquier cambio en el entorno de trabajo. 
d) Mantenimiento y actualización:
e) Soporte: proveer soporte técnico eficiente.
f) Hardware: requisitos de plataforma de hardware.
g) Software: requisitos de plataforma de software.

* Propiedades emergentes.
  - Son requisitos que no pueden ser tratados por un solo componente sino que depende de varios. 

  Ejemplo: El requisito de caudal para un centro de llamadas, dependerá del sistema telefónico, del sistema de información y los operadores.

* Requisitos cuantificables.
Deben ser expresados claramente y sin ambigüedades. (“el software será fiable”, “el software debe ser fácil de usar”).


* Diseño de software. ****2.****
Conjunto de principios, conceptos y prácticas que llevan al desarrollo de un sistema o producto de alta calidad. El diseño de software es un proceso iterativo 

* Un buen software debe tener: 
•	Resistencia: El programa no debe ningún error que impida su funcionamiento. 
•	Funcionalidad: Un programa debe ser apropiado para los fines que persigue. 
•	Belleza: La experiencia de usar el programa debe ser placentera. 

El principal objetivo del diseño es producir un modelo o representación que tenga resistencia, funcionalidad y belleza. Para lograrlo se debe poner en practicar la diversificación y luego la convergencia.

* Modelo de diseño.
Proporciona detalles sobre la arquitectura del software, estructura de datos, interfaces y componentes que se necesitan para implementar el sistema.
•	El diseño permite modelar el sistema o producto que se va a construir.
•	Pasos para diseñar: 1) Representar la arquitectura del sistema o producto. 2) Modelas la interfaz. 3) Diseñar los componentes del software.

La información obtenida a partir de los modelos basados en clases, flujo y comportamiento sirve como base para diseñar los componentes. 

* Características para evaluar un buen diseño:

1)	Debe implementar todos los requerimientos explícitos contenidos en el modelo de requerimientos y dar cabida a todos los requerimientos implícitos que desean los participantes. 
2)	Debe ser una guía legible y comprensible para quienes generan el código y para quienes lo prueban y dan el apoyo posterior. 
3)	Debe proporcionar el panorama completo del software y abordar los dominios de los datos, las funciones y el comportamiento desde el punto de vista de la implementación. 

* Atributos de calidad: 
FURPS
•	Funcionalidad.
•	Usabilidad.
•	Confiabilidad. 
•	Rendimiento.
•	Mantenibilidad.

* Características comunes en todos los métodos de diseño:
1)	Un mecanismo para traducir el modelo de requerimientos en una representación del diseño. 
2)	Una notación para representar los componentes funcionales y sus interfaces.
3)	Una heurística para mejorar y hacer particiones. 
4)	Lineamientos para evaluar la calidad.

* Abstracción:
Ayuda a definir las entidades de procedimiento que constituyen el software. 
•	Abstracción de procedimiento: Secuencia de instrucciones que tiene un función específica y limitada. 
•	Abstracción de datos: Conjunto de datos con nombre que describe a un objeto de datos. 

* Arquitectura: 
Estructura de organización de los componentes de un programa (módulos), la forma en la que éstos interactúan y la estructura de datos que utilizan.
•	Propiedades estructurales: Define los componentes de un sistema (módulos, objetos, filtros, etc.)
•	Propiedades extra-funcionales: Debe satisfacer los requerimientos de desempeño, capacidad, confiabilidad, seguridad y adaptabilidad.
•	Familias de sistemas relacionados: Debe tener la capacidad de reutilizar bloques de construcción arquitectónica. 

* Modelos estructurales: 
Representan la arquitectura como un conjunto organizado de componentes del programa.

Modelos de marco:
Aumentan el nivel de abstracción del diseño al tratar de identificar patrones de diseño arquitectónico repetibles.

* Modelos dinámicos:
Abordan los aspectos estructurales de la arquitectura del programa e indican cómo cambia la estructura o la configuración en función de eventos externos.

* Modelos de proceso:
Diseño del negocio o proceso técnico al que debe dar acomodo el sistema. 

* Modelos funcionales: 
Representan la jerarquía funcional de un sistema. 

* Patrones: 
Describe una estructura de diseño que resuelve un problema particular. 

* División de problemas: 
Separa un problema en sus partes más pequeñas y por ello más manejables, se requiere menos esfuerzo y tiempo para resolverlo. 

* Modularidad:
Es la manifestación más común de la división de problemas. El software se divide en componentes con nombres distintos y abordables por separado. 

* Ocultamiento de información:
Deben especificarse y diseñarse módulos, de forma que la información (algoritmos y datos) contenida en un módulo sea inaccesible para los que no necesiten de ella. 

* Independencia funcional: 
Cada módulo debe resolver un subconjunto específico de requerimientos y tener una interfaz sencilla.
•	Cohesión: Es un indicador cualitativo del grado en el que un módulo se centra en hacer una sola cosa.
•	Acoplamiento: Indicador cualitativo del grado en el que un módulo está conectado con otros y con el mundo exterior. 


* Refinamiento:
El refinamiento Stepwise es un proceso de elaboración. Comienza con un enunciado de la función, definida en un nivel de abstracción alto (el enunciado describe la función o información de manera conceptual, pero no dice nada sobre los trabajos internos de la función o de la estructura interna de la información).

* Aspectos:
Es una representación de una preocupación (requerimiento) de interferencia.

* Rediseño:
•	“Es el proceso de cambiar un sistema de software en forma tal que no se altera el comportamiento externo del código, pero sí se mejora su estructura interna”. Fowler [Fow00].
•	Se examina el diseño existente en busca de redundancias, elementos de diseño no utilizados, algoritmos ineficientes o innecesarios, estructuras de datos mal construidas o inapropiadas y cualquier otra falla del diseño que pueda corregirse para obtener un diseño mejor. 

Conceptos de diseño orientados a objeto.

* Clases de diseño: 
Capas distintas de la arquitectura del diseño. 
•	Clases de usuario de la interfaz: Define todas las abstracciones necesarias para la interacción humano-computadora. 
Las clases de diseño para la interfaz son representaciones visuales de los elementos de la metáfora.
•	Clases del dominio de negocio: Frecuentemente son refinamientos de las clases de análisis definidas anteriormente. 
•	Clases de proceso: Implantan abstracciones de negocios de bajo nivel que se requieren para administrar las clases de dominio de negocios. 
•	Clases Persistentes.
•	Clases de sistema. 

* Cuatro características de clases de diseño bien formadas: 
•	Completa y suficiente. 
•	Primitivismo. 
•	Mucha cohesión. 
•	Poco acoplamiento. 

* El modelo de diseño:
Tiene cuatro elementos principales. 
•	Datos. 
•	Arquitectura. 
•	Componentes.
•	Interfaz. 

* Elementos del diseño arquitectónico: 
•	Información sobre el dominio de la aplicación del software que se va a elaborar.
•	Los elementos específicos del modelo de requerimientos, tales como diagramas de flujo de datos o clases de análisis, sus relaciones y sus colaboraciones para el problema en cuestión.
•	La disponibilidad de estilos arquitectónicos y sus patrones. 

* Elementos de diseño de la interfaz:
•	La interfaz de usuario (IU).
•	Interfaces externas que tiene que ver con otros sistemas, dispositivos, redes y otros productores o consumidores de información. 
•	Interfaces internas que involucran a los distintos componentes del diseño.

* Interfaz: 
Es un conjunto de operaciones que describen alguna parte del comportamiento de una clase y dan acceso a aquellas. 

* Elementos de diseño en el nivel de los componentes: 
Describe por completo los detalles internos de cada componente. 

* Elementos del diseño del despliegue: 
Indican la forma en la que se acomodarán la funcionalidad del software y los subsistemas dentro del ambiente físico de la computación que lo apoyará. 

****2Conceptos de diseño, Roger S. Pressman. 2010. Ingeniería del software. Un enfoque práctico. México: McGraw-Hill. 7ed.****



* El diseño se descompone en dos (2) subprocesos.  ****3****.

•	Diseño de la arquitectura o de alto nivel: Se describe cómo descomponer el sistema y organizarlo en los diferentes componentes. Se conoce como arquitectura de software.
•	Diseño detallado: se describe el comportamiento específico de cada uno de los componentes de software identificados. 

* Conceptos fundamentales de diseño: 

1.	Abstracción: 
-Abstracción de datos: Define un objeto compuesto por un conjunto de datos.
-Abstracción de control: Define un sistema de control de un software sin describir información sobre su funcionamiento interno. 
-Abstracción procedimental: Se refiere a la secuencia de pasos que conforman un proceso determinado. 

2.	Componentes e interfaces: 
-Componente: Parte funcional de un sistema que oculta su implementación proveyendo su realización a través de un conjunto de interfaces. 
-Interfaz: Describe la frontera de comunicación entre dos entidades software, definiendo explícitamente el modo en que un componente interacciona con otros. 

3.	Descomposición y modularización:
El problema se divide en subproblemas más fácilmente manejables. 
-Descomposición: Permite definir componentes de alto nivel en otros de bajo nivel.
-Composición: un módulo de programación preserva la composición modular si facilita el diseño d elementos de programación que se puedan ensamblar entre sí para desarrollar aplicaciones. Está directamente vinculada con la reutilización. 
-Comprensión: debe facilitar el diseño de elementos de programación que se puedan interpretar fácilmente sin tener que conocer el resto de los módulos. (Aspectos fundamentales a tener en cuenta: Documentación, la gestión y clasificación de los componentes).

-Continuidad: Los cambios en la especificación deben implicar un cambio pequeño en la implementación. Los cambios en los requisitos repercutan en un número limitado y localizado de módulos. 
-Protección: Los efectos de las anomalías de ejecución han de quedar confinados al módulo donde se produjo el error. 

4.	Medición de la modularidad: 
Se busca que la dependencias entre módulos sean mínimas. 
-Acoplamiento. 
-Cohesión.

5.	Arquitectura de sistemas: 
Es la organización fundamental de un sistema plasmada en sus componentes. 

-Arquitectura Funcional: Basada en la descripción de las distintas funciones del sistema. (-Vertical o funcional de usuario. –Transversal a las funcionalidades).
-Arquitectura de la base de datos.
-Arquitectura hardware y de red que componen el sistema. 

6.	Estilos arquitectónicos: 
-Filtro – Tubería o procesamiento por lotes: Un componente transforma una entrada en una salida que a su vez es la entrada para otro componente.
-Orientación a objetos: Se representa principalmente mediante un diagrama de clases.
-Arquitectura basada en eventos: Los componentes anuncian sus eventos y otros registran su interés en ser notificados cuando se produzcan ciertos eventos. 
-Arquitectura basada en capas: Cada capa provee servicios a la capa superior. Están organizadas jerárquicamente. 
-Sistemas basados en repositorios o de datos compartidos: Existe una estructura central de datos, independiente de los componentes. 
-Control de proceso: asocia componentes de control (un bucle de control en el modelo más simple).
-Procesos distribuidos: Se divide el sistema en diferentes procesos distribuyéndolos en diferentes máquinas. 

7.	Lenguajes arquitectónicos:
-DSSA
-ACME
-UML
-MODAF / DoDAF
-MAF
-SysML

8.	Modelos de diseño:
-Modelos estructurados: Todo programa puede escribirse utilizando únicamente bloques secuenciales de instrucciones condicionales y bucles. 
a)	Diagrama de flujo de datos (DFD).
b)	Diagramas entidad – relación (E/R).
c)	Diccionario de datos. 
d)	Diagramas de estructura. 
* Tablas de transiciones. 
* Árboles de decisión. 
* Diagramas de estado. 

****3Diseño, Sánchez, Salvador, Silicia, Miguel Ángel y Rodríguez, Daniel. 2011. Ingeniería del Software. Un enfoque desde la guía del SWEBOK. México: Alfaomega****




