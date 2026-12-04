# Glosario personal

Created time: 26 de noviembre de 2026 0:14

Testing de software: Actividades para evaluar la calidad de un producto y reducir el riesgo de que falle en producción. Ejemplo: probar el checkout de una tienda de ropa antes de publicarla.

Calidad: Grado en que el producto cumple los requisitos y satisface al usuario. Ejemplo: que la talla pedida llegue correcta y a tiempo.

Error: Equivocación humana que produce un resultado incorrecto. Ejemplo: el dev confunde el talle "M" con "L" al programar el filtro.

Defecto (bug): Imperfección en el código, requisito o documento. Ejemplo: el filtro por talle no filtra por "S".

Falla: Comportamiento observable distinto al esperado al ejecutar el defecto. Ejemplo: el usuario filtra "S" y ve talles "L".

Causa raíz: Motivo de fondo que originó el error. Ejemplo: el requisito no especificaba los talles disponibles.

Debugging (depuración): Actividad del desarrollador para localizar y corregir la causa de un defecto. Ejemplo: el dev revisa el código del filtro y corrige la condición.

QA (Quality Assurance): Enfoque preventivo sobre el proceso para introducir menos defectos. Ejemplo: revisar las historias de usuario antes de que se desarrollen.

QC (Quality Control): Enfoque correctivo sobre el producto; el testing es su actividad principal. Ejemplo: ejecutar casos de prueba sobre el carrito.

Testing: Actividad concreta de evaluar el producto. Ejemplo: ejecutar 30 casos de prueba en SauceDemo.

Los 7 principios del testing: Reglas base que guían la práctica del testing (no se puede probar todo, shift-left, etc.). Ejemplo: priorizar por riesgo en vez de probar todas las combinaciones.

Pruebas exhaustivas: Intentar probar todas las combinaciones posibles, lo cual es imposible. Ejemplo: no puedo probar todas las tallas, colores y cupones a la vez.

Shift-left: Mover las actividades de calidad lo más temprano posible en el ciclo. Ejemplo: revisar los criterios de aceptación en el refinamiento.

Paradoja del pesticida: Repetir las mismas pruebas deja de encontrar defectos nuevos. Ejemplo: actualizar los casos del carrito con nuevos escenarios cada sprint.

Falacia de la ausencia de defectos: Un sistema sin bugs puede ser inútil si no cumple la necesidad del usuario. Ejemplo: una tienda sin errores técnicos pero que no permite pagar con tarjeta.

Proceso de pruebas: Conjunto de actividades: planificación, monitoreo, análisis, diseño, implementación, ejecución y cierre. Ejemplo: planificar → diseñar casos → ejecutar → reportar.

Testware: Productos que genera el proceso de pruebas (plan, casos, datos, scripts, informes). Ejemplo: el plan de pruebas y los 30 casos del carrito.

Base de prueba: Todo lo que usas para saber qué debe hacer el sistema. Ejemplo: la historia de usuario "aplicar cupón".

Condición de prueba: Aspecto que se debe verificar. Ejemplo: el cupón vencido no debe aplicar.

Caso de prueba: Conjunto de pasos, datos y resultado esperado. Ejemplo: aplicar cupón DESC20 sobre $100 y esperar $80.

Nivel de prueba: Etapa del desarrollo donde se prueba (componente, integración, sistema, aceptación). Ejemplo: prueba de sistema sobre toda la tienda.

Prueba unitaria (componente): Prueba una unidad aislada de código. Ejemplo: probar la función que calcula el subtotal.

Prueba de integración: Verifica la interacción entre componentes o sistemas. Ejemplo: carrito conectado con la pasarela de pago.

Prueba de sistema: Prueba el sistema completo de punta a punta. Ejemplo: comprar un polo desde la búsqueda hasta la boleta.

Prueba de aceptación (UAT): Verifica que el sistema sirve al negocio y al usuario. Ejemplo: el dueño de la tienda aprueba el flujo de compra.

Prueba funcional: Evalúa qué hace el sistema (reglas de negocio y flujos). Ejemplo: agregar un polo al carrito.

Prueba no funcional: Evalúa cómo lo hace (rendimiento, seguridad, usabilidad). Ejemplo: la tienda carga en menos de 2 segundos.

Prueba de caja negra / caja blanca: Caja negra se basa en la especificación sin ver el código; caja blanca se basa en la estructura interna. Ejemplo: caja negra = probar el cupón desde la UI; caja blanca = revisar la función que lo calcula.

Retest (prueba de confirmación): Verifica que un defecto corregido ya no ocurre. Ejemplo: repetir los pasos del bug del filtro "S" tras el fix.

Prueba de regresión: Verifica que un cambio no rompió lo que ya funcionaba. Ejemplo: tras corregir el filtro, probar que el carrito sigue funcionando.
