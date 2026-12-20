# Herencia

La herencia es una relación de generalización y especialización entre clases. Una subclase (clase hija) recibe los atributos y métodos de una superclase (clase padre), los reutiliza y puede agregar comportamiento propio o redefinir el heredado. Se aplica cuando entre las clases existe una relación «es un»: un turno virtual **es un** turno.

Su importancia es que evita duplicar código, porque lo común se escribe una sola vez en la superclase. Además, organiza el modelo en jerarquías que reflejan el dominio. En UML se representa con una línea continua y un triángulo vacío que apunta a la clase padre. Cuando la superclase es abstracta, su nombre aparece en cursiva: no se puede instanciar, y obliga a las hijas a completar los métodos abstractos.

**Relación con los principios SOLID:** la herencia está ligada al **Principio de Sustitución de Liskov (LSP)**: una subclase tiene que poder reemplazar a su superclase sin romper el comportamiento esperado. Si el sistema trabaja con un `Turno`, tiene que funcionar igual con un `TurnoPresencial`, un `TurnoVirtual` o un `TurnoTelemedicina`. También favorece el **Principio Abierto/Cerrado (OCP)**: para incorporar una nueva modalidad de atención se agrega una subclase, sin modificar las existentes.

**Relación con los patrones de diseño:** la herencia es la base del patrón creacional **Factory Method**, aplicado en el proyecto en el segundo parcial: cada fábrica concreta crea una subclase distinta de `Turno`, y el resto del sistema las trata a todas como `Turno`. También aparece en **Template Method**, donde la clase padre fija los pasos de un proceso y las hijas completan algunos.

## Ejemplo en el proyecto

Para este fundamento se seleccionó la jerarquía de `Turno` del diagrama del patrón Factory Method (`06-patron-creacional-factory.puml`): la clase abstracta `Turno` y sus subclases `TurnoPresencial`, `TurnoVirtual` y `TurnoTelemedicina`. En el fragmento se omiten los atributos de identificación (`id`, `idProveedor`), porque corresponden a una tabla de base de datos y no a un diagrama de clases.

![Diagrama UML de herencia](doo-herencia.png)

[Ver el diagrama UML de herencia en detalle](doo-herencia.puml)

**Descripción del diagrama:** `Turno` está en cursiva porque es una clase abstracta. Define los atributos comunes a cualquier turno (`fecha`, `hora`, `estado`, `especialidad`), un método concreto que todas las hijas heredan tal cual (`obtenerDetalles()`) y tres métodos abstractos, también en cursiva: `confirmar()`, `cancelar()` y `marcarAsistencia()`. Las tres subclases se conectan con `Turno` mediante líneas continuas con triángulo vacío, que es la notación de herencia. Cada una agrega sus propios atributos: el consultorio y el piso en el presencial, el enlace y el código de acceso en el virtual, y la dirección del paciente y el equipo médico en la telemedicina. Además, cada una implementa los métodos abstractos.

**Justificación técnica:** la jerarquía cumple el fundamento de herencia porque las tres modalidades **son** turnos: comparten fecha, hora, estado y especialidad, y esos datos se definen una sola vez en la superclase. Cada subclase solo agrega lo que la distingue. Confirmar o cancelar un turno se resuelve distinto según la modalidad, porque en un turno virtual hay que generar el enlace de la videollamada y en uno de telemedicina hay que coordinar la visita domiciliaria. Por eso esos métodos son abstractos en `Turno` y cada hija los implementa. Los atributos comunes se declaran **protegidos** (`#`) para que las subclases puedan usarlos directamente; en el diagrama del patrón figuraban como privados, y en ese caso las hijas no podrían acceder a ellos sin métodos intermedios.

## Ejemplo de Código

```java
// Superclase abstracta: no se puede instanciar.
public abstract class Turno {

    protected LocalDate fecha;
    protected LocalTime hora;
    protected EstadoTurno estado;
    protected Especialidad especialidad;

    // Comportamiento común, heredado tal cual por todas las subclases.
    public Map<String, String> obtenerDetalles() {
        Map<String, String> detalles = new HashMap<>();
        detalles.put("fecha", fecha.toString());
        detalles.put("hora", hora.toString());
        detalles.put("estado", estado.name());
        detalles.put("especialidad", especialidad.obtenerNombre());
        return detalles;
    }

    // Cada modalidad lo resuelve a su manera.
    public abstract void confirmar();
    public abstract Boolean cancelar(Usuario solicitadoPor, String motivo);
    public abstract void marcarAsistencia(Boolean presentado);
}

// Un TurnoVirtual ES UN Turno: reutiliza lo común y agrega lo propio.
public class TurnoVirtual extends Turno {

    private String enlaceVideollamada;
    private String codigoAcceso;
    private String plataforma;

    @Override
    public void confirmar() {
        this.estado = EstadoTurno.Reservado;   // atributo heredado
        this.enlaceVideollamada = "https://meet.consultorio.com/" + fecha + "-" + hora;
        enviarEnlaceAlPaciente();
    }

    @Override
    public Boolean cancelar(Usuario solicitadoPor, String motivo) {
        if (solicitadoPor == null) {
            return false;
        }
        this.estado = EstadoTurno.Cancelado;
        this.enlaceVideollamada = null;        // el enlace deja de ser válido
        return true;
    }

    @Override
    public void marcarAsistencia(Boolean presentado) {
        this.estado = presentado ? EstadoTurno.Atendido : EstadoTurno.Ausente;
    }

    public void enviarEnlaceAlPaciente() {
        // Envía enlaceVideollamada y codigoAcceso al paciente.
    }
}
```

**Justificación técnica:** la palabra `extends` establece la relación de herencia: `TurnoVirtual` recibe de `Turno` los atributos `fecha`, `hora`, `estado` y `especialidad`, y el método `obtenerDetalles()`, sin volver a escribirlos. Por eso, dentro de `confirmar()`, la subclase puede usar `this.estado` y `fecha` aunque no los declaró: los heredó, y como son `protected` tiene acceso directo. Al ser `Turno` una clase `abstract`, no se puede escribir `new Turno()`, y el compilador obliga a cada subclase a implementar `confirmar()`, `cancelar()` y `marcarAsistencia()`. Así la superclase define qué tiene que saber hacer todo turno, y cada hija decide cómo hacerlo. Además, `TurnoVirtual` agrega atributos y un método propio, `enviarEnlaceAlPaciente()`, que no existen en la superclase: eso es especializar. Como las tres subclases respetan las firmas de `Turno`, cualquiera puede usarse donde se espera un `Turno`, que es lo que exige LSP.