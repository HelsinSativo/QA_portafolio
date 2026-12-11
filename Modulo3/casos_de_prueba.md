## 1. Técnicas Formales Aplicadas

### A) Partición de Equivalencia (PE) y Valores Límite (AVL)

* **Campo evaluado:** Zip/Postal Code (Código Postal) en el Checkout.
* **Regla de negocio supuesta:** Debe ser un número de exactamente 5 dígitos (ej. `12345`). No se permiten letras ni espacios.

**Partición de Equivalencia (PE):**
* **Válida:** Número de 5 dígitos (Ej: `12345`).
* **Inválida (Menos dígitos):** Número de 4 dígitos (Ej: `1234`).
* **Inválida (Más dígitos):** Número de 6 dígitos (Ej: `123456`).
* **Inválida (Letras):** Texto (Ej: `ABCDE`).
* **Inválida (Vacío):** Campo en blanco.

**Valores Límite (AVL de 2 valores):**
* `1234` (4 dígitos - Límite inválido inferior)
* `12345` (5 dígitos - Límite válido)
* `123456` (6 dígitos - Límite inválido superior)

---

### B) Tabla de Decisión (Checkout)

**Regla:** Para que el botón "Finish" (Terminar compra) esté habilitado, los campos "First Name", "Last Name" y "Zip Code" deben estar llenos.

| Condición / Acción | R1 | R2 | R3 | R4 |
| :--- | :---: | :---: | :---: | :---: |
| **¿First Name lleno?** | Sí | Sí | No | No |
| **¿Last Name y Zip llenos?** | Sí | No | Sí | No |
| **Acción: Botón Finish** | **Habilitado** | Deshabilitado | Deshabilitado | Deshabilitado |

## 1. Técnicas Formales Aplicadas

### A) Partición de Equivalencia (PE) y Valores Límite (AVL)

* **Campo evaluado:** Zip/Postal Code (Código Postal) en el Checkout.
* **Regla de negocio supuesta:** Debe ser un número de exactamente 5 dígitos (ej. `12345`). No se permiten letras ni espacios.

**Partición de Equivalencia (PE):**
* **Válida:** Número de 5 dígitos (Ej: `12345`).
* **Inválida (Menos dígitos):** Número de 4 dígitos (Ej: `1234`).
* **Inválida (Más dígitos):** Número de 6 dígitos (Ej: `123456`).
* **Inválida (Letras):** Texto (Ej: `ABCDE`).
* **Inválida (Vacío):** Campo en blanco.

**Valores Límite (AVL de 2 valores):**
* `1234` (4 dígitos - Límite inválido inferior)
* `12345` (5 dígitos - Límite válido)
* `123456` (6 dígitos - Límite inválido superior)

---

### B) Tabla de Decisión (Checkout)

**Regla:** Para que el botón "Finish" (Terminar compra) esté habilitado, los campos "First Name", "Last Name" y "Zip Code" deben estar llenos.

| Condición / Acción | R1 | R2 | R3 | R4 |
| :--- | :---: | :---: | :---: | :---: |
| **¿First Name lleno?** | Sí | Sí | No | No |
| **¿Last Name y Zip llenos?** | Sí | No | Sí | No |
| **Acción: Botón Finish** | **Habilitado** | Deshabilitado | Deshabilitado | Deshabilitado |

---

### C) Transición de Estados (Carrito)

| Estado Actual | Evento | Siguiente Estado |
| :--- | :--- | :--- |
| Carrito Vacío | Clic en "Add to cart" | Carrito con Productos |
| Carrito con Productos | Clic en "Remove" | Carrito Vacío |
| Carrito con Productos | Clic en "Checkout" | Pantalla de Checkout |
| Pantalla de Checkout | Clic en "Cancel" | Carrito con Productos |
| Pantalla de Checkout | Clic en "Finish" (Compra exitosa) | Compra Finalizada |

---

## 2. Matriz de Trazabilidad

| Requisito (HU) | Casos de Prueba | Estado | Defectos |
| :--- | :---: | :---: | :---: |
| **HU-01** Login | CP-01 a CP-06 | 6/6 Ejecutados | — |
| **HU-02** Ordenar productos | CP-07 a CP-12 | 6/6 Ejecutados | — |
| **HU-03** Carrito | CP-13 a CP-18 | 6/6 Ejecutados | — |
| **HU-04** Checkout | CP-19 a CP-24 | 6/6 Ejecutados | — |
| **HU-05** Logout | CP-25 a CP-30 | 6/6 Ejecutados | — |
---

## 3. Los 30 Casos de Prueba (Detallados)

### HU-01: Login (6 casos)
* **CP-01 (Positivo):** Ingresar con `standard_user` y clave `secret_sauce`. **Esperado:** Redirige al inventario.
* **CP-02 (Negativo):** Ingresar usuario válido y clave incorrecta. **Esperado:** Mensaje `"Username and password do not match"`.
* **CP-03 (Negativo):** Dejar campos vacíos y hacer clic en Login. **Esperado:** Mensaje `"Username is required"`.
* **CP-04 (Negativo):** Ingresar usuario bloqueado `locked_out_user`. **Esperado:** Mensaje `"Sorry, this user has been locked out"`.
* **CP-05 (Límite):** Ingresar usuario con espacios antes (` standard_user`). **Esperado:** El sistema debe fallar o recortar el espacio.
* **CP-06 (Seguridad):** Ingresar inyección SQL en el usuario. **Esperado:** El sistema rechaza el acceso de forma segura.

### HU-02: Ordenar productos (6 casos)
* **CP-07 (Positivo):** Seleccionar filtro `"Name (A to Z)"`. **Esperado:** Productos ordenados alfabéticamente.
* **CP-08 (Positivo):** Seleccionar filtro `"Price (low to high)"`. **Esperado:** El producto más barato aparece primero.
* **CP-09 (Negativo):** Iniciar sesión con `problem_user` y ordenar. **Esperado:** *(Bug real)* El orden no se aplica correctamente.
* **CP-10 (UI):** Verificar que el menú desplegable de filtros se vea bien en móvil. **Esperado:** El menú es usable.
* **CP-11 (Funcional):** Aplicar un filtro y luego cambiarlo a otro. **Esperado:** El sistema debe actualizar el orden sin recargar la página.
* **CP-12 (Regresión):** Aplicar un filtro y verificar que los botones `"Add to cart"` sigan funcionando. **Esperado:** Se pueden agregar productos.

### HU-03: Carrito de compras (6 casos)
* **CP-13 (Positivo):** Hacer clic en `"Add to cart"` de la mochila. **Esperado:** El ícono del carrito muestra `"1"`.
* **CP-14 (Positivo):** Agregar dos productos distintos. **Esperado:** El ícono muestra `"2"`.
* **CP-15 (Positivo):** Entrar al carrito y hacer clic en `"Remove"`. **Esperado:** El producto desaparece y el contador baja.
* **CP-16 (Negativo):** Intentar ir al checkout con el carrito vacío. **Esperado:** El botón de checkout debe estar deshabilitado.
* **CP-17 (Límite):** Agregar todos los productos disponibles (6 productos). **Esperado:** El contador debe mostrar `"6"` y no romperse.
* **CP-18 (Seguridad):** Modificar la cantidad de un producto a un número negativo (si se pudiera). **Esperado:** El sistema debe rechazarlo.

### HU-04: Checkout / Pago (6 casos)
* **CP-19 (Positivo):** Llenar todos los campos con datos válidos y hacer clic en `"Continue"`. **Esperado:** Avanza al resumen de compra.
* **CP-20 (Negativo):** Dejar el campo `"First Name"` vacío. **Esperado:** Mensaje de error `"First Name is required"`.
* **CP-21 (AVL):** Ingresar un Zip Code de 4 dígitos. **Esperado:** Error de validación.
* **CP-22 (AVL):** Ingresar un Zip Code de 5 dígitos (válido). **Esperado:** Acepta el campo.
* **CP-23 (Positivo):** Hacer clic en `"Finish"` en la pantalla de resumen. **Esperado:** Muestra el mensaje `"Thank you for your order!"`.
* **CP-24 (Cálculo):** Validar que el total en el resumen sea la suma de los productos + impuesto. **Esperado:** El total es correcto matemáticamente.

### HU-05: Logout (6 casos)
* **CP-25 (Positivo):** Abrir menú hamburguesa y hacer clic en `"Logout"`. **Esperado:** Redirige al login.
* **CP-26 (Negativo):** Después del logout, presionar el botón `"Atrás"` del navegador. **Esperado:** El sistema no permite ver el inventario, redirige al login.
* **CP-27 (Seguridad):** Intentar acceder a una URL directa del inventario sin estar logueado. **Esperado:** Redirige al login.
* **CP-28 (UI):** Verificar que el menú de logout se cierre al hacer clic fuera de él. **Esperado:** El menú se cierra.
* **CP-29 (Funcional):** Hacer logout y volver a loguearse con el mismo usuario. **Esperado:** El login es exitoso.
* **CP-30 (Funcional):** Hacer logout y loguearse con un usuario diferente. **Esperado:** El carrito se limpia y muestra los datos del nuevo usuario.
