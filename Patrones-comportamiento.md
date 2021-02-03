Estos patrones tratan con algoritmos y la asignación de responsabilidades entre objetos.

# Patrón Mediator

Mediator es un patrón de diseño de comportamiento que te permite reducir las dependencias caóticas entre objetos. El patrón restringe las comunicaciones directas entre los objetos, forzándolos a colaborar únicamente a través de un objeto mediador.

**Ejemplo:**

Supongamos que tenemos una casa inteligente, la cual se encarga de realizar ciertas acciones dependiendo de la informacion que les envian los sensores, para que la casa y los sensores se puedan comunicar efectivamente lo hacen a traves del mediador quien se encargara de notificar a la casa cuando un sensor se active o alguien realice un comando de voz.
```
// En lugar de que los objetos se comuniquen entre ellos, se comunican mediante un mediador **Emitter**.

let casaInteligente = (() => {
    Emitter.on('movimiento', sector => console.log(`Encendiendo las luces de ${sector}`));
    Emitter.on('comandoDeVozEncendido', sector => console.log(`Encendiendo las luces de ${sector}`));
    Emitter.on('comandoDeVozApagado', sector => console.log(`Encendiendo las luces de ${sector}`));
})();

// El sensor del garaje detecto un movimiento
Emitter.emit('movimiento', 'garaje');
// El gestor de comandos detecto un nuevo comando de voz
Emitter.emit('comandoDeVozEncendido', 'sala'); 
Emitter.emit('comandoDeVozApagado', 'dormitorio');
```
Para ver la implementación completa puedes revisar el archivo: ***[mediador.js](https://github.com/krarrobo1/design-patterns/blob/master/comportamiento/mediador.js)***  en el repositorio.

# Patrón Command

Command es un patrón de diseño de comportamiento que convierte solicitudes u operaciones simples en objetos.

La conversión permite la ejecución diferida de comandos, el almacenamiento del historial de comandos, etc.

Ejemplo:

Supongamos que tenemos una calculadora, la cual depende de lo que presionemos realiza un comando en especifico
cuando presionamos calcular. va a llamar a los comandos de CalculoComplejo el cual realizara los calculos.
Luego se llama el metodo imprimir para que se visualice el resultado en pantalla. 

La ventaja de este patron es que si queremos extender la funcionalidad de nuestra calculadora a futuro.

Simplemente debemos crear una nueva clase que herede de Command y programar el nuevo compotamiento que queremos.

```
from __future__ import annotations
from abc import ABC, abstractmethod

class Command(ABC):
    """ Interfaz comando """
    @abstractmethod
    def execute(self):
        pass

class ComandoImprimir(Command):
    def __init__(self, payload):
        self._payload = payload
    def execute(self):
        print(self._payload)


class ComandoCalculoComplejo(Command):
    def __init__(self, receiver):
        self.receiver = receiver
    def execute(self):
        print('Realizando calculo complejo...')
        self.receiver.calculate_a()
        self.receiver.calculate_b()
    
class Calculador:
    def calculate_a(self):
        print('Calculando a...')

    def calculate_b(self):
        print('Calculando b...')

class Calculadora:
    _on_start = None
    _on_finish = None

    """
    Initialize commands.
    """

    def set_on_start(self, command: Command):
        self._on_start = command

    def set_on_finish(self, command: Command):
        self._on_finish = command

    def realizar_calculos(self):
        
        if isinstance(self._on_start, Command):
            self._on_start.execute()

        if isinstance(self._on_finish, Command):
            self._on_finish.execute()

if __name__ == '__main__':
    calculadora = Calculadora()
    calculador = Calculador()
    calculadora.set_on_start(ComandoCalculoComplejo(calculador))
    calculadora.set_on_finish(ComandoImprimir("La respuesta esta en tu corazon ...."))
    calculadora.realizar_calculos()
```

Para ver la implementación completa puedes revisar el archivo: ***[command.py](https://github.com/krarrobo1/design-patterns/blob/master/comportamiento/command.py)***  en el repositorio.
