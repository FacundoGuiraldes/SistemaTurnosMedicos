# Encapsulamiento

El encapsulamiento consiste en proteger el estado interno de un objeto. Sus atributos se declaran privados y solo pueden consultarse o modificarse mediante métodos públicos, que controlan que cada cambio sea válido. Así, el objeto es el único responsable de sus datos y decide qué operaciones ofrece hacia afuera.

Su importancia es que protege la integridad de los datos: ninguna otra clase puede dejar al objeto en un estado inválido. Además, reduce el acoplamiento, porque las demás clases dependen de los métodos públicos y no de cómo se guardan los datos por dentro. Si la estructura interna cambia, el resto del sistema no se entera.

**Relación con los principios SOLID:** el encapsulamiento acompaña al **Principio de Responsabilidad Única (SRP)**: cada clase concentra los datos y las reglas de una sola responsabilidad. También facilita el **Principio Abierto/Cerrado (OCP)**, ya que la implementación interna puede cambiar sin modificar a quienes usan la clase. Por último, se relaciona con el **Principio de Segregación de Interfaces (ISP)**: una clase puede exponer hacia ciertos clientes solo una parte de sus operaciones, mediante una interfaz más chica.

**Relación con los patrones de diseño:** el patrón **Facade** aplica el encapsulamiento a nivel de subsistema: `Sistema` ofrece operaciones simples y oculta cómo colaboran internamente las demás clases. En **Factory Method**, la lógica de creación de cada tipo de turno queda encapsulada dentro de su fábrica concreta.

## Ejemplo en el proyecto

Para este fundamento se seleccionó la clase `Agenda` del diagrama de clases final, junto con la interfaz `IAgendaService` que implementa, la clase `Turno` y la enumeración `EstadoAgenda`. En el fragmento se omiten los atributos de identificación (`id`, `doctorId`), porque un diagrama de clases modela objetos y sus relaciones, no las claves de una tabla.

![Diagrama UML de encapsulamiento](doo-encapsulamiento.png)

[Ver el diagrama UML de encapsulamiento en detalle](doo-encapsulamiento.puml)

**Descripción del diagrama:** todos los atributos de `Agenda` llevan el signo `-`, es decir, son privados: la lista de `turnos`, la `fecha`, el horario de apertura y cierre, los `horariosBloqueados` y el `estado`. Hacia afuera, la clase solo ofrece métodos públicos (`+`): `verificarDisponibilidad()`, `agregarTurno()`, `removerTurno()`, `listarTurnos()` y `obtenerTurnosDelDia()`. La composición con `Turno` muestra que la agenda contiene sus turnos y los administra. La realización hacia `IAgendaService` muestra que, para algunos clientes, la agenda se expone solo a través de la operación `removerTurno()`. La dependencia hacia `EstadoAgenda` indica que la agenda puede estar activa, inactiva o bloqueada.

**Justificación técnica:** `Agenda` cumple el fundamento de encapsulamiento porque ninguna otra clase puede tocar directamente su lista de turnos. Para sumar un turno hay que llamar a `agregarTurno()`, y ese método aplica las reglas de negocio antes de modificar el estado: la agenda tiene que estar activa, el horario tiene que estar dentro de la atención, no puede estar bloqueado y no puede estar ocupado. De esta forma se evitan los turnos superpuestos, que era el problema principal del consultorio con el cuaderno en papel. Las reglas viven en un solo lugar, la propia agenda, y no repartidas entre `Secretaria`, `Paciente` y `Sistema`.

**Observación de diseño:** en el diagrama final la relación entre `Agenda` y `Turno` es una composición. Al repasarla, considero que una agregación sería más precisa, porque si se elimina una agenda los turnos deberían conservarse en el historial del paciente o reasignarse a otro médico. En el fragmento se mantiene la relación del diagrama final para respetar el modelo entregado.

## Ejemplo de Código

```java
public class Agenda implements IAgendaService {

    private final List<Turno> turnos = new ArrayList<>();
    private LocalDate fecha;
    private LocalTime horaApertura;
    private LocalTime horaCierre;
    private final List<LocalDateTime> horariosBloqueados = new ArrayList<>();
    private EstadoAgenda estado = EstadoAgenda.Activa;

    public boolean verificarDisponibilidad(LocalDate fecha, LocalTime hora) {
        boolean dentroDelHorario = !hora.isBefore(horaApertura) && hora.isBefore(horaCierre);
        boolean bloqueado = horariosBloqueados.contains(LocalDateTime.of(fecha, hora));
        boolean ocupado = turnos.stream()
                .anyMatch(t -> t.obtenerFecha().equals(fecha) && t.obtenerHora().equals(hora));
        return dentroDelHorario && !bloqueado && !ocupado;
    }

    public boolean agregarTurno(Turno turno) {
        if (estado != EstadoAgenda.Activa) {
            return false;
        }
        if (!verificarDisponibilidad(turno.obtenerFecha(), turno.obtenerHora())) {
            return false; // evita turnos superpuestos
        }
        turnos.add(turno);
        return true;
    }

    @Override
    public Boolean removerTurno(Turno turno) {
        return turnos.remove(turno);
    }

    // Devuelve una vista de solo lectura: nadie puede modificar la lista desde afuera.
    public List<Turno> listarTurnos() {
        return Collections.unmodifiableList(turnos);
    }
}
```

**Justificación técnica:** todos los atributos están declarados con `private`, así que desde otra clase no se puede escribir `agenda.turnos.add(turno)` ni cambiar `agenda.estado` a mano. La única forma de sumar un turno es `agregarTurno()`, que antes de modificar la lista valida el estado de la agenda y llama a `verificarDisponibilidad()`. Si no se cumplen las reglas, devuelve `false` y el estado interno queda igual. Además, `listarTurnos()` no devuelve la lista original, sino una copia de solo lectura con `Collections.unmodifiableList()`. Si devolviera la lista real, otra clase podría agregarle turnos sin pasar por las validaciones y el encapsulamiento se rompería por la puerta de atrás. De esta manera, `Agenda` protege la integridad de sus datos y concentra sus reglas de negocio, como piden el encapsulamiento y SRP.