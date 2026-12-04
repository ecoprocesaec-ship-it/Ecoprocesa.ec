# Libro Maestro Ecoprocesa
Versión 0.1 — 2026-12-04. Estado: diseño operativo, pendiente de validación en campo.

## Registro de decisiones
- D01: base inicial Excel, convertible a Google Sheets para Apps Script.
- D02: báscula propia de capacidad nominal informada de 100 kg; verificar placa, tara, calibración y carga segura antes de operar.
- D03: recepción en kg y venta en unidades; no convertir automáticamente kg a unidades.
- D04: disponibilidad comercial = unidades terminadas aptas menos reservas activas; no publicar inventario bruto.
- D05: tarifa informada USD 0,10 por cartón; criterio de liquidación pendiente de confirmación.
- D06: catálogo en rama mejora-catalogo, no publicado; referencias orientativas.

## ECO-03 — Recepción y pesaje
Responsable propuesto: Kevin u operario autorizado. Objetivo: trazabilidad desde ingreso hasta clasificación.
1. Abrir lote con ID único, fecha/hora, proveedor, tipo, comprobante externo (si existe), responsable y ubicación.
2. Registrar cada pesaje con identificador único, lote, fecha/hora, peso bruto, tara, peso neto calculado y operador. Bruto incluye recipiente; nunca superar capacidad verificada de la báscula. Neto = bruto − tara; exigir bruto > tara >= 0.
3. Identificar cada tanda para impedir doble conteo. Registrar correcciones mediante reversión trazable, sin borrar movimientos.
4. Acumular netos válidos en kg; mantener separados peso declarado y peso medido. Si el lote no se pesa íntegramente, marcar parcial y no estimar sin indicar método.
5. Cerrar recepción con confirmación del responsable, ubicación, estado y etiqueta QR con ID del lote. Transferir a clasificación; no sumar stock comercial.

### Contrato de datos propuesto (ajustar a plantilla real)
LOTES: id_lote, fecha, proveedor, tipo, peso_declarado_kg, ubicacion, responsable, estado.
PESAJES: id_pesaje, id_lote, fecha_hora, bruto_kg, tara_kg, neto_kg, operador, id_tanda, estado.
MOVIMIENTOS: id, fecha_hora, lote, origen, destino, cantidad, unidad, operador, referencia.
Apps Script: validar permisos en servidor; usar LockService para escrituras concurrentes, identificadores idempotentes, auditoría y validación de límites. No publicar endpoints de escritura anónimos.

### Pruebas de aceptación pendientes
- 80 kg bruto y 5 kg tara => 75 kg neto; segunda tanda 60 y 5 => total 130 kg.
- Rechazar bruto de 101 kg, tara mayor o igual al bruto, lote inexistente y tanda repetida.
- Recepción parcial visible como tal; sin stock vendible generado.
- Confirmar actualización del tablero después del registro y consistencia con hoja de movimientos.

## Unidades de trabajo
ECO-01 web/catálogo: cambios en rama de revisión; ECO-02 base y Apps Script: plantilla inicial, conexión pendiente; ECO-03 recepción: especificación documentada; ECO-04 clasificación; ECO-05 producción; ECO-06 paquetes/QR; ECO-07 inventario/reservas; ECO-08 ventas/despacho; ECO-09 tablero; ECO-10 costos: pendientes.

## Referencia metodológica
ISO 9001:2015, 8.5.2 (identificación y trazabilidad), 7.1.5 (recursos de seguimiento y medición). Referencia de diseño, no declaración de certificación.
