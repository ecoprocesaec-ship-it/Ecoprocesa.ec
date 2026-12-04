# Libro Maestro Ecoprocesa
Versión 0.9 — 2026-12-04. Estado: diseño operativo, pendiente de validación en campo.

## Registro de decisiones
- D01: base inicial Excel, convertible a Google Sheets para Apps Script.
- D02: báscula propia de capacidad nominal informada de 100 kg; verificar placa, tara, calibración y carga segura antes de operar.
- D03: recepción en kg y venta en unidades; no convertir automáticamente kg a unidades.
- D04: disponibilidad comercial = unidades terminadas aptas menos reservas activas; no publicar inventario bruto.
- D05: tarifa informada USD 0,10 por cartón; criterio de liquidación pendiente de confirmación.
- D06: catálogo en rama mejora-catalogo, no publicado; referencias orientativas.

## ECO-00 — Gobierno empresarial y metodología documental transversal
Versión de unidad 0.1. Incorporada por solicitud del 2026-12-04. Aplicar el enfoque de sistemas y mecánicas empresariales adaptado previamente en GeoPro y Technical Optometry, inspirado en Álvaro Luque. No se declara reproducción literal de su metodología ni certificación: las áreas siguientes son una adaptación propia, pendiente de cotejar con fuentes primarias.
### Sistemas empresariales e indicadores
- Dirección y liderazgo: objetivos, decisiones, responsables, delegación, reuniones y cierre de compromisos. Indicador: acciones cerradas a tiempo.
- Comercial y marketing: oferta por SKU, segmentos, captación, consultas, cotizaciones, conversión, ventas, recurrencia y seguimiento posventa. Distinguir alcance de resultados comerciales; no publicar existencias no validadas.
- Operaciones y calidad: ECO-03 a ECO-08, seguridad, trazabilidad, capacidad, mermas, tiempos y cumplimiento de entregas.
- Finanzas: ECO-10, costos, margen, facturación, cobros, flujo de caja, presupuesto y reinversión; separar ingresos de utilidad.
- Talento humano: roles, perfiles, selección, inducción, capacitación, desempeño, seguridad, compensación y capacidad; matriz de responsabilidades y sustitución de puestos críticos. No depender de una sola persona.
- Innovación y tecnología: ECO-01/02/09, maquinaria, automatización, experimentos controlados y aceptación técnica.
- Expansión: evaluar demanda, capacidad, margen, riesgo y capital antes de ampliar; pruebas piloto antes de escalar.
- Cultura, aprendizaje y mejora continua: registrar incidentes, brechas, hipótesis, lecciones y acciones; usar indicadores verificables. P.I.C. queda como término pendiente de definición con fuente primaria, no inferir significado.
### Mecánica de supervisión
Cada unidad de trabajo tendrá código, objetivo, requisito, estado esperado, estado observado, evidencia, brecha validada o hipótesis, acción, responsable, prioridad, plazo, medios/insumos, indicador, criterio de aceptación, versión y evidencia de cierre. Revisión diaria breve propuesta, semanal de indicadores y mensual de estrategia; periodicidad pendiente de aprobar.
### Protocolo documental y publicación
Recuperar antes de reconstruir; verificar antes de afirmar; documentar después de aprobar. Consultar Libro Maestro y antecedentes antes de iniciar; registrar unidad y versión; preparar borrador y pruebas; contrastar evidencia y resolver discrepancias; obtener aprobación del responsable; actualizar Libro Maestro con cambios y limitaciones; publicar únicamente versión autorizada; verificar enlace, funcionamiento, privacidad y evidencia de publicación; archivar resultados, correcciones y aprendizajes. Publicación no equivale a validación de la operación.
Estados: propuesto, documentado, en desarrollo, en prueba, aprobado, publicado, verificado, bloqueado, archivado. No avanzar por mera declaración. Para publicación comercial verificar datos propios, stock, imágenes autorizadas, precios y contactos; para difusión externa verificar audiencia, objetivo, contenido, autorización y métricas; para software verificar pruebas, permisos, entorno, reversión y versión.
### Repositorios y clasificación documental
GitHub: fuente versionada del código y Libro Maestro técnico (rama mejora-catalogo, sin publicar). Drive empresarial: estructura creada con 01 Libro Maestro, 02 Base de datos operativa, 03 Procedimientos y manuales, 04 Desarrollo tecnológico y 05 Reportes e indicadores. Definir una única versión rectora y referencias cruzadas; no mantener copias editables divergentes. Datos de clientes, inventario real y finanzas deben permanecer privados; no subirlos al repositorio público.
### Pendientes
Validar adaptación de sistemas con materiales originales de Álvaro Luque; definir responsables, periodicidad, objetivos e indicadores meta. Crear registro de unidades, matriz de responsabilidades y bitácora de publicación; vincular Drive y GitHub. No implica implementación ni aprobación final de los nuevos criterios.
Referencias de continuidad: GeoPro_Registro_Maestro_Supervision.md y Libro_Maestro_SmartRisk_v2_3.pdf (antecedentes recuperados; cotejo íntegro pendiente); ISO 9001:2015, 4.4, 5.3, 7.5, 9.1 y 10.3 como referencia de diseño.
 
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

## ECO-05 — Producción, corte y acondicionamiento
Versión de unidad 0.1. Responsable propuesto: Daniel; ejecución por operarios capacitados. Entrada: sublotes A/B autorizados; salida: cajas aptas para empaquetar, reproceso y residuos segregados.
1. Abrir orden de producción con ID único, sublote, ruta A (limpieza) o B (transformación), referencia propia de caja, dimensiones objetivo, cantidad prevista, turno y responsable.
2. Antes de operar maquinaria: verificar evaluación de riesgos, resguardos, parada de emergencia, estado eléctrico y mecánico, capacitación y autorización. No operar maquinaria artesanal hasta validación técnica de seguridad. Aislar energías antes de limpieza interna, ajustes o desatascos; no retirar resguardos durante operación.
3. Registrar inicio y fin, máquina o puesto manual, operarios, paradas y motivo; consumir únicamente material disponible del sublote, descontando kg y piezas en registros separados.
4. Acondicionar y/o transformar según orden aprobada; registrar dimensiones reales, tipo de corrugado y resultados de inspección de humedad, limpieza, integridad y conformidad dimensional. No declarar carga admisible sin evidencia.
5. Registrar cajas terminadas aptas, unidades rechazadas, unidades pendientes de reproceso y kg de recortes/residuos. Separar material sospechoso de contaminación. El reproceso mantiene identificación y no duplica producción ni pago.
6. Validar resultados y transferir cajas aptas a ECO-06 para empaquetado y etiquetado. Hasta entonces no se publican como disponibles para venta. Conciliar balance de masa incluyendo material en proceso y diferencias de medición.
### Datos propuestos
ORDENES_PRODUCCION: id_orden, id_sublote, referencia, ruta, maquina, turno, responsable, inicio, fin, objetivo_unidades, estado.
REGISTROS_PRODUCCION: id_registro, id_orden, operador, entrada_kg, piezas_entrada, aptas_unidades, rechazo_unidades, reproceso_unidades, salida_apta_kg, rechazo_kg, reproceso_kg, recortes_kg, saldo_proceso_kg, minutos_trabajo, minutos_parada, motivo, aprobador.
Control: identificadores idempotentes, bloqueo de escritura concurrente, validación de saldo y auditoría. Correcciones mediante reversión registrada. Si varias personas participan, registrar contribución sin multiplicar unidades.
### Indicadores y liquidación
- Productividad = cajas aptas / horas efectivas de operación; productividad laboral = cajas aptas / horas-persona.
- Rendimiento en masa = kg de cajas aptas / kg consumidos × 100; no equiparar piezas de entrada con cajas de salida.
- Propuesta de liquidación: USD 0,10 por caja terminada aprobada, una sola vez, con responsable beneficiario y aprobación administrativa. No asumir que aplica por operario ni que incluye costos de energía, mantenimiento o materia prima. Confirmar acuerdo y alcance antes de activar pagos.
- Ejemplo ficticio: 1.000 cajas aptas en 5 horas efectivas = 200 cajas/h; valor provisional USD 100. Si 40 cajas rechazadas adicionales, no incluirlas en liquidación propuesta.
### Criterios de aceptación pendientes
Rechazar orden sin lote válido, consumo superior al saldo, registros duplicados y cantidades negativas; verificar que reproceso no duplique unidades aptas ni pagos y que no exista disponibilidad comercial antes de ECO-06. Conciliar pesajes con tolerancia validada. Verificar seguridad de máquinas en campo, especificaciones dimensionales y aprobación de tarifa.
Referencia metodológica: ISO 9001:2015, 8.5.1, 8.5.2 y 8.7; ISO 12100:2010 para evaluación y reducción de riesgos de maquinaria. No implica certificación.

## ECO-06 — Empaquetado, etiquetado QR y liberación comercial
Versión de unidad 0.1. Responsable propuesto: operario de empaque; Kevin valida conteo, ubicación y liberación. Entrada: cajas aptas de ECO-05; salida: paquetes identificados y unidades disponibles.
1. Seleccionar orden de producción y referencia propia (SKU) con dimensiones, tipo de corrugado y condición. Mantener un solo SKU y lote de origen por paquete en la fase inicial; no usar códigos de terceros como SKU propios.
2. Contar y agrupar cajas en paquetes manejables; 25 unidades como formato inicial orientativo, configurable por dimensión, peso, pedido y ergonomía. Registrar cantidad real, incluso paquetes incompletos. No exceder capacidad verificada de equipos ni límites de manipulación definidos en evaluación de riesgos.
3. Generar ID único de paquete (ejemplo PK-20261204-000001) y etiqueta con QR que contiene únicamente identificador estable; incluir texto legible: SKU, dimensiones, corrugado, unidades, lote, fecha, ubicación y estado. No incluir datos personales ni precios internos. Reimpresión conserva ID y deja auditoría; no crea stock.
4. Escanear etiqueta y asignar ubicación física (zona/pasillo/posición según plano real pendiente). Verificar coincidencia de conteo, condición, integridad del empaque y legibilidad. Estado inicial PENDIENTE; liberar únicamente tras validación autorizada y almacenamiento confirmado.
5. Al liberar, transferir cantidad desde producción apta no empacada a inventario terminado mediante movimiento único e idempotente. El saldo vendible es inventario terminado apto menos reservas activas; no sumar paquetes y unidades como si fueran cantidades independientes. La web consulta solo disponibilidad agregada por SKU, sin datos internos.
6. Si se abre un paquete, registrar fraccionamiento: cerrar el ID anterior, crear identificadores hijos para saldos o cantidades separadas y conservar vínculo, lote, reservas y cantidad total. No alterar stock por reempaque; despachos, daños y ajustes se registran mediante movimientos autorizados. Segregar paquetes no conformes.
### Contrato de datos propuesto
PRODUCTOS: sku, descripción, largo_cm, ancho_cm, alto_cm, tipo_medida, corrugado, condición, activo.
PAQUETES: id_paquete, sku, id_lote, id_orden, id_padre, unidades_iniciales, fecha_hora, ubicación, operador, aprobador, estado.
MOVIMIENTOS: id_evento, id_paquete, sku, lote, origen, destino, unidades, operador, fecha_hora, referencia, idempotencia. Saldo y reservas se calculan a partir de registros válidos; no editar directamente cantidades acumuladas. Escrituras serializadas y auditadas mediante Apps Script; conciliación si falla una operación compuesta.
### Ejemplo y aceptación
- Simulación: 1.000 cajas aptas de un mismo SKU/lote producen 40 paquetes de 25. Si se reservan 250 unidades, quedan 750 vendibles sin modificar el stock físico de 1.000 hasta despacho.
- Una tanda de 63 unidades genera 2 paquetes de 25 y 1 de 13, sin pérdida de saldo.
- Rechazar conteos nulos/negativos, doble escaneo de liberación, SKU/lote inconsistente y empaquetado mayor al saldo apto. Verificar reimpresión, fraccionamiento con reservas, escaneo desde celular y actualización de tablero tras cada movimiento. Probar que el catálogo no muestra paquetes pendientes o en cuarentena.
### Pendientes
Validar tamaño y peso de paquetes, material de envoltura, impresora/etiquetas, mapa físico, responsables, catálogo de SKU y política de reservas. Implementar y probar Google Sheets/Apps Script y publicación de disponibilidad; el presente documento no implica conexión activa.
Referencia metodológica: ISO 9001:2015, 8.5.2 (identificación y trazabilidad), 8.5.4 (preservación), 8.6 (liberación). QR como identificador interno, sin afirmar conformidad GS1.

## ECO-07 — Inventario y reservas comerciales
Versión de unidad 0.1. Responsables propuestos: Kevin (custodia y conciliación), Daniel, Jéssica y Erika (consulta y reservas según permisos), Erika (supervisión de ajustes). Entrada: paquetes liberados en ECO-06. Unidad física de control: paquete QR; unidad de venta: caja. Preferir paquetes completos y permitir fraccionamiento controlado cuando el pedido lo requiera.
### Procedimiento
1. Mostrar inventario por SKU, lote, ubicación y paquete. Distinguir stock físico total, stock apto liberado, stock en cuarentena o bloqueado, reservas vigentes y stock disponible. No sumar paquetes a unidades.
2. El vendedor identifica SKU, cantidad, cliente/pedido y plazo de reserva. El sistema vuelve a consultar el saldo bajo bloqueo de escritura antes de confirmar, asigna paquetes específicos o cantidades dentro de paquetes, y registra ID de reserva, responsable, fecha y vencimiento. No permite reservas superiores al saldo libre. Una cotización sin reserva no compromete existencias.
3. Estados de reserva: activa, confirmada (pedido comprometido), vencida, cancelada, despachada. Activa y confirmada pendientes de despacho descuentan disponibilidad; una reserva vencida o cancelada libera únicamente su saldo pendiente. Confirmación no duplica descuento. Plazo de reserva configurable, pendiente de aprobación.
4. Kevin prepara el pedido escaneando paquetes asignados. Si hay fraccionamiento, mantener vínculo padre-hijos y reasignar las cantidades reservadas sin duplicación. Despacho parcial reduce simultáneamente stock físico apto y saldo reservado por la misma cantidad. La entrega y validación final corresponden a ECO-08.
5. Conciliar diferencias físicas mediante conteo y ajuste autorizado con motivo, evidencia y auditoría; bloquear paquetes dañados, impedir que sus unidades se vendan y resolver reservas afectadas antes de confirmar nuevos pedidos. Nunca corregir stock borrando movimientos.
6. Tablero interno recalcula tras cada registro confirmado; catálogo público consulta solo SKU y disponibilidad agregada, con fecha de actualización, sin clientes, ubicaciones internas ni costos. No prometer actualización en tiempo real mientras no se pruebe conexión y latencia.
### Reglas y contrato de datos
Disponible por SKU = unidades físicas aptas liberadas − saldo de reservas activas/confirmadas sobre esas unidades; excluir cuarentena y bloqueos. Si el resultado es negativo, bloquear ventas y conciliar, no ocultar inconsistencia. Reservas no reducen inventario físico hasta despacho.
RESERVAS: id_reserva, id_pedido, sku, cantidad, vendedor, fecha_hora, vencimiento, estado, idempotencia.
ASIGNACIONES: id_asignacion, id_reserva, id_paquete, unidades, unidades_despachadas, unidades_liberadas, estado.
EVENTOS_INVENTARIO: id_evento, tipo, id_paquete, id_reserva, sku, unidades, fecha_hora, operador, motivo, idempotencia.
Apps Script: centralizar todas las escrituras autorizadas en el mismo proyecto, usar LockService.getScriptLock(), releer y validar saldos dentro del bloqueo, registrar eventos idempotentes y reconciliar operaciones incompletas. Sheets no ofrece transacciones de base de datos; evitar edición directa de hojas de movimientos y diseñar recuperación ante fallos. Roles verificados en servidor. No habilitar escritura anónima desde web.
### Pruebas de aceptación pendientes
- 1.000 cajas aptas, 250 reservadas: 750 disponibles. Segundo vendedor reserva 500: 250 disponibles. Solicitud concurrente de 300 debe rechazarse si solo quedan 250.
- Despachar las primeras 250: físico apto 750, reservado pendiente 500, disponible 250. Cancelar las 500 restantes: físico 750, reservado 0, disponible 750.
- Dos vendedores intentan reservar simultáneamente las últimas 100 cajas: solo una reserva de 100 se confirma. Reintentar mismo ID no duplica registro.
- Probar vencimiento, despacho parcial, fraccionamiento, cuarentena, recuperación tras error de escritura, permisos y conciliación. Validar actualización automática del tablero y catálogo sin exponer información interna.
### Pendientes
Aprobar duración de reserva, prioridad comercial, política de fraccionamiento, permisos y frecuencia de conteos; implementar y probar ECO-02 (Sheets/Apps Script) y conexión de catálogo. No existe inventario real cargado ni automatización verificada.
Referencia metodológica: ISO 9001:2015, 8.5.2 (identificación y trazabilidad) y 8.5.4 (preservación). No implica certificación.

## ECO-08 — Ventas, administración de pedidos y despacho
Versión de unidad 0.1. Responsables propuestos: Daniel, Jéssica y Erika registran y administran pedidos según permisos; Kevin prepara y despacha; administración verifica condiciones comerciales y cobros.
1. Crear pedido con ID único, cliente, contacto, vendedor, fecha, fecha comprometida de entrega, dirección o modalidad de retiro, observaciones y líneas por SKU, cantidad, precio acordado y descuentos autorizados. Separar cotización de pedido confirmado.
2. Vincular cada línea a reservas ECO-07; confirmar solo cantidades con saldo reservado válido. Si hay faltantes, registrar pendiente de producción como demanda no cubierta, sin prometer stock inexistente. No duplicar reservas al confirmar.
3. Tablero de pedidos: borrador, cotizado, pendiente de stock, reservado, confirmado, en preparación, listo, parcialmente despachado, despachado, entregado, cancelado. Separar estado de pago (pendiente, parcial, pagado, conciliado) del estado logístico. Mantener historial de responsables, fechas y cambios.
4. Kevin recibe una lista de preparación por pedido, SKU, lote, ubicación, paquete QR y unidades. Escanear paquetes, verificar cantidad y calidad, registrar diferencias y fraccionamientos según ECO-06/07. No descontar stock nuevamente al preparar.
5. Registrar despacho autorizado con ID único, transportista o retiro, fecha, unidades efectivas por línea, evidencia y receptor cuando corresponda. Reducir stock físico apto y saldo reservado en la misma operación lógica; en despacho parcial conservar el saldo pendiente. Confirmación de entrega posterior no vuelve a descontar stock.
6. Cancelación libera solo saldo reservado no despachado; devoluciones se registran separadamente y pasan inspección antes de reincorporar stock apto. Cambios de cantidad, precio o fecha requieren registro y autorización según rol.
7. Tablero muestra pedidos por fecha comprometida, vendedor, cliente, saldo pendiente, estado, alertas de atraso y próximos despachos; filtros por responsable y estado. Monitor de bodega muestra únicamente datos operativos necesarios, sin contactos ni precios. Catálogo público muestra disponibilidad agregada, no datos de pedidos.
### Contrato de datos propuesto
CLIENTES: id_cliente, nombre, contacto, datos_entrega, activo. Acceso restringido.
PEDIDOS: id_pedido, id_cliente, vendedor, fecha, fecha_comprometida, modalidad, estado_logistico, estado_pago, observaciones.
LINEAS_PEDIDO: id_linea, id_pedido, sku, cantidad_solicitada, precio_unitario, descuento, id_reserva (o relación de múltiples reservas), estado.
DESPACHOS: id_despacho, id_pedido, fecha, responsable, modalidad, evidencia, estado.
DETALLE_DESPACHO: id_detalle, id_despacho, id_linea, id_paquete, id_reserva, unidades.
EVENTOS_PEDIDO: id_evento, id_pedido, estado_anterior, estado_nuevo, fecha_hora, operador, motivo, idempotencia.
Pagos: registrar referencias y montos autorizados; no sustituye facturación fiscal ni contabilidad. No almacenar datos de tarjetas. Control de acceso, auditoría y escritura serializada en Apps Script conforme ECO-07.
### Ejemplo y aceptación
Pedido ficticio de 300 cajas: reserva 300; despacho 200; quedan 100 pendientes y reservadas. Si se cancela saldo restante, liberar 100 sin modificar lo ya despachado. Probar pedidos simultáneos, faltantes, múltiples SKU, modificación de fecha, despacho parcial, reintento idempotente, devolución y restricciones de rol. Alertar pedidos vencidos no entregados y distinguir atraso de preparación y entrega.
Indicadores: pedidos abiertos, unidades comprometidas pendientes, pedidos listos, entregas a tiempo, pedidos atrasados y saldo comercial pendiente de cobro. Entregas a tiempo = pedidos entregados dentro del compromiso / pedidos entregados con fecha comprometida válida.
### Pendientes
Validar política de precios, descuentos, crédito, reservas, responsables, transporte, evidencia de entrega e integración contable. Implementar y probar Sheets/Apps Script y tablero. No hay pedidos reales registrados ni automatización activa.
Referencia metodológica: ISO 9001:2015, 8.2.3 (revisión de requisitos), 8.5.2 (trazabilidad), 8.6 (liberación). No implica certificación.

## ECO-09 — Cabina de Control Ecoprocesa
Versión de unidad 0.1. Objetivo: centralizar información operativa, comercial y administrativa a partir de los registros ECO-03 a ECO-08, sin solicitar recuentos telefónicos ni duplicar digitación.
### Vistas y permisos propuestos
- Monitor de bodega (modo lectura, pantalla completa): kg recibidos y pendientes de clasificación, cajas en proceso, producción apta del turno, paquetes liberados, cajas disponibles y comprometidas, pedidos por preparar y alertas de despacho. Sin datos personales, precios ni costos.
- Kevin: recepción, ubicaciones, escaneo QR, preparación y despacho; conciliación autorizada.
- Daniel: producción, órdenes, calidad, productividad, consulta y reservas comerciales autorizadas.
- Jéssica: catálogo interno, disponibilidad por SKU, cotizaciones, reservas, pedidos y seguimiento según permisos.
- Erika: supervisión administrativa, indicadores consolidados, aprobaciones y auditoría; acceso a costos según autorización.
- Catálogo público: disponibilidad agregada por SKU aprobado y fecha de actualización; nunca clientes, responsables, costos ni ubicaciones.
### Indicadores y fuentes
Recepción: kg netos de pesajes válidos; distinguir pesaje parcial. Clasificación: kg por destino A/B/C/Q y balance. Producción: cajas aptas por turno, cajas/hora efectiva y merma en kg, sin contar reprocesos dos veces. Empaque: paquetes activos y unidades liberadas. Inventario: unidades físicas aptas, reservadas pendientes y disponibles = aptas − reservas; alertar saldos inconsistentes. Pedidos: abiertos, listos, atrasados, unidades pendientes y demanda no cubierta por SKU; distinguir atraso de preparación y entrega. Costos: valor provisional de unidades aprobadas × tarifa acordada, sujeto a ECO-10; no confundir con utilidad.
### Diseño e integración
Base inicial Excel convertible a Google Sheets; Apps Script centraliza escrituras autorizadas, validaciones, auditoría y consultas agregadas. Las vistas no mantienen inventarios independientes. Interfaz responsive para móvil, computadora y monitor. Propuesta de refresco automático del monitor cada 30 segundos, configurable según pruebas de cuota, carga y conectividad; refrescar tras operaciones propias confirmadas. Mostrar fecha/hora del último dato válido (America/Guayaquil), estado de conexión y alerta si los datos están desactualizados; jamás mostrar cero como sustituto de error. Si falla conexión, mantener última vista identificada como desactualizada y bloquear confirmaciones que requieran validar saldo. Catálogo público mediante lectura agregada separada; no exponer hojas privadas ni endpoint de escritura anónimo.
### Alertas y gestión diaria
Alertar stock bajo por SKU (umbral configurable), pedido próximo a vencer o atrasado, faltantes de producción, lote sin conciliar, paquete bloqueado, inconsistencias y falla de conexión. Asignar responsable, prioridad, fecha y estado de resolución; no cerrar automáticamente alertas sin verificar condición. Reunión operativa breve de inicio de turno: revisar demanda, disponibilidad, capacidad y tareas; cierre: conciliar movimientos y pendientes.
### Criterios de aceptación pendientes
- Simular 1.000 cajas aptas y 750 reservadas: todas las vistas autorizadas deben mostrar 250 disponibles. Despachar 250 reservadas: físico 750, reservas 500, disponible 250.
- Verificar visibilidad por rol, monitor sin datos sensibles, catálogo público sin información interna, actualización tras registro, pérdida de conexión y recuperación, concurrencia y exactitud de agregados.
- Medir latencia y consumo de cuotas en piloto; si Sheets deja de satisfacer volumen/concurrencia, evaluar migración a base transaccional sin perder IDs ni historial.
### Pendientes
Validar diseño de pantalla, roles, alertas, umbrales, conectividad, frecuencia de refresco y dispositivos. Implementar ECO-02, cargar inventario inicial conciliado, probar en bodega y conectar catálogo. No existe tablero operativo activo ni conexión probada.
Referencia metodológica: ISO 9001:2015, 9.1 (seguimiento, medición, análisis y evaluación) y 10.3 (mejora continua). No implica certificación.

## ECO-10 — Costos, productividad y liquidaciones
Versión de unidad 0.1. Responsable propuesto: Daniel registra y verifica producción; Erika aprueba liquidaciones y costos. La tarifa informada de USD 0,10 por cartón no constituye por sí sola un costo total, precio de venta ni utilidad.
### Procedimiento
1. Consolidar por turno, orden, SKU y beneficiario las cajas aprobadas en ECO-05; identificar unidades elegibles según acuerdo comercial. Excluir duplicados y reprocesos ya remunerados. Mantener tarifa histórica vigente por fecha y aprobación.
2. Generar preliquidación = unidades elegibles × tarifa acordada; revisar contra producción aprobada y registros previos. Estados: borrador, revisada, aprobada, pagada, anulada. Registrar fecha, comprobante y responsable. No ejecutar pagos automáticamente. Si participan varios operarios, definir reparto sin duplicar unidades remuneradas.
3. Registrar costos de materia prima por lote, mano de obra, energía, embalaje, mantenimiento, depreciación y otros gastos pertinentes; distinguir costos directos, indirectos y distribución. Evitar contabilizar dos veces la tarifa y los conceptos que esta cubra. Separar costos de producción de gastos de entrega y venta.
4. Asignar costos a órdenes/SKU con criterios documentados (consumo real, horas de máquina u otra base validada). Costo unitario de producción = costo atribuible a cajas terminadas / unidades aptas, considerando producción en proceso, mermas y coproductos cuando corresponda. No calcular si denominador es cero o faltan datos esenciales.
5. Conciliar ventas netas y costo de unidades vendidas en el mismo período; margen bruto = ventas netas − costo de ventas; margen porcentual = margen bruto / ventas netas × 100 si ventas netas positivas. No tratar reservas como ventas ni cobros como utilidad.
### Datos propuestos
TARIFAS: id_tarifa, concepto, valor_usd, unidad, vigencia_desde, vigencia_hasta, aprobador.
LIQUIDACIONES: id_liquidacion, beneficiario, periodo, estado, total_usd, aprobador, fecha_pago, comprobante.
DETALLE_LIQUIDACION: id_detalle, id_liquidacion, id_registro_produccion, unidades_elegibles, id_tarifa, valor_usd, clave_idempotente.
COSTOS: id_costo, fecha, categoria, id_lote, id_orden, monto_usd, documento, base_asignacion, responsable, estado.
Control: acceso restringido, auditoría, reversión trazable, escritura serializada y validación de unidades no liquidadas; usar centavos enteros o redondeo monetario consistente.
### Indicadores
Cajas aptas por hora efectiva de máquina; cajas aptas por hora-persona; kg recuperados / kg consumidos; merma kg; costo unitario; valor pendiente de liquidar; margen bruto por SKU cuando datos completos. Diferenciar costos estimados de reales y datos faltantes de cero.
### Ejemplo simulado y pruebas
5.000 cajas elegibles × USD 0,10 = USD 500 de liquidación provisional. Si se producen en 20 horas efectivas de una máquina, productividad = 250 cajas/h. Si se emplean 40 horas-persona, productividad laboral = 125 cajas/hora-persona. No inferir utilidad sin costos, ventas y alcance de tarifa.
Probar 1.000 unidades a USD 0,10 = USD 100; reintento no duplica pago; reproceso no remunera dos veces; cambio de tarifa no altera liquidación histórica; anulación mantiene evidencia; falta de costos o denominador cero no produce un margen ficticio.
### Pendientes
Confirmar quién recibe USD 0,10, qué actividades incluye, unidad elegible, reparto, periodicidad y aprobación. Validar bases de asignación, costos y datos reales. Implementar Google Sheets/Apps Script y pruebas integrales. No hay liquidaciones activas ni costos reales cargados.
Referencia metodológica: ISO 9001:2015, 9.1 y 10.3; principios de costeo de inventarios de NIC 2 como referencia conceptual, sin afirmar aplicabilidad contable específica.

## Unidades de trabajo
ECO-00 gobierno empresarial y metodología documental: especificación documentada; ECO-01 web/catálogo: cambios en rama de revisión; ECO-02 base y Apps Script: plantilla inicial, conexión pendiente; ECO-03 recepción: especificación documentada; ECO-04 clasificación: especificación documentada; ECO-05 producción: especificación documentada; ECO-06 paquetes/QR: especificación documentada; ECO-07 inventario/reservas: especificación documentada; ECO-08 ventas/despacho: especificación documentada; ECO-09 tablero: especificación documentada; ECO-10 costos: especificación documentada. Siguiente fase: implementación funcional ECO-02 y pruebas integradas ECO-03 a ECO-10.

## Referencia metodológica
ISO 9001:2015, 8.5.2 (identificación y trazabilidad), 7.1.5 (recursos de seguimiento y medición). Referencia de diseño, no declaración de certificación.
