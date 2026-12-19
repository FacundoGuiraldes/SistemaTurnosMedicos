# Anexo - Fundamentos del Diseño Orientado a Objetos

El Diseño Orientado a Objetos organiza un sistema como un conjunto de objetos que colaboran entre sí. Cada objeto reúne datos (atributos) y comportamiento (métodos), y se crea a partir de una clase que funciona como plantilla. Este enfoque se apoya en cuatro fundamentos que guiaron todo el diseño del **Sistema de Turnos Médicos del Dr. Molina**: gracias a ellos el modelo es más fácil de entender, de mantener y de extender.

En este anexo se explica cada fundamento con un ejemplo del proyecto, tomado del diagrama de clases final y de los patrones de diseño aplicados en el segundo parcial, y se lo relaciona con los principios SOLID.

* [Abstracción](./doo-abstraccion.md): consiste en modelar solo las características esenciales de una entidad, es decir, qué hace, y ocultar los detalles de implementación, es decir, cómo lo hace.
* [Encapsulamiento](./doo-encapsulamiento.md): consiste en proteger el estado interno de un objeto, de modo que sus atributos privados solo puedan consultarse o modificarse mediante métodos públicos que controlan que los cambios sean válidos.
* [Herencia](./doo-herencia.md): es una relación de generalización y especialización en la que una subclase recibe los atributos y métodos de una superclase, los reutiliza y agrega o redefine su propio comportamiento (relación «es un»).
* [Polimorfismo](./doo-polimorfismo.md): es la capacidad de que objetos de distintas clases respondan al mismo mensaje de manera diferente, según su tipo real.