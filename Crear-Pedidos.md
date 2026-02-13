# Implementación del Patrón Creacional

---

## Módulo: Creación de Pedido

### Problema

La creación del pedido implicaba:

- Validar productos
- Calcular el total
- Crear detalles del pedido
- Guardar en base de datos
- Enviar notificación al usuario

Toda esta lógica estaba mezclada en la vista (`View`), generando:

- Alto acoplamiento
- Violación del principio SRP
- Dificultad para mantenimiento
- Código difícil de probar

---

## Solución Arquitectónica

Se refactorizó la funcionalidad aplicando:

- Clean Architecture
- Principios SOLID
- Patrones Creacionales (Builder + Factory)
- Service Layer

---

###  Service Layer

Se creó **PedidoService** para orquestar el flujo de negocio.

Responsabilidades:

- Obtener usuario
- Construir el pedido usando el Builder
- Invocar la notificación
- Desacoplar la vista de la lógica

La vista ahora solo captura el request y llama al servicio.

---

###  Builder Pattern

Se implementó **Builder**

Permite:

- Construir el pedido paso a paso
- Validar que tenga productos
- Calcular total antes de guardar
- Garantizar consistencia del objeto

Se implementó con **Fluent Interface**.

---

### Factory Pattern

Se implementó **Factory** en **infra/**.

Responsabilidad:

- Decidir qué tipo de notificador usar según variable de entorno.

Comportamiento:

- `ENV_TYPE=PROD` → EmailReal
- `ENV_TYPE=DEV` → EmailMock

Esto permite cambiar comportamiento sin modificar el código del servicio.

---

## Snippet CLave

### service.py

from proyecto.proyecto.Builder import PedidoBuilder
from proyecto.proyecto.Factory import NotificadorFactory
from proyecto.proyecto.models import Usuario


class PedidoService:

    def __init__(self, notificador=None):
        self.notificador = notificador or NotificadorFactory.crear()

    def crear_pedido(self, usuario_id, productos_data):

        usuario = Usuario.objects.get(id=usuario_id)

        pedido = (
            PedidoBuilder()
            .para_usuario(usuario)
            .con_productos(productos_data)
            .calcular_total()
            .build()
        )

        self.notificador.enviar_confirmacion(pedido)

        return pedido