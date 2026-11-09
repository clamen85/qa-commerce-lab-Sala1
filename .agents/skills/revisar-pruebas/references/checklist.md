# Checklist de revisión de pruebas

## Oráculo y aserciones

- [ ] ¿Solo verifica el código de estado (`status_code == 200`, `res.ok`) sin la regla de negocio ni el contrato?
- [ ] ¿El valor esperado sale de la misma respuesta (`x == x`, valores copiados de una ejecución) en lugar de un cálculo propio basado en el requisito?
- [ ] ¿Acepta varios resultados (`in (200, 400)`) cuando el requisito define uno?
- [ ] ¿Afirma un comportamiento que contradice el requisito? (Defecto normalizado: por ejemplo, ver una orden ajena con 200 contradice CA-12.5.)
- [ ] ¿La aserción es tan débil que casi cualquier valor pasa (`"$" in total`)?

## Sincronización y estabilidad

- [ ] ¿Usa `time.sleep`? En Playwright, cambiar por `expect(...)`; en Appium, por `WebDriverWait`.
- [ ] ¿Lee valores de inmediato (`inner_text()`, `.text`) en lugar de usar una aserción que espera?
- [ ] ¿Usa localizadores estructurales (`div > div:nth-child(3)`, XPath por posición) en lugar de rol, etiqueta, accessibility id o resource-id?
- [ ] ¿Depende del orden de ejecución o de datos que deja otra prueba?

## Alcance y mantenimiento

- [ ] ¿Está omitida (`skip`) o en `xfail` sin `reason` que explique por qué y qué defecto la bloquea?
- [ ] ¿Faltan casos negativos o de frontera para la regla que prueba?
- [ ] ¿Repite pasos (inicio de sesión, navegación) que deberían estar en una fixture o un Page Object?

## Datos

- [ ] ¿Usa datos personales que podrían ser reales (correos de gmail.com, hotmail.com, nombres y teléfonos reales)? Deben ser sintéticos y con el dominio `example.com`.
- [ ] ¿Hay credenciales, tokens o claves escritos en el código?
