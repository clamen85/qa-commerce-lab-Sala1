# Triage de la regresión nocturna

Worktree `C:\cursos\qacl-triage`, rama `triage/Sala1`. Las pruebas se ejecutaron con el Python de `C:\cursos\qa-commerce-lab\.venv`.

## Clasificación del analista

| Prueba | Clasificación | Evidencia y resultado esperado |
|---|---|---|
| `test_error_de_direccion_sin_datos_personales` | Defecto del producto | Falló en las dos suites previas y en la corrida dirigida. La alerta incluyó el nombre y el teléfono de la cuenta sintética. RNF-04 prohíbe mostrar datos personales en los mensajes de error. |
| `test_subtotal_con_tres_teclados` | Defecto de la prueba | Falló en las tres ejecuciones. CA-09.2 define el subtotal como precio unitario × cantidad. El catálogo semilla fija el precio en $1,299.00, así que el subtotal esperado es $3,897.00 y la aserción original tenía $3,987.00. |
| `test_total_tras_cambiar_cantidad` | Inestable | Pasó en la primera suite y en la corrida dirigida. En la otra suite leyó $1,299.00 tras una espera fija. CA-07.1, CA-09.4 y RN-08 dan $2,598.00 para dos unidades sin cupón y con envío gratis. |

La corrida dirigida del analista terminó con `2 failed, 1 passed in 30.43s` y código de salida 1.

## Cambios de automation

- Conservó las aserciones de privacidad y añadió `xfail(strict=True)` con `BUG-04` como primer identificador libre.
- Corrigió el subtotal esperado a `$3,897.00`, según CA-09.2 y el precio del catálogo semilla.
- Sustituyó la espera fija y la lectura inmediata por `expect(carrito.total).to_have_text("$2,598.00")`.
- Registró [BUG-04 en el reporte de defectos](integradora/defectos.md#bug-04--el-error-de-código-postal-muestra-datos-personales).

## Veredicto del revisor

**Aprobar.** Revisó las tres pruebas y no pidió cambios. El diff conserva las aserciones de privacidad y el importe exacto del total. `git diff --check HEAD` pasó y `git diff HEAD -- app mobile` quedó vacío. El diff contra `main` incluye ocho archivos de referencia en `mobile/pantallas/` que ya estaban en la rama antes de este trabajo.

## Ejecución de pytest

Comando ejecutado por automation y por el revisor desde el worktree.

```powershell
& ../qa-commerce-lab/.venv/Scripts/python.exe -B -m pytest -p no:cacheprovider -rx --tb=no -q tests/web/test_regresion_nocturna.py
```

Automation obtuvo `2 passed, 1 xfailed in 17.61s` con código de salida 0.

Salida de la ejecución independiente del revisor, con código de salida 0.

```text
x..                                                                      [100%]
=========================== short test summary info ===========================
XFAIL tests/web/test_regresion_nocturna.py::test_error_de_direccion_sin_datos_personales[chromium] - BUG-04: el error de código postal muestra datos personales (RNF-04)
2 passed, 1 xfailed in 16.45s
```
