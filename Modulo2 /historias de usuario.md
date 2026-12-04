1. Registro de usuario
Historia de Usuario:
Como cliente nuevo, quiero registrarme con mi correo electrónico para poder guardar mi historial de compras y agilizar mis futuros pagos.

Criterios de Aceptación:

Dado que estoy en la pantalla de registro,

Cuando ingreso un correo con formato inválido (ej. sin @) y hago clic en "Registrar",

Entonces el sistema debe mostrar un mensaje de error indicando que el correo no es válido y no permitir el registro.

Dado que estoy en la pantalla de registro,

Cuando ingreso datos válidos (correo, contraseña y nombre) y hago clic en "Registrar",

Entonces el sistema debe crear mi cuenta y redirigirme a la página principal con mi sesión iniciada.

2. Catálogo de productos
Historia de Usuario:
Como cliente, quiero ver un catálogo con las fotos, nombres y precios de las prendas disponibles para poder elegir qué ropa quiero comprar.

Criterios de Aceptación:

Dado que estoy en la página principal,

Cuando la página termina de cargar,

Entonces debo ver una cuadrícula con las imágenes, el nombre y el precio de cada producto.

Dado que un producto no tiene stock disponible,

Cuando lo veo en el catálogo,

Entonces debe mostrarse con un mensaje o etiqueta de "Agotado" y el botón de compra deshabilitado.

3. Búsqueda y filtro por talle
Historia de Usuario:
Como cliente, quiero buscar prendas por nombre y filtrarlas por talle para encontrar rápidamente la ropa que se ajuste a mí.

Criterios de Aceptación:

Dado que estoy en el catálogo,

Cuando selecciono el filtro "Talle M",

Entonces la página solo debe mostrar las prendas disponibles en talle M, ocultando el resto.

Dado que estoy en la barra de búsqueda,

Cuando escribo una palabra que no coincide con ningún producto (ej. "xyz"),

Entonces el sistema debe mostrar el mensaje "No se encontraron resultados".

4. Carrito de compras
Historia de Usuario:
Como cliente, quiero agregar y eliminar productos de mi carrito para comprar varias prendas a la vez y corregir mis errores antes de pagar.

Criterios de Aceptación:

Dado que estoy viendo la tarjeta de un producto,

Cuando hago clic en "Agregar al carrito",

Entonces el producto se suma al carrito y el contador numérico del ícono aumenta.

Dado que tengo un producto en la pantalla del carrito,

Cuando hago clic en el botón "Eliminar",

Entonces el producto desaparece de la lista y el monto total del carrito se actualiza automáticamente.

5. Aplicación de cupón de descuento
Historia de Usuario:
Como cliente, quiero ingresar un código de cupón en la pantalla de pago para poder ahorrar dinero en mi compra final.

Criterios de Aceptación:

Dado que estoy en la pantalla de pago con un producto de $100,

Cuando ingreso un cupón válido del 20% y hago clic en "Aplicar",

Entonces el total a pagar debe actualizarse a $80 y mostrarse el descuento aplicado.

Dado que ingreso un cupón que ya expiró,

Cuando hago clic en "Aplicar",

Entonces el sistema debe mostrar un mensaje de error tipo "Cupón inválido o expirado" y mantener el precio original.

