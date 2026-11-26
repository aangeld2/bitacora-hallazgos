# Bitácora de hallazgos de auditoría

Prototipo web para registrar y dar seguimiento a los hallazgos de auditorías internas, externas y TISAX.

**Ver en línea:** https://aangeld2.github.io/bitacora-hallazgos/

Hecho con HTML, CSS y JavaScript, sin librerías ni servidor.

## Qué hace

- Registra hallazgos con descripción, tipo (no conformidad mayor, no conformidad menor u observación), auditoría de origen, responsable y fecha compromiso.
- Detecta automáticamente los hallazgos **vencidos** (fecha compromiso anterior a hoy y sin cerrar) y los marca en rojo.
- Permite **cerrar** hallazgos. Los cerrados se marcan en verde, dejan de contar como abiertos o vencidos y conservan su registro (trazabilidad).
- Muestra indicadores: total, abiertos y vencidos.
- Guarda los datos en el navegador (`localStorage`), así que siguen ahí al recargar la página.

## Cómo se usa

1. Abre la página.
2. Llena el formulario y da clic en **Guardar**.
3. Revisa la tabla: rojo = vencido, verde = cerrado.
4. Cuando el hallazgo se resuelva, da clic en **Cerrar**.

## Pruebas realizadas

Fecha de prueba: 26/11/2026.

| # | Prueba | Resultado esperado | Resultado |
|---|---|---|---|
| 1 | Hallazgo con fecha pasada | Fila roja, vencidos +1, abiertos +1 | ✅ |
| 2 | Hallazgo con fecha futura | Fila normal, abiertos +1 | ✅ |
| 3 | Hallazgo con fecha de hoy | Fila normal, no vencido | ✅ |
| 4 | Cerrar un hallazgo vencido | Fila verde, sin botón, vencidos −1, abiertos −1 | ✅ |
| 5 | Guardar sin descripción | El navegador no lo permite | ✅ |
| 6 | Responsable con espacios ("  Ana  ") | Se guarda como "Ana" | ✅ |
| 7 | Auditoría TISAX | La columna muestra TISAX | ✅ |
| 8 | Recargar la página | Los datos y colores se conservan | ✅ |
| 9 | Total del resumen | Igual al número de filas | ✅ |

## Decisiones de diseño

- **Un hallazgo que vence hoy no está vencido**, porque el responsable todavía tiene ese día para cerrarlo. Se compara con `<`, no con `<=`.
- **La fecha de hoy se toma en hora local** (`toLocaleDateString("en-CA")`) y no en UTC (`toISOString()`). Con UTC, en México la fecha cambiaría a las 6 p. m. y los hallazgos se marcarían vencidos antes de tiempo.
- **Se quitan los espacios sobrantes** (`trim()`) en descripción y responsable, para que "Ana" y "Ana " no cuenten como dos responsables distintos en los reportes.

## Limitaciones conocidas

- **Los datos viven solo en el navegador de cada usuario.** En la empresa se usaría una base de datos central (por ejemplo SharePoint o Dataverse) con permisos por usuario.
- **No hay control de acceso.** Cualquiera que abra la página puede registrar o cerrar hallazgos.
- **Inyección de HTML:** el texto del usuario se inserta con `innerHTML`, así que si alguien escribe etiquetas HTML el navegador las interpreta. Se corregiría creando las celdas con `textContent` en lugar de armar el HTML como texto.
- Todavía no guarda acción correctiva, evidencia de cierre ni fecha de cierre.

## Siguientes mejoras

- Filtro por estatus (abiertos, vencidos, cerrados).
- Conteo por tipo de hallazgo.
- Campos de acción correctiva y evidencia, y registro de la fecha de cierre.
- Versión en Power Apps sobre una lista de SharePoint, con recordatorios de vencimiento por Power Automate.

## Autor

Ángel David Arellano Capistran · UTZAC
