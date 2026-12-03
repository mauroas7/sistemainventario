# Bienes HU

Gestión de los bienes patrimoniales del Hospital Universitario: cada área consulta
sus bienes e informa sus traslados, y Gestión de Bienes (Patrimonio) los vuelca a
Diaguita y hace firmar la ficha de inventario.

Laravel 12 · PHP 8.2 · React 18 + Inertia 2 · Vite 7 + Tailwind 3.

---

## De qué se trata

Cada vez que un bien del hospital cambia de lugar (una computadora, un monitor,
una silla) Patrimonio tiene que enterarse. Hasta ahora el aviso llegaba por
WhatsApp, por mail o no llegaba, y el inventario de fin de año lo descubría tarde:
los bienes no estaban donde decía el registro y nadie respondía por ellos.

Bienes HU es el canal formal para ese aviso:

1. **Informa** quien entrega el bien: lo elige de la lista de su área, con el
   destino, quién lo recibe y el motivo.
2. **Avisa** el sistema, por mail, a Gestión de Bienes, a quien informó y a quien
   lo tenía a cargo.
3. **Acusa recibo** quien lo recibe, y queda la constancia.
4. **Formaliza** Gestión de Bienes: lo carga en Diaguita y cierra el trámite cuando
   se firma la ficha de inventario.

**Informar un traslado**

![Formulario para informar el traslado de un bien](docs/capturas/envio.png)

**La bandeja de quien recibe**

![Bandeja de recepción con un ticket para acusar recibo](docs/capturas/bandeja.png)

**El tablero de Gestión de Bienes**

![Tablero patrimonial con los movimientos de todo el hospital](docs/capturas/tablero.png)

Las capturas son de la demo: los nombres y los bienes son de prueba. Lo
desarrolló un equipo de cinco personas: [Equipo de desarrollo](#equipo-de-desarrollo).

---

## Qué tiene

- **Mis bienes**: coordinadores y usuarios consultan los bienes de su área, con
  buscador, su responsable y su estado.
- **Envío**: cualquier usuario informa el traslado de un bien de su área, con una
  foto opcional. El traslado es efectivo en el acto y sale un aviso por mail a
  Patrimonio, a quien lo informó y al responsable saliente.
- **Recepción**: la bandeja de los movimientos que salen del área o llegan a ella,
  separada en lo que hay para acusar recibo, lo enviado y todo, con el acuse y la
  anulación. Inicio muestra lo pendiente de acusar y los últimos tickets.
- **Control patrimonial** (sólo Gestión de Bienes): el tablero de movimientos con
  filtros, cambio de estado y exportación a CSV; el localizador y el directorio de
  bienes con su alta y edición.
- **Configuración** (sólo el administrador): el alta de áreas y de usuarios. El
  administrador no tiene área ni ve bienes o movimientos.
- Una suite de tests (Pest): `php artisan test`.

---

## Puesta en marcha

### 1. Requisitos

- **PHP 8.2 o superior** y Composer.
- **Node 20.19 o superior** (o 22.12 o superior): Vite 7 no compila con un Node
  20 anterior. Lo declara `engines` en `package.json`.
- **git**: `npm install` baja [`hu-kit`](https://github.com/mauroas7/hu-kit), el
  repo público con la marca que comparten los sistemas del hospital. Qué trae, en
  [`docs/frontend.md`](docs/frontend.md#marca).

### 2. Instalación

```bash
composer install
cp .env.example .env
php artisan key:generate
npm install && npm run build
```

Los dos últimos pasos no son opcionales: sin `APP_KEY` **todas** las rutas
responden 500 con un error del encriptador, y sin los assets compilados revienta
toda pantalla. Los dos fallos parecen errores de código y no lo son.

### 3. Base de datos

Usa **MySQL** (Laragon la deja lista; si no, configurá `DB_*` en `.env`):

```bash
php artisan migrate --seed
```

Eso crea el esquema y siembra sólo **`Catalogos/`, los datos reales**: los estados
de movimiento que el sistema necesita para funcionar y las listas de estados de
bien, tipos de movimiento y motivos. Es lo mismo en todos los entornos, producción
incluida.

**La demo** (`Demo/`) se siembra aparte y a mano: las áreas, los usuarios de prueba
y unos bienes. En producción se niega a correr.

```bash
php artisan db:seed --class="Database\Seeders\Demo\DemoSeeder"
```

Para ver además qué le toca a cada rol, `MovimientosSeeder` siembra la demo y le
suma diez movimientos de las últimas tres semanas, uno por cada paso del circuito.
Sobre una base sin movimientos:

```bash
php artisan db:seed --class="Database\Seeders\Demo\MovimientosSeeder"
```

### Producción

La base de producción nace vacía: no se copia de ninguna otra.

```bash
php artisan migrate --seed --force                                  # el esquema y sólo Catalogos/
php artisan usuarios:crear-administrador sistemas@hospital.edu.ar   # el primer admin
```

El comando pide nombre y contraseña. Desde ahí, el administrador da de alta las
áreas y los usuarios desde Configuración, empezando por Gestión de Bienes, que
carga los bienes desde el Directorio de bienes. Sin áreas no se puede dar de alta
a coordinadores ni usuarios.

- En producción `migrate:fresh`, `migrate:rollback` y `db:wipe` no corren, y la
  demo tampoco aunque se la pida a mano.
- El `.env` de producción cambia, respecto de `.env.example`, lo que sigue. Un
  faltante no avisa: con `MAIL_MAILER=log` los avisos terminan en
  `storage/logs/laravel.log`.
  - `APP_ENV=production`, `APP_DEBUG=false`, `APP_URL` con la dirección real y
    `APP_KEY` generada (`php artisan key:generate`).
  - `DB_*` de la base del servidor.
  - `MAIL_MAILER=smtp` y el relay del hospital (el comentario en `.env.example`),
    `MAIL_FROM_ADDRESS` con una casilla institucional y
    `PATRIMONIO_NOTIFICACIONES_EMAIL` con las casillas de Gestión de Bienes.
  - `TRUSTED_PROXIES` con el proxy del HTTPS y `SESSION_SECURE_COOKIE=true`.
- Las fotos de los movimientos quedan en `storage/app/private/movimientos/`, fuera
  de `public/`: esa carpeta tiene que sobrevivir a cada despliegue.

### 4. Levantarlo

```bash
composer run dev
```

Arranca el servidor y Vite juntos; no hay cola, los mails salen en el momento. O
por separado:

```bash
php artisan serve      # http://127.0.0.1:8000
npm run dev
```

Antes de dar algo por terminado: `php artisan test` y `./vendor/bin/pint`.

---

## Usuarios de prueba

Existen sólo con la demo sembrada. Todas las cuentas usan la contraseña
**`demo1234`** y se llaman *Nombre Test*. El correo dice el puesto y el área:

| correo                        | rol               | cuántas                                   |
| ----------------------------- | ----------------- | ----------------------------------------- |
| `admin@hospital.test`         | Administrador     | una, sin área                             |
| `gestor@patrimonio.test`      | Gestión de Bienes | Silvana                                   |
| `coordinador@<área>.test`     | Coordinador       | una por área                              |
| `usuario@<área>.test`         | Usuario           | una por área; Enfermería suma `usuario2`  |

El área va sin tildes y con guiones: `direccion`, `administracion`,
`recursos-humanos`, `mantenimiento`, `enfermeria`, `laboratorio`, `farmacia`,
`sistemas`. Además, `baja@farmacia.test` está dada de baja: no entra y no se
ofrece como responsable.

El coordinador ve todo lo que sale de su área o llega a ella; el usuario, sólo lo
que informó y lo que lo nombra responsable. Con los movimientos de la demo,
Enfermería lo muestra: la coordinadora ve los tres del área,
`usuario@enfermeria.test` dos y `usuario2@enfermeria.test` ninguno.

---

## Problemas frecuentes

**Todas las rutas responden 500 con un error del encriptador.**
Falta `APP_KEY`: corré `php artisan key:generate`.

**Toda pantalla revienta con un error del manifest de Vite.**
Faltan los assets: corré `npm install && npm run build`.

**Todas las páginas se ven sin estilos.**
Quedó un `public/hot` viejo de un Vite cortado de golpe: la app apunta los assets
a un servidor de desarrollo que no está corriendo. Borralo o volvé a levantar
`npm run dev`.

**`npm install` falla al bajar `hu-kit`.**
Falta git en la máquina, o no tiene salida a GitHub.

---

## Cómo se trabaja con git

- **`main` es lo que está en producción; `test`, lo integrado y probado.** No se
  trabaja directo sobre ninguna de las dos.
- **Una rama por tarea**, que sale de `test` actualizada y vuelve a `test` con un
  merge cuando pasan `php artisan test` y `./vendor/bin/pint`. Después del merge
  se borra, en la máquina y en GitHub.
- **A `main` sólo entra `test`**, entera y por fast-forward, cuando se publica una
  versión, y esa versión lleva su tag (`v1.0.0`, `v1.1.0`…).
- **El mensaje de commit es una línea en castellano**, con el tipo adelante
  (`feat:`, `fix:`, `docs:`, `refactor:`) y el resultado, no la tarea.
- **Un cambio que deja mal un documento de `docs/` lo corrige en el mismo commit.**

---

## Cómo está armado

El código, los comentarios y los nombres de dominio están en español. La
documentación técnica está en `docs/`:

- **[`docs/arquitectura.md`](docs/arquitectura.md)**: capas, roles, el circuito de
  un movimiento, mails, fotos, datos y tests.
- **[`docs/frontend.md`](docs/frontend.md)**: React + Inertia, marca, formularios y
  datos. Leelo antes de tocar `resources/js/`.
- **[`docs/comentarios.md`](docs/comentarios.md)**: la regla de comentarios, que
  verifica un test.

---

## Equipo de desarrollo

Este proyecto fue desarrollado por:

- **Gianfranco Godoy** — [LinkedIn](https://www.linkedin.com/in/gianfranco-godoy-3b9808237/)
- **Mauro Astudillo** — [LinkedIn](https://www.linkedin.com/in/mauroastudillo/)
- **Franco Josue Osorio Scheggia** — [LinkedIn](https://www.linkedin.com/in/franco-josu%C3%A9-osorio-scheggia/)
- **Felipe Lemir Mercado** — [LinkedIn](https://www.linkedin.com/in/felipe-lemir/)
- **Jerónimo Asenjo** — [LinkedIn](https://www.linkedin.com/in/jeronimo-asenjo-031778219/)
