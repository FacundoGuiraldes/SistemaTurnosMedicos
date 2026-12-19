# Polimorfismo

El polimorfismo es la capacidad de que objetos de distintas clases respondan al mismo mensaje de manera diferente, según su tipo real. Quien envía el mensaje trabaja con una referencia general, una interfaz o una superclase, y no necesita conocer la clase concreta del objeto: en tiempo de ejecución se ejecuta la implementación que corresponde al tipo real.

Su importancia es que permite escribir código flexible y extensible. Sin polimorfismo, el sistema tendría que preguntar de qué clase es cada objeto con una cadena de `if` o `switch`, y habría que modificar ese código cada vez que aparece un tipo nuevo. Con polimorfismo, alcanza con agregar una clase que cumpla el mismo contrato.

**Relación con los principios SOLID:** el polimorfismo hace posible el **Principio Abierto/Cerrado (OCP)**: el sistema queda abierto a nuevos comportamientos, porque se agregan clases nuevas, y cerrado a la modificación, porque el código que envía el mensaje no cambia. Se apoya en el **Principio de Sustitución de Liskov (LSP)**, ya que cada implementación tiene que poder usarse en lugar de la interfaz sin romper nada, y en el **Principio de Inversión de Dependencias (DIP)**, porque quien envía el mensaje depende de la abstracción y no de las clases concretas.

**Relación con los patrones de diseño:** el polimorfismo es el mecanismo central de los patrones de comportamiento. En **Observer**, el sujeto avisa a todos sus observadores con el mismo método y cada uno reacciona a su manera. También aparece en **Strategy**, donde varias implementaciones del mismo algoritmo son intercambiables, y en **Factory Method**, donde cada fábrica concreta responde a `crearTurno()` devolviendo un tipo de turno distinto.

## Ejemplo en el proyecto

Para este fundamento se seleccionaron las clases del patrón de comportamiento **Observer**, aplicado en el segundo parcial: `TurnoMedico`, `EventDispatcher`, la interfaz `IObserverTurno` y sus tres implementaciones, `NotificadorPaciente`, `NotificadorMedico` y `SistemaFacturacion`. En el fragmento se omiten los atributos de identificación del diagrama original, porque corresponden a una tabla de base de datos y no a un diagrama de clases.

![Diagrama UML de polimorfismo](doo-polimorfismo.png)

[Ver el diagrama UML de polimorfismo en detalle](doo-polimorfismo.puml)

**Descripción del diagrama:** `IObserverTurno` es una interfaz con un único método, `actualizar(evento)`. Las tres clases concretas la realizan (línea punteada con triángulo vacío), así que las tres tienen ese mismo método con la misma firma. `EventDispatcher` guarda una lista de observadores del tipo `IObserverTurno`, y no de las clases concretas. Por eso la agregación llega a la interfaz. `TurnoMedico` es el sujeto: cuando cambia, por ejemplo al cancelarse o reprogramarse, le delega el aviso al despachador.

**Justificación técnica:** el ejemplo cumple el fundamento de polimorfismo porque un mismo mensaje, `actualizar(evento)`, produce tres comportamientos distintos según el objeto que lo recibe. `NotificadorPaciente` le avisa al paciente, `NotificadorMedico` actualiza la agenda del médico y `SistemaFacturacion` ajusta los registros de cobro. `EventDispatcher` no sabe cuál es cuál: recorre la lista y llama a `actualizar()` sobre cada elemento, y el tipo real de cada objeto decide qué se ejecuta. Esto resolvió el problema que tenía el diseño original, donde el turno llamaba a cada servicio por separado y había que modificarlo por cada aviso nuevo.

## Ejemplo de Código

```java
// Contrato común: el mismo mensaje para todos los observadores.
public interface IObserverTurno {
    void actualizar(TurnoEvent evento);
}

public class NotificadorPaciente implements IObserverTurno {
    @Override
    public void actualizar(TurnoEvent evento) {
        // Le envía al paciente un aviso con el motivo y la nueva fecha.
    }
}

public class NotificadorMedico implements IObserverTurno {
    @Override
    public void actualizar(TurnoEvent evento) {
        // Libera o actualiza el horario en la agenda del médico.
    }
}

public class SistemaFacturacion implements IObserverTurno {
    @Override
    public void actualizar(TurnoEvent evento) {
        // Anula o ajusta el cobro asociado al turno.
    }
}

public class EventDispatcher {

    private final List<IObserverTurno> observadores = new ArrayList<>();

    public void registrar(IObserverTurno observador) {
        observadores.add(observador);
    }

    public void desregistrar(IObserverTurno observador) {
        observadores.remove(observador);
    }

    public void despachar(TurnoEvent evento) {
        for (IObserverTurno observador : observadores) {
            observador.actualizar(evento);   // mismo mensaje, distinta respuesta
        }
    }
}

public class TurnoMedico {

    private Date fecha;
    private final EventDispatcher despachador;

    public TurnoMedico(Date fecha, EventDispatcher despachador) {
        this.fecha = fecha;
        this.despachador = despachador;
    }

    public void cancelar(String motivo) {
        // ... cambia el estado del turno ...
        notificar(new TurnoEvent(fecha, null, motivo));
    }

    public void notificar(TurnoEvent evento) {
        despachador.despachar(evento);
    }
}
```

**Justificación técnica:** en `despachar()`, la variable `observador` es del tipo `IObserverTurno`, y sobre ella se llama siempre al mismo método, `actualizar(evento)`. El código no tiene ningún `if` que pregunte si el objeto es un `NotificadorPaciente` o un `SistemaFacturacion`: en tiempo de ejecución, Java ejecuta la versión de `actualizar()` que corresponde al tipo real de cada objeto de la lista. Esa es la definición de polimorfismo. La consecuencia práctica es que, si mañana se quiere avisar también a la secretaria, alcanza con crear una clase `NotificadorSecretaria` que implemente `IObserverTurno` y registrarla con `registrar()`, sin modificar `EventDispatcher` ni `TurnoMedico`. Así se cumple OCP.