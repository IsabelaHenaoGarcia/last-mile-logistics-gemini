# Plataforma de Logística de Última Milla

Proyecto del Laboratorio de Software, UTP. Todos los datos son ficticios.

Última Milla ayuda a gestionar pedidos desde su creación hasta la entrega. El personal administra clientes,
asignaciones e incidencias desde la web; cada repartidor consulta y actualiza sus pedidos desde la app móvil.

### Prueba la aplicación

- [Abrir versión principal](https://logistica-ultima-milla-brown.vercel.app/login)
- [Abrir versión alternativa](https://logistica-web-seven.vercel.app/login)
- [Descargar app Android (APK)](descargas/app-debug.apk) · 8,8 MB. Para instalarlo, descarga el archivo en un teléfono Android y ábrelo; quizá debas permitir la instalación desde esa fuente.

## Así se ve la aplicación

<p align="center">
  <img src="docs/capturas/web-inicio-sesion.png" alt="Inicio de sesión web" width="43%" />
  &nbsp;&nbsp;
  <img src="docs/capturas/web-panel-operativo.png" alt="Panel operativo web" width="43%" />
</p>
<p align="center"><sub>Web · Inicio de sesión y panel operativo</sub></p>

<p align="center">
  <img src="docs/capturas/web-movil-inicio-sesion.png" alt="Web en celular: inicio de sesión" width="130" />
  &nbsp;&nbsp;
  <img src="docs/capturas/web-movil-pedidos.png" alt="Web en celular: pedidos" width="130" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="docs/capturas/android-inicio-sesion.png" alt="App Android: inicio de sesión" width="130" />
  &nbsp;&nbsp;
  <img src="docs/capturas/android-detalle-pedido.png" alt="App Android: detalle del pedido" width="130" />
</p>
<p align="center"><sub>Web en celular · Inicio y pedidos&nbsp;&nbsp;&nbsp;&nbsp; App Android · Inicio y detalle del pedido</sub></p>

| Carpeta    | Qué es                           | Tecnología                                       |
| ---------- | -------------------------------- | ------------------------------------------------ |
| `backend/` | API REST                         | Laravel 13 + Sanctum, PHP 8.5, PostgreSQL (Neon) |
| `web/`     | Aplicación web (todos los roles) | Angular 21 + Bootstrap 5                         |
| `movil/`   | Aplicación del repartidor        | Ionic 9 + Angular 22 + Capacitor                 |
| `docs/`    | Modelo de datos                  | `modelo_relacional.dbml` (se puede pegar en https://dbdiagram.io) |

Las reglas del proyecto y el patrón para agregar módulos están en [`docs/guia-detallada.md`](docs/guia-detallada.md).

### Qué permite hacer

- **Administración y operación:** gestionar usuarios, comercios, zonas, clientes y pedidos.
- **Despacho:** asignar pedidos a repartidores de la misma zona, según disponibilidad y capacidad.
- **Seguimiento:** actualizar estados, registrar evidencias de entrega y reportar incidencias.
- **Panel:** consultar pedidos por estado, entregas, tiempos e incidencias con filtros.
- **Asistente:** consultar información operativa en lenguaje natural. Solo responde; no cambia pedidos ni otros datos.

La web admite los roles administrador, operador, comercio y repartidor. La app móvil está destinada al rol repartidor.
Los pedidos avanzan por estados controlados: creado → asignado → recogido → en ruta → entregado o no entregado.
También se puede cancelar un pedido creado o asignado. Para marcar una entrega como exitosa se debe registrar evidencia.

### Decisiones del modelo de datos

La aplicación usa un modelo relacional simplificado de 12 tablas. Para mantener los formularios y la operación
directos, algunas pantallas se ajustan respecto a los mockups originales:

| Tema | Cómo funciona en esta aplicación |
| --- | --- |
| Dirección del cliente | Cada cliente tiene una dirección, barrio, indicaciones y zona. No se administra una lista de varias direcciones. |
| Dirección del pedido | Al crear el pedido, se copia la dirección del cliente. El pedido conserva el destino que tenía al crearse. |
| Zona del repartidor | Cada repartidor pertenece a una sola zona. Solo se le pueden asignar pedidos de esa zona. |
| Asignación | Las reglas de zona y disponibilidad siempre aplican. La configuración permite definir el máximo de pedidos activos por repartidor. |
| Estados del pedido | Son estados fijos de la operación; no se pueden crear ni renombrar desde Parametrización. |
| Nota para el comercio | Cada incidencia tiene una nota vigente que se puede editar; no se guarda un historial de versiones de esa nota. |
| Auditoría | Los pedidos muestran quién los creó y las fechas de creación y actualización. Los eventos del pedido guardan quién realizó cada acción. |

El detalle de cómo se adaptan las pantallas está en [Ajustes al modelo](docs/interfaces/README.md#ajustes-al-modelo-los-mockups-se-hicieron-antes-de-simplificar-la-base-de-datos).

## Requisitos

- Windows, macOS o Linux.
- PHP 8.5 con las extensiones `pdo_pgsql`, `pgsql`, `pdo_sqlite` y `sqlite3` activas
  (en `php.ini`, quitar el `;` de `extension=pdo_sqlite` y `extension=sqlite3`; se comprueba con `php -m`).
- Composer, Node.js y npm.
- Ionic CLI: `npm install -g @ionic/cli`.

## 1. Backend (http://localhost:8000)

```bash
cd backend
composer install
cp .env.example .env        # en PowerShell: Copy-Item .env.example .env
php artisan key:generate
```

Abre `backend/.env` y escribe en `DB_PASSWORD` la contraseña de Neon (pídesela al equipo; **nunca** la subas a Git).

```bash
php artisan storage:link    # una sola vez: publica las fotos de evidencias e incidencias
php artisan serve
```

> Las fotos se guardan en `backend/storage/app/public` (cada computador tiene las suyas; no van a Git).
> El backend acepta imágenes de hasta 5 MB, pero PHP trae `upload_max_filesize = 2M`: súbelo a `5M`
> en tu `php.ini` (`php --ini` dice dónde está) si vas a probar con fotos grandes.

> **La base de datos ya está creada y con datos.** No ejecutes `migrate --seed` otra vez y **nunca** ejecutes
> `migrate:fresh`, `migrate:reset`, `migrate:refresh`, `migrate:rollback` ni `db:wipe`: la base es compartida.
> Cuando alguien agregue una migración nueva se aplica solo con `php artisan migrate`, avisando antes al equipo.

Pruebas (usan SQLite en memoria, no tocan Neon ni llaman a la IA):

```bash
php artisan test
```

### Asistente de IA: Google Gemini como proveedor predeterminado

El asistente aparece en el menú **Asistente IA** y en el botón **Resumir con el asistente** de una incidencia.
La llamada se realiza desde el backend y el proveedor predeterminado es **Google Gemini**. Esta implementación
no usa Anthropic; también permite configurar Groq como alternativa. Para cambiar de proveedor no es necesario
modificar el código: configura `backend/.env`:

```env
IA_PROVEEDOR=gemini      # gemini (por defecto) o groq
IA_MODELO=               # vacío = modelo por defecto del proveedor
IA_API_KEY=              # tu clave; nunca la subas a Git
```

- **Google Gemini (predeterminado):** entra a <https://aistudio.google.com/apikey> con una cuenta de Google, pulsa
  "Create API key" y copia la clave en `IA_API_KEY`. El plan gratuito no pide tarjeta. Modelo por defecto:
  `gemini-flash-lite-latest` (el más rápido); para el Flash completo usa `IA_MODELO=gemini-flash-latest`
  (en horas de mucha demanda puede tardar más de 30 s y el asistente dirá que no está disponible).
- **Groq:** entra a <https://console.groq.com/keys>, crea una cuenta gratuita, pulsa "Create API Key" y copia la
  clave en `IA_API_KEY`; pon además `IA_PROVEEDOR=groq`. Modelo por defecto: `llama-3.3-70b-versatile`.

Después de cambiar el `.env`, reinicia `php artisan serve`. Si falta la clave, la IA tarda más de 30 segundos o
el plan gratuito llega a su límite de peticiones, la aplicación muestra "El asistente no está disponible" con
"Reintentar" (el motivo queda en `backend/storage/logs/laravel.log`).

> **Windows: error de certificado SSL (`cURL error 60`).** PHP no trae los certificados raíz. Descarga
> <https://curl.se/ca/cacert.pem>, guárdalo (por ejemplo en `C:\php\cacert.pem`) y en tu `php.ini` deja
> `curl.cainfo = "C:\php\cacert.pem"` y `openssl.cafile = "C:\php\cacert.pem"`. Reinicia `php artisan serve`.

Al asistente solo le llegan datos anonimizados: nunca el nombre, la cédula, el teléfono, el correo ni la
dirección del cliente (los pedidos se identifican por su número). Solo informa: no modifica datos. El acceso está
limitado a administradores y operadores.

## 2. Web (http://localhost:4200)

```bash
cd web
npm install
npm start
```

## 3. Móvil (http://localhost:8100)

```bash
cd movil
npm install
ionic serve
```

La app móvil es solo para el rol repartidor. Debe abrirse en el puerto 8100 (es el que permite el backend).
Para probarla en un teléfono real hay que cambiar `apiUrl` en `movil/src/environments/environment.ts`
por la IP del computador que corre el backend.

También se puede instalar como APK Android. La guía de [despliegue y descarga del APK](docs/DESPLIEGUE.md#5-apk-de-android-github-actions)
explica cómo obtenerlo desde GitHub Actions y cómo instalarlo en el teléfono.

El backend debe estar corriendo para que la web y el móvil funcionen. La dirección de la API está en
`src/environments/environment.ts` de cada proyecto (`http://localhost:8000/api`).

## Usuarios de prueba

Todos con la contraseña `password`.

| Rol           | Correo                      | Qué ve                                                    |
| ------------- | --------------------------- | --------------------------------------------------------- |
| Administrador | `admin@logistica.test`      | Todo (20 pedidos)                                         |
| Operador      | `operador@logistica.test`   | Todo, menos Administración                                |
| Comercio      | `comercio@logistica.test`   | Solo lo de "Tienda La Esquina" (10 pedidos)               |
| Comercio      | `comercio2@logistica.test`  | Solo lo de "Farmacia Vida Sana" (10 pedidos)              |
| Repartidor    | `repartidor@logistica.test` | Solo sus pedidos asignados (14). Es el usuario del móvil  |

## API disponible

La API está en `http://localhost:8000/api`. Primero inicia sesión en `/api/login`; las demás rutas requieren
el token de sesión en el encabezado `Authorization: Bearer <token>`. Los usuarios con rol comercio solo pueden
consultar y modificar información de su propio comercio.

| Método | Ruta                 | Roles                             |
| ------ | -------------------- | --------------------------------- |
| POST   | `/api/login`         | público                           |
| POST   | `/api/logout`        | cualquiera con sesión             |
| GET    | `/api/me`            | cualquiera con sesión             |
| GET    | `/api/pedidos`       | todos (cada uno ve los suyos)     |
| GET    | `/api/pedidos/{id}`  | todos (cada uno ve los suyos)     |
| POST   | `/api/pedidos`       | administrador, operador, comercio |
| PUT    | `/api/pedidos/{id}`  | administrador, operador, comercio |
| GET    | `/api/clientes`      | administrador, operador, comercio |
| POST   | `/api/clientes`      | administrador, operador, comercio |
| PUT    | `/api/clientes/{id}` | administrador, operador, comercio |
| GET    | `/api/incidencias`   | todos (según sus pedidos)         |
| GET    | `/api/incidencias/{id}` | todos (según sus pedidos)      |
| POST   | `/api/pedidos/{id}/incidencias` | administrador, operador, repartidor |
| PUT    | `/api/incidencias/{id}/prioridad` | administrador, operador |
| PUT    | `/api/incidencias/{id}/estado` | administrador, operador   |
| PUT    | `/api/incidencias/{id}/nota` | administrador, operador     |
| POST   | `/api/incidencias/{id}/resumen` | administrador, operador  |
| POST   | `/api/asistente/consultas` | administrador, operador       |
| GET    | `/api/panel/resumen` | administrador, operador, comercio |
| GET    | `/api/panel/indicadores` | administrador, operador       |

Las listas aceptan `?page=2`. La de pedidos filtra con `?estado=`, `?numero=`, `?zona_id=`, `?comercio_id=`,
`?desde=` y `?hasta=` (fecha de creación); la de clientes, con `?buscar=` (nombre, cédula o teléfono) y `?comercio_id=`.
La de incidencias filtra con `?estado=`, `?tipo_incidencia_id=`, `?prioridad=` y `?numero=` (número de pedido).
El usuario de un comercio solo trabaja con lo de su comercio: la API se lo fuerza aunque la petición diga otro.

Una incidencia pasa de `abierta` a `en_revision` y de ahí a `resuelta` (`PUT .../estado` con `estado` y, para
resolver, `resolucion`). El asistente recibe `{ "pregunta": "...", "historial": [...] }` y responde
`{ "data": { "respuesta": "..." } }`; cada consulta queda en `consultas_asistente` como respondida o fallida.

Datos de demostración del módulo de Clientes y Pedidos (8 clientes y 12 pedidos en estado "creado"; es
idempotente y no borra nada): `php artisan db:seed --class=DemoPedidosSeeder`.

Datos de demostración de la operación, para el panel y la app móvil (también idempotente y sin borrar nada):
`php artisan db:seed --class=DemoOperacionSeeder`. Crea `repartidor2@` a `repartidor5@logistica.test` (contraseña
`password`, en zonas distintas; el 3 y el 5 no disponibles), 15 pedidos en estados variados con su historial
(3 quedan asignados a `repartidor@logistica.test`) e incidencias en los no entregados. No crea evidencias.

El panel (`/api/panel/indicadores`) acepta `?desde=`, `?hasta=`, `?zona_id=`, `?comercio_id=` y `?estado=`, y devuelve
los pedidos por estado, el % de entregas exitosas, el tiempo promedio de entrega en minutos y las incidencias por
tipo, zona y repartidor. Un indicador sin base de cálculo llega en `null` ("Sin datos").

Ejemplo:

```bash
curl -X POST http://localhost:8000/api/login -H "Accept: application/json" -H "Content-Type: application/json" -d '{"correo":"comercio@logistica.test","password":"password"}'
curl http://localhost:8000/api/pedidos -H "Accept: application/json" -H "Authorization: Bearer <token>"
```
