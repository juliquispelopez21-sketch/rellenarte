# RellenArte — tienda virtual

Sitio estático responsive para el emprendimiento gastronómico RellenArte, Oruro, Bolivia.

## Funciones
- Catálogo de seis variedades de rellenos de papa y arroz.
- Filtros por tipo de masa.
- Carrito de compras persistente en el navegador.
- Cálculo de subtotales y total.
- Formulario de pedido y preparación del mensaje de WhatsApp.
- Diseño adaptable a celulares, tablets y computadoras.

## Configuración obligatoria para recibir pedidos por WhatsApp
Edita la constante `WHATSAPP_NUMBER` al inicio de `app.js`. Coloca el número comercial boliviano en formato internacional, solo dígitos (591 + celular), sin + ni espacios. Hasta configurar ese número, los clientes podrán explorar el menú y armar el carrito, pero el envío de pedidos no estará habilitado.

El precio inicial de Bs 8 por unidad es referencial y debe confirmarse antes de vender. El costo de delivery, horarios, dirección exacta y disponibilidad se coordinan con el negocio.

## Publicación
Este repositorio está preparado para GitHub Pages. En GitHub abre **Settings → Pages**, selecciona **Deploy from a branch**, elige la rama **main** y la carpeta **/(root)**, y guarda. Espera a que GitHub complete la publicación. La URL será https://juliquispelopez21-sketch.github.io/rellenarte/.

## Alcance técnico
El carrito funciona localmente en el navegador. No incluye pasarela de pago, base de datos, administración de inventario ni cuentas de usuario. Las fotografías del catálogo usan distintas vistas de rellenos bolivianos proporcionadas para el proyecto y se sirven desde `assets/productos-sprite.jpg`.
