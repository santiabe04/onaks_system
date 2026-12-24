# Roadmap Onaks System

Sistema de pedidos B2B para la distribuidora. Un PR por subfase; antes de cada fase se acuerdan las
definiciones (UX y funcionales).

Estado al 23/12/2026: fases 0 a 22 resueltas (la 15 se descartó), en BETA (v1.52.0-beta). Siguen las
fases 23 a 28, en ese orden. Quedan al fondo la facturación electrónica y la app del repartidor, que se
retoman solo si se decide.

| Fase | Contenido                                                        | Estado      |
| ---- | ---------------------------------------------------------------- | ----------- |
| 0    | Base transversal (i18n, auditoría, menú, tema, dashboard)        | ✅          |
| 1    | Admin: datos base (categorías, depósitos, IVA, productos, stock) | ✅          |
| 2    | Admin: localidades, proveedores, clientes y usuarios             | ✅          |
| 3    | Cliente: catálogo                                                | ✅          |
| 4    | Cliente: carrito y compra                                        | ✅          |
| 5    | Admin: pedidos por zona                                          | ✅          |
| 6    | Filtros de pedidos                                               | ✅          |
| 7    | Gestión de pedidos (estados)                                     | ✅          |
| 8    | Hojas de ruta de entrega                                         | ✅          |
| 9    | Órdenes de compra a proveedores                                  | ✅          |
| 10   | Lista de picking                                                 | ✅          |
| 11   | Puesta a punto para BETA                                         | ✅          |
| 12   | Pedido cargado por el admin en nombre del cliente                | ✅          |
| 13   | Listas de precios y descuentos                                   | ✅          |
| 14   | Reportes de ventas y margen                                      | ✅          |
| 15   | Días de entrega por zona y pedido mínimo                         | ❌          |
| 16   | Límite de crédito y bloqueo por deuda                            | ✅          |
| 17   | Devoluciones y notas de crédito a clientes                       | ✅          |
| 18   | Repetir pedido y favoritos                                       | ✅          |
| 19   | Transferencia en el checkout                                     | ✅          |
| 20   | Lotes y vencimientos                                             | ✅          |
| 21   | Toma de inventario desde el celular                              | ✅          |
| 22   | Avisos al cliente (mail y WhatsApp)                              | ✅          |
| 23   | Seguridad y correcciones                                         | ⏳          |
| 24   | Rol vendedor                                                     | ⏳          |
| 25   | Múltiples divisas                                                | ⏳          |
| 26   | Actualización masiva de precios                                  | ⏳          |
| 27   | Recuperación de contraseña y doble factor (2FA)                  | ⏳          |
| 28   | Mejora de UX y UI, y marca configurable                          | ⏳          |
| 29   | Facturación electrónica (ARCA)                                   | 💤 al fondo |
| 30   | App instalable del repartidor (sin señal)                        | 💤 al fondo |

---

## Fase 0 — Base transversal ✅

| PR  | Contenido                                                     | Estado          |
| --- | ------------------------------------------------------------- | --------------- |
| 0.1 | `.gitattributes` (LF) + componentes de formulario compartidos | ✅ mergeado     |
| 0.2 | i18n es/en                                                    | ✅ v1.5.0-alpha |
| 0.3 | Auditoría y seguridad                                         | ✅ v1.6.0-alpha |
| 0.4 | Menú lateral + tema + dashboard v1                            | ✅ v1.7.0-alpha |

**Decisiones**

- **i18n:** un idioma por instalación con `APP_LOCALE` (`es` por defecto), leído en runtime. Páginas
  bajo `app/[lang]`, prerenderizadas en los dos idiomas; URLs sin prefijo (el proxy reescribe). Los datos
  y el nombre de la app ("Onaks System") no se traducen.
- **Auditoría:** `audit_logs` de solo inserción, guardado indefinido, con IP y user agent. Se registran
  CRUD (antes/después), logins (ok, fallido con motivo, bloqueado), logout, cambio de contraseña y
  accesos denegados (solo en Server Actions). Visor `/admin/audit` para cualquier ADMIN, con filtros por
  usuario, entidad, acción y fechas.
- **`created_by` / `updated_by`:** se agregan a cada tabla en la fase que la toca.
- **Login:** bloqueo de 15 min con 5 fallos por mail+IP o 20 por mail desde cualquier IP.
- **Sesiones:** `session_version`; cambiar la contraseña cierra las otras sesiones.
- **Admin:** menú lateral agrupado por secciones (Inicio · Catálogo · Clientes · Pedidos · Compras ·
  Sistema; un grupo aparece cuando tiene pantallas). En mobile, panel con ☰. Usuario y salir al pie.
- **Tema:** claro / oscuro / sistema, **sistema por defecto**, guardado por navegador.
- **Dashboard:** accesos rápidos, resumen de conteos, seguridad de las últimas 24 h y actividad
  reciente. Crece con cada fase.

---

## Fase 1 — Admin: datos base ✅

| PR  | Contenido                                                                                                             | Estado           |
| --- | --------------------------------------------------------------------------------------------------------------------- | ---------------- |
| 1.1 | Categorías (árbol + ABM)                                                                                              | ✅ v1.8.0-alpha  |
| 1.2 | Depósitos (ABM)                                                                                                       | ✅ mergeado      |
| 1.3 | Alícuotas de IVA (tabla + ABM; seed 21 / 10,5 / 27 / 0 %)                                                             | ✅ v1.10.0-alpha |
| 1.4 | Productos (ABM, precio neto + IVA, SKU, código de barras, categoría, imagen, pausado; búsqueda, filtros y paginación) | ✅ v1.11.0-alpha |
| 1.5 | Stock (saldo por producto y depósito, movimientos, ajustes y transferencias)                                          | ✅ v1.12.0-alpha |

**Decisiones**

- Precio: se carga **neto + alícuota de IVA**; el final se calcula. El IVA es una FK a la tabla de
  alícuotas; los pedidos guardan la tasa del momento.
- Producto: SKU obligatorio y único, código de barras opcional, categoría, imagen, peso en kg y volumen
  en litros, **activo / pausado** (distinto de borrar).
- Imágenes JPG/PNG/WebP hasta 5 MB, optimizadas a WebP de máx. 1200 px, en **disco del servidor**
  (volumen de Docker; entra en los backups).
- Categorías de hasta 3 niveles; los productos van solo en categorías finales (filtrar por una padre
  incluye sus subcategorías).
- Lista del admin: búsqueda (nombre/SKU/código de barras), filtro por categoría y por activo/pausado,
  paginación de 50.
- Depósito: nombre, dirección + localidad, teléfono/responsable, activo/inactivo (solo se desactiva
  sin stock).
- **Varios depósitos, stock por depósito** (total = suma). Stock como libro de movimientos
  (`stock_movements`) + saldo por producto y depósito (`product_stocks`).
- Movimientos manuales: ingreso, ajuste por inventario (se carga la cantidad contada), baja por
  rotura/vencimiento y transferencia. Comentario obligatorio en ajustes y bajas. Cantidades con hasta
  3 decimales. **El stock puede quedar negativo.**

---

## Fase 2 — Admin: localidades, proveedores, clientes y usuarios ✅

| PR  | Contenido                                                                         | Estado           |
| --- | --------------------------------------------------------------------------------- | ---------------- |
| 2.1 | Provincias y localidades (ABM)                                                    | ✅ v1.13.0-alpha |
| 2.2 | Proveedores (ABM + productos que provee)                                          | ✅ v1.14.0-alpha |
| 2.3 | Clientes, personas y direcciones de entrega                                       | ✅ v1.15.0-alpha |
| 2.4 | Usuarios (alta con contraseña generada, blanqueo, desactivar, admins, desbloqueo) | ✅ v1.16.0-alpha |

**Decisiones**

- Proveedor: datos fiscales (razón social, CUIT, condición IVA), contacto (persona, mail, teléfono),
  dirección + localidad, y productos que provee (código del proveedor + último costo neto: manual ahora,
  automático con las órdenes de compra de la fase 9).
- Cliente (empresa, CUIT) con **varias personas** (cada una puede tener usuario) y **varias direcciones
  de entrega del cliente** (cualquier persona del cliente las usa al comprar).
- Contraseña inicial **generada por el sistema y mostrada una vez** al admin; cambio obligatorio al
  primer ingreso.
- El admin puede: blanquear contraseña, desactivar/reactivar, crear otros admins, desbloquear login.
- Localidades con **ABM propio** (son las zonas de reparto).

---

## Fase 3 — Cliente: catálogo ✅ (v1.17.0-alpha)

**Decisiones**

- Tarjetas **y** lista, con selector que se recuerda por navegador.
- Cada producto: precio final + "neto + IVA x%", unidad y peso, descripción, SKU.
- El stock **no se muestra** ni oculta productos: solo se ocultan los pausados o borrados (el admin
  decide pausar por falta de stock u otra razón).
- Navegación: búsqueda (nombre/SKU/código de barras), árbol de categorías y página de detalle. Sin
  selector de orden (por nombre).

---

## Fase 4 — Cliente: carrito y compra ✅

| PR  | Contenido                                              | Estado           |
| --- | ------------------------------------------------------ | ---------------- |
| 4.1 | Carrito + marca de decimales en unidades               | ✅ v1.18.0-alpha |
| 4.2 | Confirmación de pedido, "Mis pedidos", stock reservado | ✅ v1.19.0-alpha |

**Decisiones**

- Carrito en la **base de datos** (uno por persona); los precios se recalculan al confirmar. Si cambian
  precios o el carrito entre que se muestra y se confirma, se rechaza y se pide revisar.
- Sin monto mínimo. **Solo efectivo** por ahora.
- Al confirmar: dirección de entrega de la empresa (preseleccionada si hay una sola) y comentario.
- Cantidades con decimales según la unidad ("Admite decimales": kg y l sí, u no).
- Pedido con **número correlativo**. "Mis pedidos" muestra los de **toda la empresa**.
- Confirmar **reserva** stock: reservado = pedidos **Pendientes**, visible en Stock. Se descuenta al
  pasar a "En preparación" (fase 7, eligiendo depósito).
- El admin podrá cancelar un pedido o habilitar al cliente a modificarlo (fase 7).

---

## Fase 5 — Admin: pedidos por zona ✅

| PR  | Contenido                                     | Estado           |
| --- | --------------------------------------------- | ---------------- |
| 5.1 | Pedidos por zona + detalle del pedido (admin) | ✅ v1.20.0-alpha |
| 5.2 | Impresión, CSV y widget del dashboard         | ✅ v1.21.0-alpha |

**Decisiones**

- Período: semana de **sábado a viernes** (las rutas se planifican el fin de semana), la actual por
  defecto, con flechas ← → y rango libre desde/hasta (hasta 93 días).
- Entran todos los pedidos menos los cancelados (se muestra el estado).
- Por localidad: cantidad de pedidos, peso, volumen, monto total y por forma de pago, y debajo sus
  pedidos (cliente, dirección, monto, peso) con link al detalle.
- Extras: detalle del pedido para el admin (solo lectura), vista para imprimir, CSV y widget
  "Pedidos de esta semana" en el dashboard.

---

## Fase 6 — Filtros de pedidos ✅

| PR  | Contenido                                           | Estado           |
| --- | --------------------------------------------------- | ---------------- |
| 6.1 | Lista "Todos los pedidos" con filtros               | ✅ v1.22.0-alpha |
| 6.2 | Los mismos filtros en la vista por zona y en el CSV | ✅ v1.23.0-alpha |

**Decisiones**

- Pantalla nueva "Todos los pedidos" (tabla paginada, más recientes primero) con filtros; después
  los mismos filtros se aplican a la vista por zona y al CSV.
- Filtros: estado y estado de pago (varios a la vez, incluido Cancelado), producto, cliente,
  localidad, número de pedido, forma de pago y fechas.
- Con un producto elegido, cada pedido muestra cuánto se pidió de ese producto y arriba el total del
  filtro (para saber cuánto preparar).

## Fase 7 — Gestión de pedidos ✅

| PR  | Contenido                                                                                   | Estado           |
| --- | ------------------------------------------------------------------------------------------- | ---------------- |
| 7.1 | Cambios de estado, descuento de stock al preparar e historial                               | ✅ v1.24.0-alpha |
| 7.2 | Cuenta corriente: cobros, reintegros y anulaciones (detalle del pedido y ficha del cliente) | ✅ v1.25.0-alpha |
| 7.3 | Listado de deudores y saldo a la vista del cliente                                          | ✅ v1.26.0-alpha |
| 7.4 | Cliente: cancelar pedido pendiente y modificar (volver al carrito)                          | ✅ v1.27.0-alpha |
| 7.5 | Cambio de estado masivo                                                                     | ✅ v1.28.0-alpha |

**Decisiones**

- Estados: se avanza al siguiente o se saltean pasos hacia adelante, y se puede volver **un paso**
  para corregir. Cancelar se puede hasta antes de Entregado.
- Al pasar a **En preparación** se descuenta el stock (deja de estar reservado): se elige un depósito
  para todo el pedido o uno por producto. Volver a Pendiente o cancelar después de eso devuelve el
  stock a los depósitos de donde salió.
- Habilitar al cliente a modificar: el pedido Pendiente vuelve a su carrito (se suma a lo que ya
  tenía), lo cambia y confirma de nuevo (mismo número, precios actualizados). El permiso se usa **una
  vez**; mientras el cliente modifica, el admin no le cambia el estado. El cliente también puede
  cancelar un pedido Pendiente.
- **Cuenta corriente por cliente**: un pedido es deuda al **entregarse** (si vuelve atrás, deja de
  serlo). Los cobros (monto, fecha, forma) se cargan al cliente y se imputan **solos al pedido más
  viejo**; el estado de pago de cada pedido se calcula. Se puede cobrar de más: queda **saldo a favor**
  para los próximos pedidos; devolver plata es un **reintegro** (hasta el saldo a favor). Un cobro mal
  cargado se **anula con motivo** (queda en el historial).
- Cobros desde el detalle del pedido y desde la cuenta corriente del cliente; listado de deudores; el
  cliente ve su saldo en "Mis pedidos".
- Cambio de estado masivo (p. ej. toda una zona a En reparto) e historial de cambios en el detalle.

## Fase 8 — Hojas de ruta de entrega ✅

| PR  | Contenido                                                                  | Estado           |
| --- | -------------------------------------------------------------------------- | ---------------- |
| 8.1 | Rol Repartidor, repartidores (vinculables a un usuario) y vehículos        | ✅ v1.29.0-alpha |
| 8.2 | Hoja de ruta: armado, orden de paradas, salida e impresión                 | ✅ v1.30.0-alpha |
| 8.3 | Carga por parada (celular): entrega, firma o foto, cobro, hora y ubicación | ✅ v1.31.0-alpha |
| 8.4 | Entrega parcial: ajuste del pedido y del stock                             | ✅ v1.32.0-alpha |
| 8.5 | Cierre de la hoja y rendición de efectivo                                  | ✅ v1.33.0-alpha |

**Decisiones**

- La hoja de ruta es un **reparto guardado**: fecha, repartidor, vehículo y pedidos en orden de visita.
  Estados: Armando → En reparto → Cerrada. Entran pedidos en Listo para despachar; un pedido está en
  una sola hoja abierta. Al salir, los pedidos pasan a En reparto.
- **ABM de repartidores** (nombre, teléfono) **y vehículos** (descripción, patente, capacidad en kg y
  litros): al armar la hoja se avisa si se pasa de la capacidad.
- **En cada parada** (desde el celular): entregado o **no entregado con motivo** (vuelve a Listo para
  despachar), **firma en pantalla con aclaración o foto del remito**, **cobro en el momento** (a la
  cuenta corriente), **entrega parcial** y **hora y ubicación**. Lo carga un usuario con rol nuevo
  **Repartidor** o un **Admin** (un admin puede ser también repartidor). Al cerrar la hoja, **rendición
  de efectivo** del repartidor.
- **Entrega parcial** (repartidor o admin, desde la parada): por producto, cuánto se entregó y, si falta,
  el motivo. "Vuelve al depósito" (rechazado, sobrante) devuelve el stock al depósito de donde salió;
  "Se da de baja" (roto, vencido) queda como baja en el libro. El pedido se ajusta a lo entregado (lo
  original queda en la auditoría y en la parada) y la deuda es solo por eso.
- Impresión por parada: cliente, dirección y contacto, productos y peso, **monto a cobrar** (pedido +
  deuda anterior o saldo a favor) y firma de recepción.

## Fase 9 — Compras a proveedores ✅

| PR  | Contenido                                                                          | Estado           |
| --- | ---------------------------------------------------------------------------------- | ---------------- |
| 9.1 | Stock mínimo + orden de compra (sugerencia, estados, impresión y WhatsApp)         | ✅ v1.34.0-alpha |
| 9.2 | Informe de recepción: depósito, remito, cantidades, diferencias e ingreso de stock | ✅ v1.35.0-alpha |
| 9.3 | Factura de proveedor con control de 3 vías y actualización del último costo        | ✅ v1.36.0-alpha |
| 9.4 | Cuenta corriente del proveedor: órdenes de pago y notas de crédito                 | ✅ v1.37.0-alpha |

**Decisiones**

- Circuito administrativo con comprobantes: **orden de compra (OC)** → **informe de recepción (IR)**,
  puede haber varios por OC → **factura de proveedor** → **orden de pago (OP)**, más **notas de
  crédito** del proveedor (devoluciones, diferencias).
- OC: Borrador → Enviada → Recibida parcial / Recibida; se cancela mientras no llegó nada. Se arma con
  **sugerencia**: stock mínimo + reservado − stock − lo pedido en OC sin recibir. Impresión / PDF y
  texto para WhatsApp.
- IR: un depósito por informe, remito del proveedor, cantidades recibidas y **diferencias con lo
  pedido**; el stock entra como ingreso con referencia al IR y la OC. Se puede recibir **de más** (con
  aviso). Lo que falta queda pendiente para otro IR, o el admin **cierra la OC con faltante** (con
  motivo). Un IR se **anula con motivo**: revierte el stock y lo recibido (y reabre la OC).
- Factura: **de una OC** (puede haber varias por OC), tipo A/B/C, punto de venta y número, fecha,
  vencimiento, neto, IVA, **percepciones** (IVA, IIBB, otros) y el total impreso. **Control de 3 vías**:
  costo contra la OC (exacto, al centavo), cantidad contra lo recibido sin facturar y total impreso
  contra el calculado. Sin diferencias queda **aprobada**; con diferencias, **observada** hasta que un
  admin la aprueba con comentario (solo las aprobadas se pagan). Al aprobarse actualiza el **último
  costo** del producto en ese proveedor. Se anula con motivo; un IR ya facturado no se anula.
- **Deuda con el proveedor por las facturas**: suman las facturas aprobadas (las observadas no se pagan),
  restan notas de crédito y órdenes de pago.
- OP: efectivo, transferencia, cheque (banco, número y fecha de cobro) y retenciones (IVA, IIBB,
  Ganancias, con certificado), varios medios por OP. **El admin elige qué facturas cancela** y cuánto
  (con un botón que imputa a las más viejas); lo que sobra queda a cuenta y se imputa después. Se
  imprime y se anula con motivo.
- Notas de crédito **por importe** (neto + IVA), asociadas o no a una factura; se imputan como un pago.
- Estado de cuenta por proveedor y **deuda con proveedores** (vencido, vence en 7 días, sin imputar).
- **Stock mínimo por producto** para alertar y sugerir compras.

## Fase 10 — Lista de picking ✅

| PR   | Contenido                                                                  | Estado           |
| ---- | -------------------------------------------------------------------------- | ---------------- |
| 10.1 | Listas de picking por depósito con confirmación y ubicaciones de productos | ✅ v1.38.0-alpha |

**Decisiones**

- Documento guardado (número, estado Abierta → Preparada / Anulada) armado **con los pedidos elegidos**
  en "Todos" o "Por zona" (las casillas de la barra masiva). Solo pedidos **Pendientes** y **un depósito**
  por lista: al armarla pasan a **En preparación** y se descuenta el stock de ese depósito.
- El preparador confirma lo que sacó (y quién preparó): los pedidos pasan a **Listo para despachar**. Si
  faltó algo, el pedido queda con lo preparado y el stock se corrige con motivo: **no había** (ajuste) o
  **roto o vencido** (baja). Un pedido no puede quedar vacío: se saca de la lista.
- Sacar un pedido o anular la lista lo devuelve a Pendiente (y el stock al depósito).
- **Ubicación** opcional por producto y depósito (pasillo-estante-nivel) para ordenar el recorrido;
  impresión con casillas para tildar.
- Las hojas de ruta llevan pedidos ya listos para despachar, así que no son origen de una lista.

---

## Fase 11 — Puesta a punto para BETA ✅

| PR   | Contenido                                                              | Estado           |
| ---- | ---------------------------------------------------------------------- | ---------------- |
| 11.1 | Revisión de seguridad y permisos                                       | ✅ v1.38.1-alpha |
| 11.2 | Pasada de UI en celular                                                | ✅ v1.38.2-alpha |
| 11.3 | Datos de demo en el seed (con una variable de entorno)                 | ✅ v1.39.0-alpha |
| 11.4 | Producción: Caddy con HTTPS, backups automáticos y guía de instalación | ✅ v1.40.0-alpha |
| 11.5 | Tests end-to-end con Playwright en el CI (usan los datos de demo)      | ✅ (#104)        |
| 11.6 | Salto a BETA con `release-as`                                          | ✅ v1.41.0-beta  |

**Decisiones**

- Se instala en un **VPS con Docker Compose** y **Caddy** delante, que saca el certificado HTTPS solo
  (hace falta un dominio). El puerto de la app no se publica: solo entra por Caddy.
- Certificado según `TLS_MODE` en el `.env`: `auto` (por defecto, Let's Encrypt/ZeroSSL con renovación
  sola), `custom` (certificado propio o del proveedor en `./certs`, PEM con la cadena completa; se
  renueva a mano y se recarga Caddy) o `proxy` (el proveedor termina el HTTPS: Caddy escucha HTTP y
  confía en ese proxy para la IP del cliente). La guía cubre los tres casos y la conversión de formatos.
- **Backups automáticos** en el compose: `pg_dump` diario de la base y copia de `uploads` (imágenes y
  firmas), guardando los últimos días; más la guía para restaurar.
- **Datos de demo dentro del seed**, activados con una variable de entorno (distribuidora de alimentos
  para mascotas); nunca en producción.
- **Tests end-to-end**: compra del cliente; preparación y reparto (picking, hoja de ruta, parada con
  entrega parcial y cierre); compras (OC → recepción → factura → orden de pago); y permisos (un cliente o
  un repartidor no entra a pantallas ni acciones del admin).
- 11.1: todas las Server Actions verifican sesión y permiso primero; el cliente solo toca lo de su empresa
  y el repartidor sus paradas. Se sumaron cabeceras de seguridad, la neutralización de fórmulas en el
  CSV, el límite de 10 MB para fotos de celular y que un repartidor vea solo los archivos de sus hojas.
  Queda para más adelante una CSP (el script inline del tema necesita nonce).
- 11.2: todas las tablas van en un contenedor con scroll horizontal (que en papel no corta columnas), los
  márgenes de las pantallas bajan a 16 px en celular, los montos grandes del inicio se achican y el botón
  "Agregar" de las tarjetas del catálogo baja a su propia línea.
- 11.3: la demo se activa con `SEED_DEMO=true`, solo en una base sin productos y nunca con
  `NODE_ENV=production`. Usuarios `*@demo.onaks.local` (admin, repartidor y tres clientes) con contraseña
  `demo1234` y sin cambio obligatorio, para poder entrar directo y para los tests.
- 11.4: `docker-compose.prod.yml` (se suma al compose base) usa las imágenes publicadas, no publica los
  puertos de la base ni de la app y suma Caddy (un Caddyfile por `TLS_MODE` en `app/deploy/caddy`) y el
  servicio de backups (`app/deploy/backup/backup.sh`). Guía en `docs/es/instalacion.md`. De paso, la imagen
  dejó de poder llevar la carpeta local `uploads` (firmas) cuando se compila a mano.
- 11.5: Playwright (Chromium) en `app/e2e/` contra la app compilada y una base nueva con la demo: compra
  del cliente, picking + hoja de ruta + parada desde el celular con entrega parcial + cierre, compras
  (OC → recepción → factura → orden de pago) y permisos. Job `e2e` en el CI, requerido por `ci-ok`.
- 11.6: `release-as: 1.41.0-beta` en `release-please-config.json`. release-please no abre el PR de
  release sin cambios visibles en `app/`, así que el salto va con uno: la versión instalada al pie del
  menú del admin (solo con sesión). Después de publicar la 1.41.0-beta se saca `release-as`.

## Fase 12 — Pedido cargado por el admin ✅

Pedidos que llegan por teléfono o WhatsApp. Definiciones: pantalla "Nuevo pedido" en Pedidos (y botón
en la ficha del cliente), buscador de productos con lista propia (no toca el carrito del cliente),
precios de lista y efectivo. Queda Pendiente con el admin como autor; el cliente lo ve como cargado por
la distribuidora y lo cancela o pide cambiarlo como cualquier otro.

| PR   | Contenido                                                     | Estado          |
| ---- | ------------------------------------------------------------- | --------------- |
| 12.1 | Nuevo pedido para un cliente (`/admin/orders/new`) + test e2e | ✅ v1.42.0-beta |

## Fase 13 — Listas de precios y descuentos ✅

Definiciones: cada lista es un % sobre el precio base (negativo = más barato) con precio fijo opcional
por producto; cada cliente tiene una lista (o ninguna: precio base) y un descuento propio sobre ella. El
cliente ve su precio con el base tachado. Bonificaciones por cantidad: no por ahora. Las tablas
`discounts` y `used_discounts` siguen sin usarse.

| PR   | Contenido                                                                          | Estado          |
| ---- | ---------------------------------------------------------------------------------- | --------------- |
| 13.1 | Listas de precios, descuento por cliente y precios del cliente en tienda y pedidos | ✅ v1.43.0-beta |

## Fase 14 — Reportes de ventas y margen ✅

Definiciones: venta = entregados (por fecha de entrega) o confirmados sin cancelar (por fecha del
pedido), con selector. El margen es contra la foto del último costo de compra al hacer el pedido (los
pedidos anteriores se completaron con el costo actual). Cortes por producto, categoría, cliente, zona y
productos sin movimiento; pantalla con totales, gráfico de los últimos 12 meses y CSV.

| PR   | Contenido                                                                       | Estado          |
| ---- | ------------------------------------------------------------------------------- | --------------- |
| 14.1 | Reporte de ventas y margen (`/admin/reports`), fecha de entrega y costo vendido | ✅ v1.44.0-beta |

## Fase 15 — Días de entrega por zona y pedido mínimo ❌ descartada

- Descartada: las hojas de ruta las arma el admin a mano (pueden juntar varias zonas), no hay hora de
  corte ni fecha estimada para el cliente, y sin pedido mínimo (si un pedido no conviene, el admin lo
  cancela o lo entrega en otro momento).

## Fase 16 — Límite de crédito y bloqueo por deuda ✅

Definiciones: límite de crédito opcional por cliente contra lo que debe más sus pedidos abiertos, y plazo
de pago opcional (días desde la entrega). Nada bloquea al cliente: si un pedido supera el límite o hay
deuda vencida, se confirma igual y queda retenido; el admin lo aprueba (con comentario) o lo cancela, y
hasta entonces no avanza de Pendiente.

| PR   | Contenido                                                                 | Estado          |
| ---- | ------------------------------------------------------------------------- | --------------- |
| 16.1 | Límite y plazo por cliente, pedidos retenidos por crédito y su aprobación | ✅ v1.45.0-beta |

## Fase 17 — Devoluciones y notas de crédito a clientes ✅

Definiciones: dos formas de cargar una nota de crédito, siempre el admin (`sales:manage`). La
**devolución** sale del pedido entregado: productos y cantidades (hasta lo entregado menos lo ya
devuelto), un depósito y un motivo; el importe es lo que el cliente pagó en ese pedido (precio y alícuota
de la línea). Por línea se elige si vuelve al stock o se da de baja (entra y sale del depósito, queda en el
libro). El **ajuste** es una nota por importe, sin mercadería. Las dos bajan la deuda como un cobro (se
imputan al pedido más viejo) y pueden dejar saldo a favor, que se descuenta o se reintegra con el
reintegro existente. Se anulan con motivo (la devolución saca del depósito lo que había repuesto). El
cliente ve las notas en "Mi cuenta" y las devoluciones en el detalle del pedido, sin motivo ni destino.
Los reportes de ventas y margen descuentan las devoluciones vigentes en la **fecha de la nota** (los meses
cerrados no se mueven): lo que vuelve al stock revierte venta y costo; lo dado de baja revierte la venta
pero no el costo (la pérdida queda en el margen). La pantalla muestra todo neto de devoluciones y una
tarjeta "Devoluciones" con lo restado.

| PR   | Contenido                                                                         | Estado          |
| ---- | --------------------------------------------------------------------------------- | --------------- |
| 17.1 | Notas de crédito al cliente: devolución con stock, ajuste por importe y anulación | ✅ v1.46.0-beta |
| 17.2 | Los reportes de ventas y margen descuentan lo devuelto                            | ✅ v1.48.0-beta |

## Fase 18 — Repetir pedido y favoritos ✅

Definiciones: **repetir pedido** (botón en la lista de Mis pedidos y en el detalle) suma los productos y
cantidades de un pedido de la empresa al carrito, con los precios y la lista de hoy; lo que está pausado o
borrado se omite y se avisa en el carrito, y las cantidades se acumulan con lo que ya hubiera. El cliente
revisa y confirma en el checkout. **Favoritos por empresa** (los comparten todas sus personas): corazón en
cada producto, filtro "Mis favoritos" en el catálogo y un botón que suma una unidad de cada favorito que
todavía no esté en el carrito. La portada del catálogo muestra "Lo que más pedís" (los 4 productos con más
pedidos de la empresa, sin cancelados). Los favoritos son una preferencia, no un dato del negocio: sin
auditoría, como el carrito.

| PR   | Contenido                                                         | Estado          |
| ---- | ----------------------------------------------------------------- | --------------- |
| 18.1 | Repetir pedido, favoritos por empresa y los productos más pedidos | ✅ v1.47.0-beta |

## Fase 19 — Transferencia en el checkout ✅

Definiciones: en el checkout el cliente elige **efectivo** o **transferencia**; esta última solo se ofrece
si el admin cargó los **datos de cobro** (`/admin/payment-settings`: banco, titular, CUIT y CBU o alias,
validados). El pedido sigue su curso normal; la transferencia se valida aparte. El cliente adjunta el
**comprobante** (imagen o PDF de hasta 5 MB) al confirmar o después, desde su pedido, donde ve los datos
para transferir mientras no esté pagado. El admin lo revisa en el detalle del pedido: **valida** (confirma
monto y fecha y se asienta un cobro por transferencia en la cuenta corriente) o **rechaza** con un motivo
que el cliente ve y le permite subir otro. Un comprobante en revisión a la vez; los comprobantes no se
borran (historial). El dashboard avisa los pendientes y "Todos los pedidos" filtra por ellos.

| PR   | Contenido                                                                          | Estado          |
| ---- | ---------------------------------------------------------------------------------- | --------------- |
| 19.1 | Pago por transferencia: datos de cobro, comprobante del cliente y validación admin | ✅ v1.49.0-beta |

## Fase 20 — Lotes y vencimientos ✅

Definiciones: el control es **opcional por producto** ("Controla vencimiento"): los demás siguen sin
lotes. Al **recibir** mercadería de un producto con control, el informe pide lote y fecha de vencimiento,
y lo que llegó se puede repartir en hasta 5 lotes (las cantidades tienen que sumar). El stock se lleva
por lote en cada depósito (`stock_lots`) y el saldo del producto sigue siendo el total: lo anterior al
control queda "sin lote". Las **salidas** (pedido en preparación, bajas, ajustes y transferencias) toman
primero el lote que vence antes (FEFO), un movimiento por tramo con su lote. Volver un pedido a Pendiente
o cancelarlo devuelve a los mismos lotes, y anular un informe saca del lote recibido. Un **ingreso a mano**
de un producto con control pide lote y fecha; una **devolución de cliente** vuelve a los lotes de donde
salió el pedido. La **lista de picking** muestra de qué lote sale cada producto (también impresa) y,
mientras está abierta, el admin puede pasar una cantidad de un lote a otro si el estante no coincide con la
sugerencia (dos movimientos del pedido, el saldo no cambia). Avisos: listado de lotes en Stock
(`/admin/stock/lots`, vencidos y por vencer a 30 días) y alerta en el dashboard.

| PR   | Contenido                                                                                 | Estado          |
| ---- | ----------------------------------------------------------------------------------------- | --------------- |
| 20.1 | Lotes por depósito, vencimiento al recibir (varios lotes), salidas FEFO, picking y avisos | ✅ v1.50.0-beta |

## Fase 21 — Toma de inventario desde el celular ✅

Definiciones: se cuenta **un depósito a la vez** (un solo conteo abierto por depósito), **a ciegas**: quien
cuenta ve lo que lleva contado, no el saldo del sistema. El código de barras (o el SKU) se lee con la cámara
del celular cuando el navegador trae `BarcodeDetector`, o se tipea o llega de un lector físico; cada escaneo
suma a lo ya contado del producto (con "fijar" se corrige). Contar es el permiso nuevo `stock:count`; un
admin (`stock:manage`) **revisa y aprueba**: al aprobar, cada diferencia (contado menos el saldo que había al
primer escaneo, así lo vendido mientras se contaba no se pisa) se asienta como un ajuste de stock con
`recordStockCorrection`, todo o nada. **Solo se ajusta lo contado**: lo que no se escaneó no se toca, y en la
revisión se puede quitar lo que no corresponda ajustar. Un producto con control de vencimiento que sobra
entra sin lote y el que falta sale primero del lote que vence antes.

| PR   | Contenido                                                                        | Estado          |
| ---- | -------------------------------------------------------------------------------- | --------------- |
| 21.1 | Conteo por depósito con escáner de cámara, revisión a ciegas y ajuste al aprobar | ✅ v1.51.0-beta |

## Fase 22 — Avisos al cliente ✅

Definiciones: el **mail** sale por SMTP configurado en el `.env` de la instalación (`SMTP_HOST`,
`SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM`; sin ellos la app anda igual y no avisa). Se avisa
al **confirmar, preparar, salir a reparto y entregar** (solo hacia adelante, un aviso por pedido y estado)
a la persona que hizo el pedido; si lo cargó el admin, a la persona más antigua de la empresa con
usuario. Cada aviso queda en una **cola con registro** (`order_notifications`: en cola, enviado o falló):
se guarda en la misma transacción que el cambio de estado, se envía después de responder, se reintenta
hasta 3 veces y el admin lo ve y puede reintentarlo desde el pedido; un mail caído nunca frena un cambio
de estado. En el detalle del pedido hay además un botón que abre **WhatsApp** (`wa.me`, sin API) con el
mensaje armado según el estado actual para el teléfono de esa persona.

| PR   | Contenido                                                                         | Estado          |
| ---- | --------------------------------------------------------------------------------- | --------------- |
| 22.1 | Mails de estado del pedido con cola y reintento, registro en el pedido y WhatsApp | ✅ v1.52.0-beta |

## Fase 23 — Seguridad y correcciones ⏳

Definiciones: arreglos chicos que van antes de sumar funciones. Las dependencias con vulnerabilidades
publicadas se actualizan y **salen en una versión** (commit `fix(deps)`, no `chore`). Los datos de demo no
se pueden cargar en una instalación de producción. Los avisos por mail que quedaron en "falló" se vuelven a
intentar solos.

| PR   | Contenido                                                                   | Estado       |
| ---- | --------------------------------------------------------------------------- | ------------ |
| 23.1 | Actualizar dependencias vulnerables y publicar versión                      | ⏳ pendiente |
| 23.2 | Bloquear el seed de demo en producción (también en el contenedor `migrate`) | ⏳ pendiente |
| 23.3 | Reintento automático de los mails fallidos                                  | ⏳ pendiente |

## Fase 24 — Rol vendedor ⏳

Definiciones: rol nuevo `SELLER`, un representante de ventas que administra **uno o varios clientes**. Cada
cliente tiene **como máximo un vendedor** y el admin puede reasignarlo. El vendedor, **solo sobre sus
clientes**, carga pedidos, registra cobros y ve cuentas corrientes. **No** ve costos ni márgenes, **no**
accede a la seguridad y **no** configura el sistema. No hay comisiones por ahora.

A definir antes de la fase: si puede crear o editar clientes, cambiar estados de pedidos, aplicar
descuentos o superar el límite de crédito, y qué reportes ve.

| PR   | Contenido                                                   | Estado       |
| ---- | ----------------------------------------------------------- | ------------ |
| 24.1 | Rol, permisos y asignación de clientes a vendedores         | ⏳ pendiente |
| 24.2 | Panel del vendedor: sus clientes, pedidos y alta de pedidos | ⏳ pendiente |
| 24.3 | Cobros y cuentas corrientes de sus clientes                 | ⏳ pendiente |

## Fase 25 — Múltiples divisas ⏳

Definiciones: se usa en **precios de venta, compras a proveedores y cobros/pagos**. Las divisas se guardan
**en la base de datos** y el admin puede agregarlas o darlas de baja; arranca con **pesos, dólares y
euros**. Una divisa con movimientos no se borra, se desactiva.

La cotización base es la **del BCRA**, traída automáticamente. El admin puede crear **cotizaciones
personalizadas** sobre esa base, con un porcentaje para venta y otro para compra (ej.: venta +10%, compra
−10%). El BCRA publica un solo valor por divisa: la diferencia entre venta y compra sale de esos
porcentajes. **Venta** se usa cuando una deuda en moneda extranjera se paga en pesos; **compra**, cuando se
recibe moneda extranjera para cancelar una deuda en pesos.

| Pedido acordado en | Se paga en      | Cotización          |
| ------------------ | --------------- | ------------------- |
| Extranjera         | La misma divisa | Sin conversión      |
| Extranjera         | Pesos           | La del día del pago |
| Pesos              | Extranjera      | La del día del pago |

La deuda queda en la divisa del pedido, así que la cuenta corriente lleva **un saldo por divisa**. Cada
cobro guarda la cotización usada, y un cambio posterior no lo modifica.

A definir antes de la fase: qué cotización (BCRA o personalizada) se aplica por defecto y si cambia por
cliente; si un pedido puede mezclar divisas; el pago cruzado entre dos divisas extranjeras; en qué divisa
van el límite de crédito y los reportes; y qué pasa si no hay cotización del día.

| PR   | Contenido                                                         | Estado       |
| ---- | ----------------------------------------------------------------- | ------------ |
| 25.1 | ABM de divisas, cotización del BCRA y cotizaciones personalizadas | ⏳ pendiente |
| 25.2 | Precios y pedidos en divisa                                       | ⏳ pendiente |
| 25.3 | Cuenta corriente por divisa y cobros con conversión               | ⏳ pendiente |
| 25.4 | Compras y pagos a proveedores en divisa                           | ⏳ pendiente |
| 25.5 | Reportes y margen con varias divisas                              | ⏳ pendiente |

## Fase 26 — Actualización masiva de precios ⏳

Definiciones: dos formas, **por porcentaje** (por categoría o proveedor) e **importando una planilla**.
Las dos muestran una **vista previa** antes de aplicar y quedan en la auditoría.

| PR   | Contenido                              | Estado       |
| ---- | -------------------------------------- | ------------ |
| 26.1 | Ajuste por porcentaje con vista previa | ⏳ pendiente |
| 26.2 | Importación de precios desde planilla  | ⏳ pendiente |

## Fase 27 — Recuperación de contraseña y 2FA ⏳

Definiciones: recuperación de contraseña **por mail** (requiere el SMTP configurado). 2FA con **app
autenticadora** y códigos de recuperación: **obligatorio para todos los usuarios internos** (admin,
vendedor y repartidor) y **opcional para clientes**.

A definir antes de la fase: quién puede resetear el 2FA de otro usuario y si se recuerda el dispositivo.

| PR   | Contenido                                                  | Estado       |
| ---- | ---------------------------------------------------------- | ------------ |
| 27.1 | Recuperación de contraseña por mail                        | ⏳ pendiente |
| 27.2 | 2FA con códigos de recuperación, obligatorio para internos | ⏳ pendiente |

## Fase 28 — UX, UI y marca ⏳

Definiciones: se **reorganiza** la interfaz y se **rediseña** visualmente. El admin trabaja desde la PC y
también mucho desde el celular (hace entregas); el repartidor, desde el celular. Cada instalación puede
configurar su **nombre, logo y colores**.

Puntos detectados (punto de partida, no la lista completa):

- "Todos los pedidos": filtros en un desplegable y acciones en lote solo cuando hay algo seleccionado.
- Menú lateral: en pantallas bajas quedan secciones ocultas.
- Detalle del pedido: "Cambiar estado" más a mano y "Volver" a la lista de la que se vino.
- Dashboard: revisar los accesos rápidos (dos de cuatro son unidades de medida).
- Catálogo: separar con un título la grilla completa de "Lo que más pedís".
- Productos: el botón "Borrar" en rojo en cada fila.
- Plurales ("1 pedidos").

| PR   | Contenido                                                 | Estado       |
| ---- | --------------------------------------------------------- | ------------ |
| 28.1 | Relevamiento de todas las pantallas y propuesta de diseño | ⏳ pendiente |
| 28.2 | Sistema visual, navegación y marca configurable           | ⏳ pendiente |
| 28.3 | Pantallas de admin y vendedor (PC y celular)              | ⏳ pendiente |
| 28.4 | Pantallas de cliente y repartidor                         | ⏳ pendiente |

## Al fondo 💤

- **Fase 29 — Facturación electrónica (ARCA)**: factura A/B con CAE. Solo si se decide facturar desde
  este sistema (certificados y homologación).
- **Fase 30 — App instalable del repartidor**: carga de paradas sin señal y sincronización al volver.

---

## Convenciones de trabajo

- Antes de cada fase se acuerdan las definiciones.
- Commit, push y PR se hacen cuando Santiago lo pide. El título del PR va en Conventional Commits y la
  descripción sigue el template del repo (`.github/pull_request_template.md`).
- Cada PR se prueba con typecheck, lint, tests, build y una pasada en el navegador.
