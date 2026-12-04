# Módulo 2: Historias de Usuario - SauceDemo

A continuación, se presentan las 5 Historias de Usuario solicitadas para la página de SauceDemo, con sus criterios de aceptación en formato Gherkin (incluyendo escenarios negativos) y su validación INVEST.

## 1. Login (Iniciar sesión)
**Historia de Usuario:** 
Como usuario registrado, quiero iniciar sesión con mi usuario y contraseña para acceder a mi catálogo de productos.

**Criterios de Aceptación (Gherkin):**
* **Escenario Positivo:** Dado que estoy en la página de login, cuando ingreso el usuario `standard_user` y la contraseña `secret_sauce`, entonces el sistema me redirige a la página de inventario.
* **Escenario Negativo (Contraseña errónea):** Dado que estoy en el login, cuando ingreso una contraseña incorrecta, entonces el sistema muestra el mensaje de error "Username and password do not match".
* **Escenario Negativo (Usuario bloqueado):** Dado que intento entrar con el usuario `locked_out_user`, cuando ingreso la contraseña correcta, entonces el sistema muestra el mensaje "Sorry, this user has been locked out".

**Validación INVEST:** 
* **I**ndependiente: Sí, no depende de otras historias.
* **N**egociable: Sí, se puede discutir el diseño.
* **V**aliosa: Sí, permite el acceso al sistema.
* **E**stimable: Sí, es fácil de calcular.
* **S**mall (Pequeña): Sí, es una sola pantalla.
* **T**estable: Sí, se puede automatizar.

## 2. Ordenar productos
**Historia de Usuario:** 
Como comprador, quiero ordenar los productos por nombre o precio para encontrar más rápido lo que necesito.

**Criterios de Aceptación (Gherkin):**
* **Escenario Positivo:** Dado que estoy en el inventario, cuando selecciono el filtro "Name (A to Z)", entonces los productos se ordenan alfabéticamente.
* **Escenario Positivo:** Dado que selecciono "Price (low to high)", cuando se aplica el filtro, entonces el producto más barato aparece primero.
* **Escenario Negativo (Bug):** Dado que inicio sesión con `problem_user`, cuando aplico un filtro de orden, entonces el sistema no ordena los productos correctamente.

**Validación INVEST:**
* Cumple con todos los criterios (Independiente, Negociable, Valiosa, Estimable, Small, Testable).

## 3. Carrito de compras
**Historia de Usuario:** 
Como comprador, quiero agregar y quitar productos de mi carrito para comprar varios artículos y modificar mi pedido antes de pagar.

**Criterios de Aceptación (Gherkin):**
* **Escenario Positivo:** Dado que estoy en el inventario, cuando hago clic en "Add to cart", entonces el ícono del carrito muestra el número "1".
* **Escenario Positivo:** Dado que estoy en el carrito, cuando hago clic en "Remove", entonces el producto desaparece y el carrito queda vacío.
* **Escenario Negativo (Bug):** Dado que inicio sesión con `problem_user`, cuando hago clic en "Add to cart", entonces el sistema no agrega el producto.

**Validación INVEST:**
* Cumple con todos los criterios.

## 4. Checkout (Pago)
**Historia de Usuario:** 
Como comprador, quiero completar mis datos de envío y confirmar mi compra para recibir mis productos en casa.

**Criterios de Aceptación (Gherkin):**
* **Escenario Positivo:** Dado que tengo productos en el carrito, cuando completo mis datos y hago clic en "Continue", entonces el sistema muestra el resumen de la compra con subtotal y total.
* **Escenario Negativo:** Dado que estoy en el formulario, cuando dejo el campo "First Name" vacío, entonces el sistema muestra un error de validación.
* **Escenario Positivo (Fin):** Dado que estoy en el resumen, cuando hago clic en "Finish", entonces el sistema muestra el mensaje "Thank you for your order!".

**Validación INVEST:**
* Cumple con todos los criterios.

## 5. Logout (Cerrar sesión)
**Historia de Usuario:** 
Como usuario, quiero poder cerrar mi sesión para proteger mi cuenta si uso una computadora compartida.

**Criterios de Aceptación (Gherkin):**
* **Escenario Positivo:** Dado que estoy logueado, cuando abro el menú y hago clic en "Logout", entonces el sistema me redirige a la página de login.
* **Escenario Negativo (Protección):** Dado que ya cerré sesión, cuando presiono el botón "Atrás" del navegador, entonces el sistema no me deja ver el inventario.

**Validación INVEST:**
* Cumple con todos los criterios.
