# MesaLista · Servidor

API REST de MesaLista, el servicio de reserva de mesas: **Node.js** y
**PostgreSQL 16** detrás de **nginx** (HTTPS), en una máquina de Azure con Ubuntu
Server 24.04. Todas las reglas (disponibilidad, plazos, mesas, QR, pagos…) están
aquí: la web y la app solo muestran datos y envían peticiones.

| Parte | Repositorio |
|---|---|
| API REST, base de datos y nginx | [Servidor](https://github.com/LXAST-MesaLista/Servidor) |
| Web de clientes y panel del restaurante | [WEB](https://github.com/LXAST-MesaLista/WEB) |
| App Android de los clientes | [APP](https://github.com/LXAST-MesaLista/APP) |
| Despliegue automático | [despliegue-mesalista-ansible](https://github.com/LXAST-MesaLista/despliegue-mesalista-ansible) |

```
Internet ──HTTPS──▶ nginx ──┬── /api/v1/* ──▶ API (Node.js, 127.0.0.1:8091) ──▶ PostgreSQL 16
                            └── /         ──▶ web (Node.js, 127.0.0.1:8092)
cron ──▶ bin/worker.js (cada minuto y a diario)
```

- Sin framework: `node:http` y dos dependencias, `pg` y `argon2`. Node.js 20.11 o
  posterior (`install.sh` instala la 24).
- Una mesa no se reserva dos veces: se bloquea con `SELECT … FOR UPDATE` y, además,
  PostgreSQL rechaza los solapamientos (RF-09).
- Los cambios de las reservas se avisan por push (FCM); el correo (Azure) solo sirve
  para restablecer la contraseña. Lo que falla al enviarse lo reintenta `worker.js`.

## Instalar

En una máquina con Ubuntu Server 24.04, IP pública estática, etiqueta DNS y los
puertos 80 y 443 abiertos (el 22, solo para tu IP):

```bash
git clone https://github.com/LXAST-MesaLista/Servidor.git ~/Servidor
cd ~/Servidor && sudo bash despliegue/install.sh
```

Pide el dominio, los correos, la contraseña del administrador y el PIN de «Cerrar
local». **Actualizar:** `git pull` y volver a ejecutarlo (no borra datos).
Para instalar el servidor y la web con una sola orden, usa
[despliegue-mesalista-ansible](https://github.com/LXAST-MesaLista/despliegue-mesalista-ansible).

## Administrar

| Orden | Para qué |
|---|---|
| `sudo mesalista estado` | Comprobar servicios, HTTPS, claves externas, colas y copias |
| `sudo mesalista logs` · `reiniciar` | Ver los mensajes de la API o reiniciarla |
| `sudo mesalista usuario admin\|staff <correo> "<nombre>"` | Crear una cuenta del personal |
| `sudo mesalista pin` | Cambiar el PIN de «Cerrar local» |
| `sudo mesalista correo` · `push <archivo.json>` · `paypal` | Configurar Azure, Firebase o PayPal sandbox |
| `sudo mesalista worker [--diario]` | Lanzar a mano las tareas de cron |

## Restaurante preconfigurado

La primera instalación carga `bd/restaurante.sql`: 14 mesas (8 de sala, 4 de terraza
y 2 extra para unir), comidas de 13:00 a 16:00 y cenas de 20:00 a 00:00 todos los
días. Para otro local, edita ese archivo antes de instalar; después, todo se cambia
desde el panel, en Administración.

## Carpetas

| Carpeta | Qué hay |
|---|---|
| `src/` | La API: `server.js` (entrada), `app.js`, `routes.js` (rutas) y `booking.js` (reglas de las reservas) |
| `bin/` | Tareas de cron, cuentas del personal y configuración de los servicios externos |
| `bd/` | Esquema, datos imprescindibles y restaurante inicial |
| `config/` | `config.example.json` (`config.json` lleva las claves y no se sube a Git) |
| `despliegue/` | Instalador, comando `mesalista`, nginx, systemd y copias de seguridad |

## Documentación

| Documento | Qué explica |
|---|---|
| [instalacion.md](docs/instalacion.md) | Instalación, `config.json`, administración, copias y problemas |
| [integracion.md](docs/integracion.md) | Cómo conectar la web y la app con la API |
| [openapi.yaml](docs/openapi.yaml) | Todas las rutas de la API |
| [manual-rutas.md](docs/manual-rutas.md) | Cómo funcionan las rutas por dentro |
| [manual-base-de-datos.md](docs/manual-base-de-datos.md) | Cómo se conecta con PostgreSQL |
| [integracion-tecnologias.md](docs/integracion-tecnologias.md) | Todas las tecnologías del proyecto, con diagramas |
