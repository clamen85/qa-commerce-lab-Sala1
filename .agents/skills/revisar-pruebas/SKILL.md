---
name: revisar-pruebas
description: Revisa pruebas automatizadas (pytest, Playwright, Appium, requests) y reporta aserciones débiles, oráculos copiados de la respuesta, esperas fijas, defectos normalizados, pruebas omitidas sin motivo y datos personales reales. Úsala cuando pidan revisar, auditar o dar retroalimentación sobre pruebas, o antes de aceptar pruebas generadas por un agente. Solo lee y reporta; no modifica archivos.
---

# Revisar pruebas automatizadas

Revisa las pruebas que te indiquen y entrega un reporte de hallazgos. **No modifiques ningún archivo**: el equipo decide qué corregir.

## Pasos

1. Lee los archivos de prueba indicados y las fixtures que usan (`conftest.py`).
2. Para cada prueba, identifica qué requisito verifica. Búscalo en `docs/requisitos.md` (HU, CA, RN o RNF). Si no puedes relacionarla con ninguno, es un hallazgo.
3. Aplica el checklist de [references/checklist.md](references/checklist.md) a cada prueba.
4. Si puedes ejecutar comandos, corre las pruebas revisadas con `pytest <archivo> -q` y anota el resultado. Que pasen **no** significa que estén bien.
5. Entrega el reporte con el formato de abajo.

## Formato del reporte

Una tabla con una fila por hallazgo, ordenada por severidad (alta primero):

| Prueba | Línea | Problema | Severidad | Requisito | Corrección sugerida |
|---|---|---|---|---|---|

- **Alta:** la prueba pasa aunque el sistema esté mal (defecto normalizado, oráculo copiado, aserción que siempre es verdadera) o expone datos personales reales.
- **Media:** la prueba es frágil o lenta (esperas fijas, localizadores estructurales) o no verifica la regla de negocio.
- **Baja:** legibilidad, nombres, falta la referencia al requisito.

Después de la tabla, en una línea: cuántas pruebas revisaste, cuántas tienen al menos un hallazgo alto y el resultado de la ejecución (o «no ejecutadas»).

## Reglas

- Cita el requisito exacto cuando digas cuál es el resultado esperado. Si el requisito es ambiguo, dilo; no lo resuelvas tú.
- Si una prueba afirma un comportamiento que contradice un requisito, sugiere marcarla con `@pytest.mark.xfail(strict=True, reason="BUG-xx: ...")` y reportar el defecto; nunca cambiar la aserción para que pase.
- No inventes problemas: si una prueba está bien, no la incluyas en la tabla.
