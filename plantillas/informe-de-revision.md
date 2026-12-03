# Plantilla de informe de revisión

Usa esta plantilla al revisar una web existente. Conserva una evidencia que el equipo pueda consultar y evita incluir credenciales o datos personales en capturas o registros.

```markdown
# Revisión de [web] · [fecha]

## Alcance y entorno

- Revisión publicada o rama:
- Páginas y recorridos:
- Navegadores, dispositivos, herramientas y accesos utilizados:
- Comprobaciones pendientes o fuera del alcance:

## Resumen

- Hallazgo prioritario y por qué:
- Qué debe resolverse antes de publicar o ampliar el uso:

## Hallazgo [número] · [título]

- Prioridad e impacto para el usuario o para la operación:
- Estado (confirmado o pendiente de verificar):
- Página, componente o archivo:
- Pasos y precondiciones:
- Resultado esperado:
- Resultado observado y evidencia:
- Corrección propuesta:
- Cómo verificar el arreglo:

## Registro de pruebas

| Caso | Entorno y revisión | Resultado | Evidencia o siguiente paso |
|---|---|---|---|
| [caso] | [entorno] | Pasa / falla / pendiente / no aplica | [detalle] |
```

Una prueba pendiente indica qué falta para poder confirmar el resultado. Puedes seleccionar los casos del [Anexo C](../guia-maestra-webs.md#anexo-c--pruebas-de-aceptación-y-regresión) y copiar aquí sus resultados.
