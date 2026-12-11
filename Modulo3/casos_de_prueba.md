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
