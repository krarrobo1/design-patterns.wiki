Estos patrones explican cómo ensamblar objetos y clases en estructuras más grandes, mientras se mantiene la flexibilidad y eficiencia de la estructura.

## Patrón Adapter

Adapter es un patrón de diseño estructural que permite la colaboración entre objetos con interfaces incompatibles.

Ejemplo:

Imaginemos que tenemos 2 Apis en nuestro proyecto, por alguna razon que ignoramos por simplicidad el  equipo de desarrollo decide dar de baja la "Api 1" y empezar a utilizar "Api 2". Resulta que tenemos muchos lugares en nuestra aplicación que llaman o utilizan métodos de la "Api 1", por lo que si queremos cambiar a "Api 2" nos tocaría cambiarla en todos los lugares que lo necesiten.

Para resolver esta problemática crearemos un adaptador que nos permita envolver la Api 2

```
// Api 1
class Api {
    constructor() {
        this.operations = function (url, opts, verb) {
            switch (verb) {
                case 'get':
                    // return fetch ...
                    break;
                case 'post':
                    // return fetch ...
                    break;
                default:
                    return
            }
        }
    }
}
```

```
// Clase Api2
class Api2 {
    constructor() {
        this.get = function (url, opts) {
            // return axios.get..
        };
        this.post = function (url, opts) {
            // return axios.post..
        }
    }
}
```
En este caso estamos usando el *Api 2* por debajo de la implementación del adaptador para poder llamar a las funciones de la misma manera que el *Api* pero por debajo estaremos usando la *Api 2*. De manera en la cual podremos reemplazarla facilmente gracias al adaptador.

```
// Adaptador
class ApiAdapter {
    constructor() {
        const api2 = new Api2();
        this.operations = function (url, opts, verb) {
            switch (verb) {
                case 'get':
                    return api2.get(url, opts);
                case 'post':
                    return api2.post(url, opts);
                default:
                    break;
            }
        }
    }
};
```
Para ver la implementación completa puedes revisar el archivo: ***[prototype.js](https://github.com/krarrobo1/design-patterns/blob/master/estructurales/adapter.js)***  en el repositorio.

## Patrón Facade

El patrón Facade disminuye la complejidad general de la aplicación, al mismo tiempo que ayuda a mover dependencias no deseadas a un solo lugar.

**Ejemplo:**

Supongamos que tenemos una aplicacion de pedidos a domicilio, tenemos un servicio que se encarga de notificar al restaurante la orden del cliente. Asi mismo tenemos otro servicio que se encarga de registrar la orden del cliente y otro que se encarga de generar la factura y enviarsela al correo y otro de notificar al repartidor acerca de un nuevo pedido.

En este proceso de realizar un pedido tenemos la participación de 3 servicios. Que colaboran entre sí para cumplir con la solicitud.

En este caso con el patrón Facade ,podemos crear una fachada la cual se encargará de gestionar los 3 servicios y delegar las acciones que debe realizar cada servicio.

```
class Facade:
    def __init__(self, servicio_pedidos, servicio_facturacion, servicio_notificacion):
      self.servicio_pedidos = servicio_pedidos
      self.servicio_facturacion = servicio_facturacion
      self.servicio_notificacion = servicio_notificacion
    
    def hacer_pedido(self):
        servicio_pedidos.registrar_pedido()
        servicio_facturacion.generar_factura()
        servicio_notificacion.enviar_notificacion_repartidor()
		return 


class Pedidos:
	"""
    Este servicio se encarga de gestionar los pedidos
    """
    def registrar_pedido(self):
            pass

    # ...

    def cancelar_pedido(self):
        pass


class Notificacion:
    """
    Este servicio se encarga de enviar notificaciones tanto al cliente como al repartidor y al restaurante
    """

    def enviar_notificacion_cliente(self):
        pass

    # ...

    def enviar_notificacion_repartidor(self):
        pass

class Facturacion:
    """
    Este servicio se encarga de calcular el total de la factura y generar un archivo de la factura.
    """
    def generar_factura(self):
        pass
    
    def calcular_total(self):
        pass
```

Para ver la implementación completa puedes revisar el archivo: ***[prototype.js](https://github.com/krarrobo1/design-patterns/blob/master/estructurales/facade.py)***  en el repositorio.