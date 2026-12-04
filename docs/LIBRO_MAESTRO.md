# Libro Maestro Ecoprocesa
Versión 0.2 — 2026-12-04. Estado: diseño operativo, pendiente de validación en campo.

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

## ECO-04 — Selección y clasificación
Versión de unidad 0.1. Responsable propuesto: Daniel y operarios autorizados; Kevin valida ubicación. Entrada: lote recibido identificado; salida: sublotes separados por destino.
1. Escanear o seleccionar lote y abrir una tanda de clasificación; registrar operador, fecha/hora y peso neto de entrada.
2. Inspeccionar humedad, moho, olores, contaminación, perforaciones, deformación, uniones y resistencia aparente. Aislar material sospechoso de contaminación; no reutilizar ni mezclar hasta evaluación autorizada. Inspección visual no certifica capacidad de carga ni aptitud alimentaria.
3. Clasificar por destino: A = recuperable mediante limpieza/acondicionamiento; B = requiere corte o transformación; C = descarte para gestión autorizada; Q = cuarentena por dudas de calidad o contaminación.
4. Para A y B registrar dimensiones en cm (largo × ancho × alto, indicando si internas o externas), tipo de corrugado simple/doble/por confirmar, cantidad de piezas y peso neto por sublote. B puede generar varias piezas posteriormente; no confundir piezas de entrada con cajas terminadas. Para C y Q registrar kg, motivo y ubicación segregada.
5. Asignar ID único a cada sublote vinculado al lote padre, etiqueta temporal y ubicación. Contabilizar una tanda una sola vez; cerrar con validación del responsable.
6. Transferir A a acondicionamiento, B a producción, C a gestión de residuos y Q a revisión. Ninguna clasificación genera disponibilidad comercial: solo el control final de calidad y empaquetado habilita stock terminado.
### Contrato de datos propuesto
CLASIFICACION: id_tanda, id_lote, fecha_hora, operador, entrada_neta_kg, estado, observaciones.
SUBLOTES: id_sublote, id_tanda, destino, tipo_corrugado, largo_cm, ancho_cm, alto_cm, tipo_medida, piezas_entrada, peso_neto_kg, motivo, ubicacion, estado.
MOVIMIENTOS: referencias a lote/sublote, origen, destino, cantidad, unidad y operador. Validar saldos, idempotencia y concurrencia. Registrar kg y unidades en campos separados; nunca sumar magnitudes distintas.
### Indicadores y pruebas pendientes
- Balance kg = entrada − suma de salidas A/B/C/Q. Tolerancia de pesaje pendiente de definir según báscula; diferencias fuera de tolerancia requieren conciliación antes del cierre.
- Ejemplo ficticio: 80 kg de entrada; A 40 kg, B 25 kg, C 10 kg, Q 5 kg. Balance 0 kg; potencial recuperable 81,25% en masa (no rendimiento final).
- Rechazar cantidades negativas, tanda duplicada, lote inexistente o consumo superior al saldo; verificar que ninguna de estas salidas incremente stock vendible.
- Registrar tiempo de trabajo y piezas clasificadas para productividad; no liquidar automáticamente USD 0,10 en esta estación para evitar pago duplicado. Criterio de unidad pagable pendiente.
### Decisiones pendientes de validación en campo
Criterios dimensionales de agrupación, tolerancias, categorías comerciales propias, condiciones de rechazo, responsables definitivos y formatos físicos de etiqueta. No fijar resistencia o aptitud alimentaria sin evidencia.
Referencia metodológica: ISO 9001:2015, 8.5.2 (trazabilidad) y 8.7 (control de salidas no conformes); no implica certificación.

## Unidades de trabajo
ECO-01 web/catálogo: cambios en rama de revisión; ECO-02 base y Apps Script: plantilla inicial, conexión pendiente; ECO-03 recepción: especificación documentada; ECO-04 clasificación: especificación documentada; ECO-05 producción; ECO-06 paquetes/QR; ECO-07 inventario/reservas; ECO-08 ventas/despacho; ECO-09 tablero; ECO-10 costos: pendientes.

## Referencia metodológica
ISO 9001:2015, 8.5.2 (identificación y trazabilidad), 7.1.5 (recursos de seguimiento y medición). Referencia de diseño, no declaración de certificación.
