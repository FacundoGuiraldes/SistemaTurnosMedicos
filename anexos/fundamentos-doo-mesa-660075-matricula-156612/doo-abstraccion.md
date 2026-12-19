# Abstracción

La abstracción consiste en modelar solo las características esenciales de una entidad para el problema que se quiere resolver, y dejar afuera los detalles que no importan. En el diseño orientado a objetos se trabaja en dos niveles: al elegir qué atributos y métodos tiene una clase, y al separar **qué** hace un componente de **cómo** lo hace. Este segundo nivel se expresa con interfaces y clases abstractas: definen un contrato con las operaciones disponibles, sin indicar su implementación.

Su importancia es que reduce la complejidad. Quien usa una abstracción no necesita conocer los detalles internos, y esos detalles pueden cambiar sin afectar al resto del sistema.

**Relación con los principios SOLID:** la abstracción es la base del **Principio de Inversión de Dependencias (DIP)**, que pide que los módulos de alto nivel dependan de abstracciones y no de clases concretas. También permite cumplir el **Principio Abierto/Cerrado (OCP)**: se pueden agregar nuevas implementaciones de una interfaz sin modificar el código que la usa. Además, se relaciona con el **Principio de Segregación de Interfaces (ISP)**, porque una buena abstracción expone solo las operaciones que necesita quien la usa.

**Relación con los patrones de diseño:** todos los patrones aplicados en el proyecto se apoyan en abstracciones. En **Factory Method**, el sistema pide turnos a la interfaz `ITurnoFactory` sin conocer qué fábrica concreta los crea. En **Observer**, el turno avisa a objetos `IObserverTurno` sin saber qué hace cada uno. En **Facade**, `Sistema` abstrae la complejidad de los subsistemas detrás de una entrada simple.

## Ejemplo en el proyecto

Para este fundamento se seleccionaron `Sistema`, la interfaz `INotificacionService` y su implementación `ServicioNotificaciones`, tomadas del diagrama de clases final del proyecto.

![Diagrama UML de abstracción](doo-abstraccion.png)

[Ver el diagrama UML de abstracción en detalle](doo-abstraccion.puml)

**Descripción del diagrama:** `INotificacionService` es una interfaz: declara las operaciones `enviarNotificacion(mensaje)` y `enviarNotificacionCancelacion(usuario, detalle)`, pero no las implementa. `Sistema` guarda un atributo privado del tipo de la interfaz, `servicioNotificaciones: INotificacionService`, y lo recibe en su constructor. Por eso la asociación sale de `Sistema` hacia la interfaz, y no hacia la clase concreta. `ServicioNotificaciones` realiza la interfaz (línea punteada con triángulo vacío) y es la clase que sabe cómo se envía realmente cada aviso.

**Justificación técnica:** estas clases cumplen el fundamento de abstracción porque separan el qué del cómo. Para `Sistema`, notificar es una operación esencial del negocio: cuando se cancela un turno o hay que recordarlo, el paciente tiene que enterarse. En cambio, el medio de envío (correo, SMS, WhatsApp) y la forma de programar un recordatorio son detalles de implementación, y quedan ocultos dentro de `ServicioNotificaciones`. `Sistema` solo conoce el contrato que define `INotificacionService`. Así se cumple DIP: la clase de alto nivel depende de una abstracción, y la clase de bajo nivel la implementa. En el fragmento se unificaron las firmas de `enviarNotificacion` entre la interfaz y la clase que la implementa, para que coincidan con el contrato.

## Ejemplo de Código

```java
// Abstracción: define QUÉ se puede hacer, no CÓMO.
public interface INotificacionService {
    void enviarNotificacion(String mensaje);
    void enviarNotificacionCancelacion(Usuario usuario, String detalle);
}

// Detalle de implementación: CÓMO se envía.
public class ServicioNotificaciones implements INotificacionService {

    @Override
    public void enviarNotificacion(String mensaje) {
        // Arma el correo y lo envía con el proveedor de email.
    }

    @Override
    public void enviarNotificacionCancelacion(Usuario usuario, String detalle) {
        String mensaje = "Hola " + usuario.getNombreCompleto()
                + ", tu turno fue cancelado. " + detalle;
        enviarNotificacion(mensaje);
    }

    public void programarRecordatorio(Paciente paciente, Turno turno) {
        // Agenda el envío automático 24 horas antes del turno.
    }
}

public class Sistema {

    private final INotificacionService servicioNotificaciones;
    private Usuario usuarioActual; // atributo del diagrama final, no incluido en el fragmento

    // La implementación concreta se recibe desde afuera (inyección de dependencias).
    public Sistema(INotificacionService servicioNotificaciones) {
        this.servicioNotificaciones = servicioNotificaciones;
    }

    public boolean cancelarTurno(Turno turno, String motivo) {
        boolean cancelado = turno.cancelar(usuarioActual, motivo);
        if (cancelado) {
            Paciente paciente = turno.obtenerPaciente();
            servicioNotificaciones.enviarNotificacionCancelacion(paciente, motivo);
        }
        return cancelado;
    }
}
```

**Justificación técnica:** en el código, `Sistema` declara su atributo con el tipo `INotificacionService` y nunca escribe `new ServicioNotificaciones()`. En `cancelarTurno()` solo pide «enviar la notificación de cancelación», sin saber si sale por correo, SMS o WhatsApp. Esa decisión queda encapsulada en la clase concreta. Si mañana el consultorio quiere avisar por WhatsApp, se crea una nueva clase que implemente `INotificacionService` y se la pasa al constructor de `Sistema`, sin modificar ninguna línea de `Sistema`. Esto demuestra la abstracción y, a la vez, el cumplimiento de DIP y OCP.