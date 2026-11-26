# FastMile Analytics — Documentación Integral del Sistema
**Sistema Inteligente de Gestión de Pedidos, Despacho Euclidiano y Analítica de Delivery**

---

# PARTE 1: RESUMEN DEL PROYECTO (Para Tríptico Informativo)

## 1. Nombre del Proyecto y Propósito Principal
* **Nombre Oficial:** **FastMile Analytics**
* **Slogan / Denominación:** Plataforma Inteligente de Despacho y Logística de Delivery en Última Milla.
* **Problema que Resuelve:**
  1. **Ineficiencia en la Asignación de Pedidos:** Los sistemas tradicionales de reparto dependen de asignaciones manuales lentas y propensas a errores humanos. FastMile Analytics automatiza la asignación mediante un **algoritmo euclidiano 2D en tiempo real**, que calcula instantáneamente cuál es la unidad de reparto libre más cercana al cliente.
  2. **Falta de Transparencia Tarifaria:** Proporciona un **cotizador dinámico en moneda boliviana (Bs.)** que desglosa en vivo el costo base y el costo por kilómetro antes de confirmar la orden.
  3. **Opacidad Operativa y de Auditoría:** Centraliza métricas operativas (KPIs, gráficos estadísticos de estado de órdenes y flota) y genera un **registro de auditoría formal e imprimible** con membrete oficial para control administrativo.

---

## 2. Stack Tecnológico Exacto

El sistema está construido bajo una **Arquitectura Cliente-Servidor Desacoplada (Decoupled Client-Server)** basada en servicios REST, permitiendo ejecución distribuida en red local o entornos de máquinas virtuales (VMs).

### A. Frontend (Capa de Presentación)
* **Lenguaje:** JavaScript nativo moderno (**Vanilla JavaScript ES6+**), asíncrono (`async/await`, Fetch API).
* **Estructura y Maquetación:** **HTML5 Semántico**.
* **Estilos y Diseño:** **CSS3 Puro** moderno:
  * Sistema de diseño basado en tarjetas interactivas (*Card-based UI*).
  * Paleta cromática corporativa: Azul Marino (`#0d2249`, `#1d4ed8`), Amarillo Mostaza (`#fbbf24`, `#f59e0b`) y Blanco Puro (`#ffffff`).
  * Diseño 100% responsivo con CSS Grid y Flexbox (adaptación automática para móviles `<= 768px`, tablets y computadoras de escritorio).
  * Estilos de impresión profesionales mediante directiva `@media print` para exportación a PDF.
* **Librerías Externas (CDN):**
  * **Chart.js (v4.x):** Renderizado de gráficos interactivos (Doughnut chart de estados, Bar chart de flota y Line chart de tendencias horarias).
  * **Google Fonts:** Tipografía *Plus Jakarta Sans*.
* **Servidor Web Estático:** `serve` ejecutado vía `npx serve -p 5500`.

### B. Backend (Capa de Lógica y API REST)
* **Entorno de Ejecución:** **Node.js** (v20+ / Windows / Linux).
* **Lenguaje:** **TypeScript (v7.0.2)** configurado en modo estricto (`ES2022`, módulo `CommonJS`, compilación vía `tsc`).
* **Ejecución en Desarrollo:** `tsx` (`v4.23.15`) con recarga en caliente (*watch mode*).
* **Framework Web:** **Express.js (v5.3.0)**.
* **Dependencias Principales (`package.json`):**
  * `express` (^5.3.0): Enrutamiento, middlewares y gestión de peticiones HTTP.
  * `cors` (^2.8.6): Habilitación de Cross-Origin Resource Sharing para comunicación entre frontend y backend.
  * `dotenv` (^18.0.10): Inyección de variables de entorno desde archivo `.env`.
  * `mysql2` (^3.24.6): Driver cliente para MySQL con soporte de promesas asíncronas (`mysql2/promise`) y gestión de Pool de conexiones.
* **Dependencias de Desarrollo:** `@types/express`, `@types/cors`, `@types/node`, `typescript`, `tsx`.
* **Puerto y Escucha:** Puerto `3000` en interfaz `0.0.0.0` (acceso local y en red/VM).

### C. Base de Datos (Capa de Persistencia)
* **Motor:** **MySQL (v8.0+)** / MariaDB.
* **Nombre de Base de Datos:** `fastmile_db`.
* **Codificación y Collation:** `utf8mb4` / `utf8mb4_unicode_ci`.
* **Estructura Relacional:** 6 tablas normalizadas con restricciones de clave foránea (`FOREIGN KEY`), restricciones de validación (`CHECK`) e índices de optimización:
  * `usuarios`: Autenticación y roles.
  * `locales`: Comercios asociados y coordenadas cartesianas (0-100).
  * `productos`: Catálogo, precios base y descuentos.
  * `motociclistas`: Flota, tipo de vehículo (Moto/Bici), estado y coordenadas.
  * `pedidos`: Órdenes, destino, distancia calculada, tarifa y estado.
  * `promociones`: Descuentos flash temporales con expiración programada.

---

## 3. Destacados Técnicos
1. **Tipado Estático Integral:** Todas las entidades del dominio de negocio (`Usuario`, `Local`, `Producto`, `Motociclista`, `Pedido`, `Promocion`, `ApiResponse`) están fuertemente tipadas en TypeScript, minimizando errores en tiempo de ejecución.
2. **Algoritmo de Asignación Euclidiana en 2D:**
   $$\text{distancia} = \sqrt{(x_{\text{cliente}} - x_{\text{moto}})^2 + (y_{\text{cliente}} - y_{\text{moto}})^2}$$
   El despachador evalúa la distancia espacial entre el destino del cliente y todos los repartidores libres, asignando automáticamente el más cercano dentro de una **transacción SQL atómica** (`BEGIN TRANSACTION ... COMMIT`).
3. **Fórmula Tarifaria Oficial en Moneda Nacional (Bolivianos, Bs.):**
   $$\text{Tarifa Total (Bs.)} = 2.50 + (\text{Distancia en km} \times 1.25)$$
   Cálculo dinámico en el servidor y en vivo en el cliente con desglose instantáneo.
4. **Seguridad y Control de Acceso Basado en Roles (RBAC):**
   * Separación estricta entre Administrador (`admin`) y Cliente (`user`).
   * El registro público web fuerza automáticamente el rol `user`.
   * Bloqueo defensivo tanto en interfaz (elementos ocultos y modales inaccesibles) como en lógica de servidor.
5. **Gestión Robusta de Ciclo de Vida de Gráficos:**
   Función defensiva `destroyAllCharts()` que destruye instancias activas de Chart.js antes de alterar el DOM, garantizando que el cambio de páginas nunca rompa la interfaz ni congele la aplicación.
6. **Auditoría del Sistema y Modo Resiliente:**
   Registro de eventos (inicios de sesión, creación de pedidos, despachos, descuentos, altas de entidades) con persistencia y capacidad de respuesta offline mediante datos en caché ante desconexiones de red.

---

# PARTE 2: DETALLE FUNCIONAL (Para Manual de Usuario)

## 1. Requisitos Previos y Acceso al Sistema

### A. Requisitos de Ejecución
* **Frontend:** Servidor web estático corriendo en el puerto `5500` (`http://localhost:5500` o la IP de la máquina en red `http://192.168.x.x:5500`).
* **Backend:** Servidor Node.js Express corriendo en el puerto `3000` (`http://localhost:3000` o `http://192.168.x.x:3000`).
* **Base de Datos:** Servidor MySQL activo en el puerto `3306`, con la base de datos `fastmile_db` importada desde `DB/fastmile_db.sql`.
* **Navegador Web:** Compatible con cualquier navegador moderno (Google Chrome, Mozilla Firefox, Microsoft Edge, Brave, Safari). No requiere extensiones adicionales.

### B. Credenciales de Prueba Oficiales (Datos Semilla / Seeds)
El sistema incluye usuarios preconfigurados en la base de datos para pruebas inmediatas:
* **Cuenta Administrador:**
  * **Usuario:** `admin`
  * **Contraseña:** `admin123`
  * **Rol:** `admin` (Acceso total al sistema).
* **Cuenta Cliente / Usuario:**
  * **Usuario:** `user`
  * **Contraseña:** `user123`
  * **Rol:** `user` (Solo catálogo, pedidos propios y promociones).

> [!TIP]
> En la pantalla de inicio de sesión existen los botones de acceso rápido **👑 Admin Demo** y **🛍️ User Demo**, los cuales rellenan automáticamente los campos sin necesidad de escribirlos.

### C. Proceso de Registro de Nuevos Clientes
1. En la pantalla principal, hacer clic en la pestaña **"Crear Cuenta"**.
2. Ingresar un **Nombre de Usuario** (mínimo 3 caracteres).
3. Ingresar una **Contraseña** (mínimo 4 caracteres).
4. Confirmar la contraseña en el campo **Confirmar Contraseña** (debe coincidir exactamente).
5. Hacer clic en **✨ Crear Cuenta e Ingresar**. El sistema registrará la cuenta asignando de forma estricta el rol `user` e iniciará sesión automáticamente.

### D. Botón Discreto de Conexión (`⚙️`)
En la esquina superior derecha de la pantalla de inicio y en la barra superior de la aplicación se encuentra un botón discreto con un icono de engranaje (`⚙️`) y un indicador luminoso:
* **Punto Verde:** Conexión exitosa con el Backend API.
* **Punto Rojo:** Backend fuera de línea o IP no alcanzable.
* Al hacer clic, se abre el modal para cambiar la dirección del Backend (`API_URL`), ideal al trabajar con máquinas virtuales o diferentes IPs.

---

## 2. Roles de Usuario y Matriz de Permisos

| Módulo / Funcionalidad | Rol Administrador (`admin`) | Rol Cliente (`user`) |
| :--- | :---: | :---: |
| **Dashboard Analítico con Gráficos** | ✅ Acceso Total | ❌ Bloqueado y Oculto |
| **Catálogo de Locales y Productos** | ✅ Ver, Crear y Editar | ✅ Solo Visualizar y Pedir |
| **Editor Maestro de Catálogos** | ✅ Modificar y Eliminar | ❌ Bloqueado y Oculto |
| **Cotizador de Tarifas de Envío** | ✅ Calcular en vivo | ✅ Calcular en vivo |
| **Creación de Pedidos** | ✅ Crear pedidos | ✅ Crear pedidos propios |
| **Despacho de Pedidos (Euclidiano)** | ✅ Asignar Repartidor | ❌ Bloqueado y Oculto |
| **Finalizar Entrega de Pedidos** | ✅ Marcar Completado | ❌ Bloqueado y Oculto |
| **Despacho Cartesiano & Mapa 2D** | ✅ Acceso y Monitoreo | ❌ Bloqueado y Oculto |
| **Registro de Repartidores** | ✅ Alta de motos/bicis | ❌ Bloqueado y Oculto |
| **Promociones Flash** | ✅ Ver y Crear ofertas | ✅ Solo Ver ofertas activas |
| **Gestión de Usuarios** | ✅ Ver y Crear usuarios | ❌ Bloqueado y Oculto |
| **Registro de Auditoría e Impresión** | ✅ Ver e Imprimir PDF | ❌ Bloqueado y Oculto |

---

## 3. Guía Detallada de Pantallas, Formularios y Tareas

### Pantalla 1: Dashboard Analítico (Solo Admin)
* **Propósito:** Centro de mando para supervisión operativa en tiempo real.
* **Componentes Principales:**
  * **Tarjetas de KPI:** Total de Pedidos acumulados, Pedidos Pendientes por despachar, Flota Disponible (unidades libres vs. totales) y Entregas Exitosas.
  * **Gráfico 1 (Doughnut):** Proporción de pedidos según su estado (`Pendiente`, `En camino`, `Completado`).
  * **Gráfico 2 (Barras):** Disponibilidad de la flota de repartidores (`Libres` vs. `Ocupados`).
  * **Gráfico 3 (Líneas):** Curva de tendencia de pedidos agrupados por bloques horarios del día.
* **Botones:** `🔄 Actualizar Datos` para refrescar métricas.

---

### Pantalla 2: Catálogo & Locales (Admin y User)
* **Propósito:** Vitrina comercial de tiendas y productos disponibles para delivery.
* **Elementos Visuales:**
  * Buscador interactivo en vivo por nombre de local o producto.
  * Tarjetas de locales comerciales con su dirección física y coordenadas cartesianas `(X, Y)`.
  * Lista de productos por local con precio base y precio actual en bolivianos (`Bs.`). Si tiene descuento activo, muestra una insignia con el porcentaje rebajado.
* **Acciones:**
  * **Botón `🛒 Pedir`:** Disponible para todos los usuarios. Selecciona el producto, precarga su ID y el del local, y redirige a la pantalla de pedidos.
  * **Botones Admin:** `➕ Nuevo Local`, `🍔 Nuevo Producto`, `✏️ Editor Maestro`, `✏️ Editar Local` y `🏷️ Descuento`.

---

### Pantalla 3: Editor Maestro de Catálogos (Solo Admin)
* **Propósito:** Módulo administrativo para modificar y dar de baja tiendas y productos.
* **Secciones:**
  1. **Tabla de Locales Comerciales:** Muestra ID, Nombre, Dirección, Coordenadas y conteo de productos.
     * Botón `✏️ Editar`: Abre el modal de modificación de local.
     * Botón `🗑️ Eliminar`: Solicita confirmación y elimina el local si no tiene pedidos vinculados.
  2. **Tabla de Productos:** Incluye selector de filtrado por tienda. Muestra ID, Local, Producto, Descripción, Precio Base (`Bs.`), Descuento (`%`) y Precio Final (`Bs.`).
     * Botón `✏️ Editar`: Abre el modal de modificación de producto.
     * Botón `🏷️ Rebaja`: Abre el modal de asignación de descuento porcentual.
     * Botón `🗑️ Eliminar`: Remueve el producto del catálogo tras confirmación.

---

### Pantalla 4: Pedidos & Cotizador de Tarifas (Admin y User)
* **Propósito:** Cotización matemática de fletes, ingreso de nuevas órdenes y seguimiento del flujo de pedidos.
* **Card 1: Cotizador Dinámico de Tarifas:**
  * Campo **Distancia Estimada (km):** Tipo numérico, mínimo `0.1`.
  * Muestra en tiempo real el desglose: `Base: Bs. 2.50 | Costo/km: Bs. 1.25`.
  * Pastilla de resultado: Muestra el total exacto en bolivianos (ej. `Bs. 8.75`).
  * Botón `Cotizar`: Consulta la API oficial para validación de tarifa.
* **Card 2: Formulario de Creación de Pedido:**
  * `Local ID *`: Numérico, obligatorio (ej. `1`).
  * `Producto ID *`: Numérico, obligatorio (ej. `1`).
  * `Cliente Coord X (0-100) *`: Decimal entre `0.0` y `100.0`.
  * `Cliente Coord Y (0-100) *`: Decimal entre `0.0` y `100.0`.
  * Botón `Crear Pedido`: Registra la orden en estado `Pendiente`.
* **Card 3: Listado de Órdenes:**
  * Tarjetas de pedidos con ID, insignia de estado con color distintivo, local, producto, coordenadas de entrega, distancia en km, costo de envío en `Bs.` y repartidor asignado.
  * **Controles Exclusivos de Admin:**
    * Botón `🏍️ Despachar Unidad`: Aparece únicamente en pedidos `Pendientes`.
    * Botón `✅ Finalizar Entrega`: Aparece únicamente en pedidos `En camino`.

---

### Pantalla 5: Despacho & Flota Cartesiana (Solo Admin)
* **Propósito:** Supervisión geográfica sobre un plano bidimensional y control de la flota de repartidores.
* **Componentes:**
  * **Radar Cartesiano 2D (100x100):** Grícula con ejes cartesianos graduados. Muestra marcadores para locales comerciales (`🏢`), motociclistas (`🏍️`/`🚲` en verde si están libres, en rojo si están ocupados) y pedidos en curso.
  * **Asistente de Despacho Euclidiano:** Botón de despacho asistido que ejecuta el algoritmo euclidiano sobre el primer pedido pendiente.
  * **Monitor de Flota:** Lista de todos los repartidores registrados con nombre, vehículo, placa, coordenadas actuales y estado (`Libre` u `Ocupado`).
  * Botón `➕ Registrar Repartidor`: Abre el formulario de alta de nuevo delivery.

---

### Pantalla 6: Promociones Flash (Admin y User)
* **Propósito:** Gestión y consulta de ofertas relámpago con tiempo limitado.
* **Elementos:**
  * Tarjetas de promociones activas con local, producto, porcentaje de descuento y cuenta regresiva de expiración.
  * **Botón Admin:** `🏷️ Nueva Promoción Flash` para crear rebajas con tiempo programado en minutos.

---

### Pantalla 7: Gestión de Usuarios (Solo Admin)
* **Propósito:** Administración de accesos y cuentas del sistema.
* **Elementos:**
  * Tabla con ID de usuario, nombre de usuario, rol (`ADMIN` / `USER`) y fecha de registro.
  * Botón `👤 Nuevo Usuario (Admin)`: Permite crear cuentas tanto de rol `user` como de rol `admin`.

---

### Pantalla 8: Registro & Auditoría con Impresión (Solo Admin)
* **Propósito:** Historial formal de eventos y generación de informes de cumplimiento.
* **Elementos:**
  * Tabla de eventos cronológicos: ID de evento, fecha/hora, categoría (`usuario`, `pedido`, `despacho`, `entrega`, `promo`, `local`, `producto`), título descriptivo, detalle del evento y estado.
  * Botón **`🖨️ Imprimir Reporte / Exportar PDF`**: Activa la vista de impresión con membrete formal, resumen estadístico y firmas de autorización.

---

## 4. Detalle de Formularios y Reglas de Validación

### Tabla de Reglas de Validación

| Formulario | Campo | Tipo de Dato | Obligatorio | Regla de Validación |
| :--- | :--- | :--- | :---: | :--- |
| **Registro Web** | Nombre de Usuario | Texto | Sí | Longitud mínima de 3 caracteres. No duplicado. |
| **Registro Web** | Contraseña | Contraseña | Sí | Longitud mínima de 4 caracteres. Debe coincidir con confirmación. |
| **Nuevo / Editar Local** | Nombre | Texto | Sí | Texto no vacío (ej. "Panchita"). |
| **Nuevo / Editar Local** | Dirección | Texto | Sí | Texto no vacío (ej. "Av. Principal 123"). |
| **Nuevo / Editar Local** | Coord X / Coord Y | Numérico Decimal | Sí | Rango obligatorio entre `0.0` y `100.0`. |
| **Nuevo / Editar Producto** | Local Asociado | Selector | Sí | Debe seleccionarse un local existente. |
| **Nuevo / Editar Producto** | Nombre | Texto | Sí | Texto no vacío. |
| **Nuevo / Editar Producto** | Precio Original | Numérico Decimal | Sí | Debe ser mayor a `0.00 Bs.`. |
| **Nuevo / Editar Producto** | Descuento | Numérico Entero | No | Rango permitido entre `0` y `99%`. |
| **Aplicar Descuento** | Porcentaje | Numérico Entero | Sí | Rango obligatorio entre `1` y `99%`. |
| **Crear Pedido** | Local ID | Numérico Entero | Sí | ID existente en la tabla `locales`. |
| **Crear Pedido** | Producto ID | Numérico Entero | Sí | ID existente en la tabla `productos`. |
| **Crear Pedido** | Cliente Coord X / Y | Numérico Decimal | Sí | Rango obligatorio entre `0.0` y `100.0`. |
| **Nuevo Repartidor** | Nombre Completo | Texto | Sí | Texto no vacío. |
| **Nuevo Repartidor** | Tipo de Vehículo | Selector | Sí | Opciones cerradas: `'Moto'` o `'Bici'`. |
| **Nuevo Repartidor** | Placa o ID | Texto | Sí | Valor único en base de datos (ej. `MOT-552`). |
| **Nuevo Repartidor** | Coord X / Y Inicial | Numérico Decimal | Sí | Rango obligatorio entre `0.0` y `100.0`. |
| **Nueva Promoción** | Local / Producto | Selector | Sí | Entidades existentes y relacionadas. |
| **Nueva Promoción** | Descuento | Numérico Entero | Sí | Rango entre `1` y `100%`. |
| **Nueva Promoción** | Duración | Numérico Entero | Sí | Mayor a `0` minutos. |

---

## 5. Procedimientos Paso a Paso para Tareas Clave

### Tarea A: Cómo crear y cotizar un pedido (Flujo Cliente)
1. Iniciar sesión con una cuenta de cliente (`user`) o registrarse.
2. Ingresar a **🏪 Catálogo & Locales** para revisar los productos disponibles.
3. Hacer clic en **`🛒 Pedir`** sobre el producto deseado (ej. *Pancho Especial*). El sistema cargará automáticamente los identificadores en el formulario de la pestaña **📦 Pedidos & Cotizador**.
4. En el **Cotizador Dinámico**, ingresar la distancia aproximada en kilómetros (ej. `5.0 km`) para verificar la tarifa estimada (ej. `Bs. 8.75`).
5. En el formulario **Crear Nuevo Pedido**, ingresar las coordenadas de entrega del cliente (ej. `X = 60.0`, `Y = 40.0`).
6. Hacer clic en **`Crear Pedido`**. La orden quedará registrada en estado **Pendiente** y se visualizará en la lista de órdenes.

---

### Tarea B: Cómo despachar un pedido mediante el Algoritmo Euclidiano (Flujo Admin)
1. Iniciar sesión con la cuenta **`admin`**.
2. Dirigirse a la vista **📦 Pedidos & Cotizador** o **🏍️ Despacho & Flota**.
3. Localizar la orden en estado **`Pendiente`**.
4. Hacer clic en el botón amarillo **`🏍️ Despachar Unidad`**.
5. **Acción interna del sistema:**
   * El backend evalúa la distancia euclidiana entre las coordenadas del cliente y todos los repartidores en estado `Libre`.
   * Selecciona el repartidor más cercano, asocia su ID al pedido, calcula la distancia real en km y actualiza el pedido a **`En camino`**.
   * Cambia el estado del motociclista a **`Ocupado`**.
6. La pantalla mostrará una notificación de éxito indicando el nombre del repartidor asignado y la distancia calculada.

---

### Tarea C: Cómo finalizar una entrega y liberar la unidad (Flujo Admin)
1. Localizar en la lista de pedidos la orden que se encuentra en estado **`En camino`**.
2. Hacer clic en el botón azul **`✅ Finalizar Entrega`**.
3. **Acción interna del sistema:**
   * El pedido cambia su estado a **`Completado`**.
   * El repartidor asignado es reubicado automáticamente a las coordenadas del cliente `(cliente_x, cliente_y)`.
   * El estado del repartidor vuelve automáticamente a **`Libre`**, quedando disponible para nuevos despachos.
4. Se registra el evento en la auditoría del sistema.

---

### Tarea D: Cómo editar un producto o cambiar su precio en bolivianos (Flujo Admin)
1. Iniciar sesión como **`admin`** e ingresar a **`✏️ Editar Catálogo`**.
2. En la sección **Catálogo de Productos**, buscar el producto deseado (se puede usar el filtro de local).
3. Hacer clic en el botón **`✏️ Editar`** del producto.
4. En el modal emergente, modificar el nombre, descripción, precio base en Bs. o porcentaje de descuento.
5. Observar cómo el campo **Precio Final al Cliente** se recalcula automáticamente en bolivianos (`Bs.`).
6. Hacer clic en **`Actualizar Producto`**. Los cambios se guardan y actualizan inmediatamente en toda la plataforma.

---

### Tarea E: Cómo generar e imprimir el reporte de auditoría oficial (Flujo Admin)
1. Desde el menú lateral de administrador, hacer clic en **`📜 Registro & Auditoría`**.
2. Verificar en la tabla todos los eventos registrados por la plataforma.
3. Hacer clic en el botón superior **`🖨️ Imprimir Reporte / Exportar PDF`**.
4. El navegador desplegará la vista de impresión con estilos corporativos limpios, membrete de FastMile Analytics, fecha y hora de emisión, tabla de eventos formateada y casillas de firma.
5. Seleccionar la impresora física o elegir **"Guardar como PDF"**.

---

## 6. Estados de un Pedido

1. **`Pendiente` (Color Amarillo):**
   * **Significado:** La orden ha sido creada y almacenada en la base de datos, pero aún no tiene repartidor asignado ni ha salido del local comercial.
   * **Acción esperada:** El administrador debe hacer clic en `🏍️ Despachar Unidad` para activar la asignación euclidiana.
2. **`En camino` (Color Azul):**
   * **Significado:** El pedido fue despachado exitosamente. Tiene un repartidor asignado que viaja hacia el destino del cliente. La unidad de transporte está en estado `Ocupado`.
   * **Acción esperada:** Cuando el repartidor realiza la entrega, el administrador hace clic en `✅ Finalizar Entrega`.
3. **`Completado` (Color Verde):**
   * **Significado:** El cliente recibió su pedido satisfactoriamente. La orden queda cerrada como entrega exitosa. El repartidor vuelve al estado `Libre` posicionado en el punto de entrega.
   * **Acción esperada:** Ninguna. Queda archivado en el historial y suma a los KPIs del Dashboard.
4. **`Cancelado` (Color Rojo):**
   * **Significado:** La orden fue anulada por falta de disponibilidad, error en datos o solicitud del cliente. El pedido no genera costos adicionales.

---

## 7. Mensajes de Error Comunes, Alertas y Soluciones

### Error 1: `Host '192.168.x.x' is not allowed to connect to this MySQL server` (Código: ER_HOST_NOT_PRIVILEGED)
* **Causa:** El usuario `root` de MySQL en la máquina virtual o servidor remoto solo tiene permisos de conexión desde `localhost`.
* **Solución:**
  En la consola de MySQL del servidor de base de datos, ejecutar:
  ```sql
  GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' WITH GRANT OPTION;
  FLUSH PRIVILEGES;
  ```

---

### Error 2: `connect ECONNREFUSED 192.168.x.x:3306`
* **Causa:** MySQL no está escuchando en interfaces externas (está atado a `127.0.0.1`) o el puerto `3306` está bloqueado por el firewall de la máquina virtual (UFW en Ubuntu / Firewall de Windows).
* **Solución:**
  1. En Linux editar `/etc/mysql/mysql.conf.d/mysqld.cnf` y fijar: `bind-address = 0.0.0.0`.
  2. Reiniciar el servicio: `sudo systemctl restart mysql`.
  3. Permitir el puerto en el firewall: `sudo ufw allow 3306/tcp`.

---

### Error 3: `Credenciales incorrectas`
* **Causa:** El usuario o la contraseña ingresados en el formulario de inicio de sesión no coinciden con los registros de la tabla `usuarios`.
* **Solución:**
  Verificar que no haya espacios en blanco adicionales y respetar mayúsculas y minúsculas. Si se realizan pruebas, utilizar los botones rápidos **👑 Admin Demo** o **🛍️ User Demo**.

---

### Error 4: `El usuario "xxx" ya existe en el sistema`
* **Causa:** Se intentó registrar una cuenta con un nombre de usuario que ya se encuentra ocupado en la base de datos (campo `UNIQUE`).
* **Solución:**
  Ingresar un nombre de usuario diferente para el nuevo registro.

---

### Error 5: `No hay motociclistas disponibles`
* **Causa:** Al presionar `Despachar Unidad`, no existe ningún repartidor con estado `Libre` en la tabla `motociclistas` (todos están `Ocupados` o la tabla está vacía).
* **Solución:**
  1. Completar alguna entrega en curso para liberar una unidad activa.
  2. O ingresar a **Despacho & Flota** y registrar un nuevo repartidor mediante el botón `➕ Registrar Repartidor`.

---

### Error 6: `Coordenadas deben estar entre 0 y 100`
* **Causa:** Se ingresó un valor negativo o superior a 100 en los campos de coordenadas cartesianas (X o Y) al registrar un local, repartidor o pedido.
* **Solución:**
  Ingresar valores válidos dentro de la cuadrícula estándar del sistema, en el rango decimal de `0.0` a `100.0`.

---

### Error 7: `No se puede eliminar porque tiene pedido(s) asociados en el historial`
* **Causa:** Se intentó borrar un local o producto desde el *Editor Maestro* que tiene órdenes históricas registradas en la tabla `pedidos` (restricción `ON DELETE RESTRICT`).
* **Solución:**
  El sistema protege la integridad financiera y operativa de la base de datos para no dejar órdenes huérfanas. No se deben borrar productos con pedidos activos; en su lugar, se puede modificar su precio o editar su nombre.

---

### Error 8: `Acceso Restringido / Acción no permitida: Requiere privilegios de Administrador`
* **Causa:** Un usuario con rol `user` intentó abrir una vista administrativa (Dashboard, Despacho, Usuarios, Auditoría o Editor de Catálogo) o invocar un modal restringido.
* **Solución:**
  Cerrar sesión e ingresar con una cuenta con rol `admin` (`admin` / `admin123`).

---

### Error 9: `Indicador en Rojo en el icono ⚙️ (API Desconectada / Modo Local)`
* **Causa:** El frontend no logra comunicarse con el servidor backend en `http://localhost:3000` (el backend está detenido o la IP en red es incorrecta).
* **Solución:**
  1. Verificar que en la terminal del backend se haya ejecutado `npm run dev`.
  2. Hacer clic en el icono `⚙️` en la esquina superior derecha del frontend y verificar que la URL configurada coincida con la IP del backend (ej. `http://localhost:3000/api` o `http://192.168.4.112:3000/api`).
