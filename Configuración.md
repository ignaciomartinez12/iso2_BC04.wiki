# Gestión de configuración 
 ## **Introducción**
   - Propósito del plan 
      - Determinar cuál es la versión de cada uno de los componentes.
      - Determinar el proceso de cambios.
      - Determinar la política de release.
   - Alcance del plan
      - Tener el control sobre cada una de las iteraciones y fases de los productos generados en estas y de los cambios surgidos, evaluados y aprobados.
      - Teniendo en cuenta todos los productos que vamos generando en cada iteración, tendremos en cuenta siempre las restricciones dadas por la duración del proyecto y por la capacidad organizativa del equipo.
      - Realizar las modificaciones que el cliente ha pedido y aplicar las estrategias necesarias.
      - Los procesos de la gestión del alcance del Proyecto está compuesto por varios procesos:
         - Recopilar los requisitos.
         - Definir el alcance.
         - Crear la EDT.
         - Validar el alcance.
         - Controlar el alcance.

## **Criterios para la identificación de los elementos de configuración a los cuales el CM será aplicado.**

Establecer una línea base de configuración en la que nuestro proyecto ha sido revisado y acordado, la cual sirve de base para futuros desarrollos. A partir de esta base se pueden crear ramificaciones para poder desarrollar características específicas. Estas ramas pueden dividirse en varios tipos:

  - **Master**: Es la rama principal y siempre tiene código disponible para desplegar en el entorno de producción.
  - **Hotfix**: Es la rama que contiene los defectos graves encontrados en la rama master. Los cambios realizados en esta rama se mezclan con la rama de desarrollo.
  - **Desarrollo**: En esta rama se revisa el desarrollo y el mantenimiento del proyecto. A partir de esta rama se crean ramas de características.
  - **Característica**: Se desarrollan las nuevas características y funcionalidades. Cuando se termina una nueva funcionalidad se une a la rama de desarrollo para liberarla en la siguiente versión.
  - **Release**: Se realizan pruebas al proyecto y se corrigen defectos detectados. A esta rama se accede una vez se han corregido los defectos y se hayan introducido la funcionalidades necesarias para realizar una pre-versión.

## Limitaciones y suposiciones que afectan al plan

Dispondremos de un presupuesto ilimitado para realizar el proyecto. También, el cliente no nos ha establecido una fecha límite para la entrega del proyecto, así como su liberación y mantenimiento.



## Responsabilidades y autoridades del Plan

- **Gestor de configuración**: gestiona la planificación, identificación, control, seguimiento y auditoría de todos los elementos de la configuración base. 
- **Coordinador de configuración**: nos aseguraremos que todos los elementos de configuración están registrados de forma adecuada en la base de datos de configuración.
- **Responsable de elementos de configuración**: nuestras prioridades dentro de los elementos de configuración serán asegurar que los elementos de configuración de los que es responsable están registrados en la base de datos de configuración con el estado y datos de configuración.
- **Gestor de cambio**: evaluaremos el impacto y el riesgo de los cambios, para así asegurar que los responsables de los elementos de configuración actualizan los históricos de estos elementos con los cambios implementados.

## Organización del proyecto
- Usaremos una estructura organizacional del equipo, tendremos responsabilidades y obligaciones de los individuos involucrados en las actividades.
- La relación de las actividades durante las diferentes fases del ciclo de vida.
- Las interacciones con otros grupos del proyecto como los proveedores y otras empresas.
- Responsabilidad con las empresas con las que tengamos una relación.

## Políticas aplicables, directivas y procedimientos

Se utilizará el versionado de software M.m.p (Major.Minor.Patch), el cual es el proceso de asignación de un número único a un software para indicar su nivel de desarrollo. Asignaremos el valor Patch para los arreglos de los fallos, los cuales no cambian la interfaz de una clase.
El **Minor** sufre pequeños cambios y/o correcciones de errores.
Los cambios y adiciones que rompen la compatibilidad incrementan el mayor
## Actividades planificadas, agenda y recursos

El proyecto comenzará a realizarse el 15 de noviembre en la fase de inicio donde se establecerá el objetivo de ciclo de vida. Después de definir la arquitectura que vamos a seguir (fase de elaboración), se crea el producto (fase de construcción) y se pone a prueba mediante una **versión alpha** (no disponible al cliente) que se lanzará sobre la segunda quincena de enero. 
Una vez testeado el producto se lanzará (en la fase de transición) una **versión beta** abierta a los clientes para poder detectar fallos y saber opiniones del producto por parte del cliente.
 
Para finalizar, hemos estimado que la tercera semana de febrero se lanzará el producto final con todas las funcionalidades establecidas anteriormente.

## Mantenimiento del Plan de CM
El plan de CM del proyecto debe revisarse al principio de cada fase (construcción y transición) para garantizar que la estrategia global de CM todavía es relevante por lo que se refiere a la forma en que se está desarrollando el proyecto.
