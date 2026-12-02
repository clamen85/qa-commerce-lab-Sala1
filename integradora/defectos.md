# Reporte de defectos

| ID | Título | Severidad | Requisito | Estado | Prueba que lo detecta |
|---|---|---|---|---|---|
| BUG-01 |  | Crítica / Alta / Media / Baja |  | Abierto |  |
| BUG-04 | El error de código postal muestra datos personales | Alta | RNF-04 | Abierto | [test_error_de_direccion_sin_datos_personales](../tests/web/test_regresion_nocturna.py) |

---

## BUG-01 · <título>

- **Requisito:** <HU/CA/RN>
- **Severidad:** <y por qué>
- **Entorno:** <web, API o móvil; navegador; versión>
- **Datos de prueba:** <usuario, productos, cupón…>

**Pasos para reproducir**

1. 
2. 

**Resultado esperado:**

**Resultado obtenido:**

**Evidencia:** <captura, traza de Playwright, respuesta de la API, log>

## BUG-04 · El error de código postal muestra datos personales

- **Requisito** RNF-04 prohíbe mostrar datos personales en los mensajes de error, incluido el teléfono. CA-10.2 exige un código postal de cinco dígitos.
- **Severidad alta** El mensaje en pantalla expone datos de contacto del cliente.
- **Entorno** Web, Chromium con Playwright.
- **Datos de prueba** Cuenta sintética de la semilla con dominio `example.com`.

**Caso de prueba** Enviar una dirección de compra con un código postal inválido durante el checkout de una cuenta sintética.

**Resultado esperado** El mensaje indica que el código postal debe tener cinco dígitos y omite los datos personales.

**Resultado obtenido** El mensaje de validación incluye el nombre y el teléfono de la cuenta de prueba.

**Evidencia** La ejecución del analista detectó los datos en la alerta de checkout con `tests/web/test_regresion_nocturna.py::test_error_de_direccion_sin_datos_personales[chromium]`.
