# ansible-nginx-endurecido

[![CI](https://github.com/reyalejandro/ansible-nginx-endurecido/actions/workflows/ci.yml/badge.svg)](https://github.com/reyalejandro/ansible-nginx-endurecido/actions/workflows/ci.yml)
[![Pages](https://github.com/reyalejandro/ansible-nginx-endurecido/actions/workflows/pages.yml/badge.svg)](https://reyalejandro.github.io/ansible-nginx-endurecido/)

> **In English:** an Ansible role (`nginx_endurecido`) that installs nginx on Ubuntu 24.04 with hardening on by default: `server_tokens off`, five security headers on every response (errors included), only `GET`/`HEAD` allowed, short timeouts and a `/healthz` endpoint. The config template is validated with `nginx -t` before it replaces the live file, and changes trigger a reload through a handler. Every push runs `ansible-lint` (production profile) and `molecule test` in GitHub Actions: Molecule starts a disposable Docker container with systemd, applies the role, applies it again to prove idempotence, and verifies `/healthz` and the headers over HTTP. Live page: <https://reyalejandro.github.io/ansible-nginx-endurecido/>

Proyecto de portfolio de diciembre de 2026. Respalda la experiencia con Ansible que figura en mi CV.

## Qué resuelve

Un nginx recién instalado responde bien, pero anuncia su versión, no manda cabeceras de seguridad, acepta cualquier método HTTP y no tiene un endpoint de salud para el balanceador. Hacerlo a mano en cada servidor es lento y se olvida algo. Este rol deja esa configuración escrita como código, la aplica igual en todos los servidores y la prueba sola en cada cambio, así que un error en la plantilla se detecta en el CI y no en producción.

## Cómo funciona

```mermaid
flowchart LR
    A[git push] --> B[GitHub Actions]
    B --> C[ansible-lint<br/>perfil production]
    B --> Q[quickstart-ubuntu<br/>python3.13 de deadsnakes<br/>+ pip install]
    C --> M
    subgraph M [molecule test]
      direction LR
      D1[create<br/>contenedor Ubuntu 24.04<br/>con systemd] --> D2[converge<br/>aplica el rol]
      D2 --> D3[idempotence<br/>segunda pasada: changed=0]
      D3 --> D4[verify<br/>uri: /healthz, 404, 405<br/>y cabeceras]
      D4 --> D5[destroy]
    end
```

Qué hace el rol (`roles/nginx_endurecido/tasks/main.yml`), paso a paso:

1. **Instala nginx** con `apt` (refresca el índice sólo si tiene más de una hora, para que la segunda pasada no marque cambios).
2. **Escribe `/etc/nginx/nginx.conf`** desde `templates/nginx.conf.j2` con `validate: nginx -t -c %s`: Ansible prueba la plantilla en un archivo temporal y sólo reemplaza la configuración real si nginx la acepta.
3. **Si el archivo cambió, avisa al handler** `Recargar nginx`, que hace `reload` (sin cortar conexiones) al final de la corrida.
4. **Deja nginx iniciado y habilitado** al arranque con `service`.

Qué queda configurado:

| Medida | Dónde | Para qué |
|---|---|---|
| `server_tokens off` | bloque `http` | La cabecera `Server` dice sólo `nginx`, sin versión: no le regala a un atacante qué CVE probar. |
| `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Content-Security-Policy`, `Permissions-Policy` | `add_header ... always` en el `server` | Se mandan en todas las respuestas, también en 404 y 405. Valores en `defaults/main.yml`. |
| Sólo `GET` y `HEAD` | `if ($request_method ...) { return 405; }` | El sitio es de lectura; cualquier otro método recibe 405. |
| Timeouts de 10–15 s y `client_max_body_size 1m` | bloque `http` | Corta clientes lentos (slowloris) y subidas grandes. |
| `autoindex off` | `server` | No lista carpetas. |
| `location = /healthz` | `server` | Devuelve `200 ok` en texto plano y sin log, para balanceadores y monitoreo. |

Variables (todas con prefijo del rol, en `defaults/main.yml`): `nginx_endurecido_listen_port` (80), `nginx_endurecido_server_name` (`_`), `nginx_endurecido_root` (`/var/www/html`), `nginx_endurecido_client_max_body_size` (`1m`) y `nginx_endurecido_security_headers` (diccionario nombre → valor).

## Qué prueba el CI (`.github/workflows/ci.yml`)

1. **`ansible-lint`** con el perfil `production` (el más estricto): nombres de tareas, módulos con FQCN, permisos de archivos, variables con prefijo del rol, metadatos y YAML.
2. **`molecule test`**, con la secuencia fijada en `molecule/default/molecule.yml`: `dependency` (instala `community.docker` y `ansible.posix` fijadas en `requirements.yml`) → `destroy` → `syntax` → `create` → `converge` → `idempotence` → `verify` → `destroy`.
3. **`verify`** (`molecule/default/verify.yml`) comprueba desde adentro del contenedor:
   - `nginx -t` pasa con la configuración activa;
   - `GET /healthz` responde `200` con cuerpo `ok`;
   - la cabecera `Server` es exactamente `nginx`;
   - las cinco cabeceras de seguridad están con el valor esperado (escrito en la prueba, no leído del rol, para que un cambio accidental en los defaults rompa el CI);
   - `POST /healthz` devuelve `405` con `Server: nginx` y las cinco cabeceras con su valor;
   - `GET /no-existe` devuelve `404` con `Server: nginx` y las cinco cabeceras con su valor.
4. **`quickstart-ubuntu`** reproduce en un runner Ubuntu 24.04 (cuyo `python3` es 3.12) la instalación del inicio rápido: instala `python3.13` desde el PPA deadsnakes, crea el venv, instala `requirements.txt` y comprueba que `ansible`, `molecule` y `ansible-lint` arrancan. No repite `molecule test`, que ya corre en el job anterior.
5. El log completo de Molecule se sube como artefacto `molecule-log` en cada corrida.

La imagen de prueba es `geerlingguy/docker-ubuntu2404-ansible` fijada por digest `sha256:3456f49e…`, y las versiones de Python también están fijadas en `requirements.txt` (ansible-core 2.22.1, ansible-lint 26.11.1, molecule 26.11.1, molecule-plugins[docker] 26.11.0).

## Inicio rápido

Necesitás Linux, macOS o WSL2 con **Docker** corriendo y **Python 3.13 o más nuevo** (ansible-core 2.22 no corre como controlador en Windows nativo). Después de clonar, un solo comando crea el entorno e instala todo y corre la prueba completa:

```bash
python3 -m venv .venv && . .venv/bin/activate && pip install -r requirements.txt && molecule test
```

**Ubuntu 24.04 y WSL2 (su distribución por defecto):** ahí `python3` es 3.12 y `pip install` falla porque ansible-core 2.22.1 pide 3.13. Instalá antes Python 3.13 desde el PPA deadsnakes y usá `python3.13` en lugar de `python3`:

```bash
sudo add-apt-repository -y ppa:deadsnakes/ppa && sudo apt-get install -y python3.13 python3.13-venv
python3.13 -m venv .venv && . .venv/bin/activate && pip install -r requirements.txt && molecule test
```

El job `quickstart-ubuntu` del CI corre esa instalación en Ubuntu 24.04 en cada push.

Otros comandos útiles con el entorno activado:

```bash
ansible-lint                # mismo lint que el CI
molecule converge           # deja el contenedor levantado con el rol aplicado
molecule login              # entrar al contenedor
molecule destroy            # borrarlo
```

Para usarlo en servidores reales, un playbook mínimo (con `roles_path` apuntando a `roles/`):

```yaml
- hosts: web
  become: true
  roles:
    - role: nginx_endurecido
      vars:
        nginx_endurecido_server_name: ejemplo.com
```

## Estructura

```
roles/nginx_endurecido/
  defaults/main.yml        variables con valores por defecto
  tasks/main.yml           instalar, plantilla validada, servicio
  handlers/main.yml        reload de nginx
  templates/nginx.conf.j2  nginx.conf endurecido con /healthz
  meta/main.yml            metadatos de Galaxy (Ubuntu noble, licencia MIT)
molecule/default/
  molecule.yml             driver docker, imagen por digest, secuencia de prueba
  converge.yml             aplica el rol
  verify.yml               pruebas HTTP con ansible.builtin.uri
requirements.txt           versiones fijadas de Python
requirements.yml           colecciones fijadas de Ansible
.ansible-lint              perfil production
.github/workflows/ci.yml   lint + molecule
.github/workflows/pages.yml publica site/ en GitHub Pages
site/index.html            página del proyecto (en inglés)
```

## Herramientas y metodologías

### Herramientas

| Herramienta | Qué es | Qué hace en este proyecto | Para qué sirve |
|---|---|---|---|
| Ansible (ansible-core 2.22.1) | Herramienta de automatización sin agente: se conecta por SSH (o Docker) y aplica tareas declarativas. | Ejecuta el rol: instala nginx, escribe la configuración y maneja el servicio. | Configurar decenas o cientos de servidores igual, sin entrar uno por uno. |
| Rol de Ansible | Unidad reutilizable con tareas, variables, handlers, plantillas y metadatos en carpetas fijas. | `roles/nginx_endurecido` empaqueta todo el endurecimiento. | Reusar la misma configuración en otros playbooks o proyectos. |
| Jinja2 | Motor de plantillas de Python que usa Ansible. | Genera `nginx.conf` y arma una línea `add_header` por cada cabecera del diccionario. | Una sola plantilla para todos los entornos, cambiando sólo variables. |
| Handlers | Tareas de Ansible que corren sólo si otra tarea avisó un cambio. | `Recargar nginx` corre sólo cuando la plantilla cambió. | No reiniciar servicios sin necesidad. |
| nginx | Servidor web y proxy inverso. | Es lo que se instala y endurece; sirve `/healthz` y la página por defecto. | Publicar sitios, terminar TLS y balancear tráfico. |
| systemd | Gestor de servicios de Linux. | Arranca nginx dentro del contenedor de prueba igual que en un servidor. | Que la prueba use `service` de verdad y no un atajo. |
| apt | Gestor de paquetes de Debian/Ubuntu. | Instala el paquete `nginx`. | Instalar software de los repositorios oficiales. |
| Molecule 26.11.1 | Framework para probar roles de Ansible. | Crea el contenedor, aplica el rol, comprueba idempotencia, corre `verify.yml` y destruye todo. | Probar automatización de infraestructura antes de tocar servidores reales. |
| molecule-plugins[docker] 26.11.0 | Driver de Molecule para usar contenedores Docker como máquinas de prueba. | Levanta el contenedor Ubuntu 24.04 privilegiado con systemd. | Pruebas rápidas y desechables sin máquinas virtuales. |
| Docker | Motor de contenedores. | Corre la máquina de prueba en el runner del CI o en tu equipo. | Entornos aislados y reproducibles. |
| geerlingguy/docker-ubuntu2404-ansible | Imagen pública de Ubuntu 24.04 preparada para Ansible (Python y systemd). | Es el "servidor" de prueba, fijado por digest. | No tener que construir una imagen propia con systemd. |
| community.docker 5.4.1 y ansible.posix 2.2.2 | Colecciones de Ansible. | Las usa el driver docker de Molecule para crear y borrar el contenedor. | Manejar Docker y utilidades POSIX desde Ansible. |
| ansible-galaxy | CLI para instalar roles y colecciones. | Instala las colecciones de `requirements.yml` (lo invoca Molecule y el job de lint). | Dependencias de Ansible con versión fija. |
| ansible-lint 26.11.1 (incluye yamllint) | Linter de Ansible. | Revisa el rol y el escenario con el perfil `production`. | Detectar malas prácticas y errores antes de ejecutar. |
| Python 3.13 y pip | Lenguaje en el que corren Ansible y Molecule, y su instalador de paquetes. | `pip install -r requirements.txt` instala las versiones fijadas. | Entorno reproducible en cualquier máquina. |
| venv | Módulo de Python que crea entornos aislados. | `.venv` separa las versiones fijadas del Python del sistema. | No romper otros proyectos ni el Python del sistema. |
| PPA deadsnakes | Repositorio de paquetes de Ubuntu con versiones de Python que la distribución no trae. | Da `python3.13` en Ubuntu 24.04 / WSL2 (job `quickstart-ubuntu` y guía de inicio rápido). | Usar un Python más nuevo sin compilarlo. |
| GitHub Actions | CI/CD integrado en GitHub. | Workflow `ci.yml` (lint → molecule, más `quickstart-ubuntu`) y `pages.yml` (publica la página). | Probar y publicar automáticamente en cada push. |
| actions/checkout, actions/setup-python, actions/upload-artifact | Acciones oficiales, fijadas por SHA. | Bajan el código, instalan Python 3.13 con caché de pip y suben el log de Molecule. | Pasos estándar del CI sin scripts propios. |
| actions/configure-pages, upload-pages-artifact, deploy-pages | Acciones oficiales de GitHub Pages, fijadas por SHA. | Empaquetan `site/` y lo publican. | Publicar un sitio estático sin servidor. |
| GitHub Pages | Hosting estático gratuito de GitHub. | Sirve la página del proyecto en inglés. | Mostrar el proyecto sin pagar hosting ni crear cuentas. |
| HTML, CSS y JavaScript | Lenguajes del navegador: estructura, estilo y lógica. | `site/index.html` es un solo archivo sin frameworks: HTML para el contenido, CSS para el diseño y la animación del diagrama SVG (respeta `prefers-reduced-motion`), y un script corto que consulta el estado del CI. | Una página liviana que funciona en cualquier hosting estático. |
| SVG | Formato de gráficos vectoriales dentro del HTML. | Dibuja el diagrama de etapas del pipeline en la portada. | Diagramas nítidos en cualquier pantalla sin imágenes aparte. |
| API REST de GitHub | Interfaz HTTP pública de GitHub. | La página pide con `fetch` la última corrida de `ci.yml` en `main` (`/repos/.../actions/workflows/ci.yml/runs`, sin token) y muestra su resultado. | Mostrar el estado real del CI en vivo; si la API no responde, queda el badge. |
| Mermaid | Lenguaje de diagramas en texto que GitHub dibuja. | El diagrama de este README. | Diagramas versionados junto al código. |
| Git y GitHub | Control de versiones y alojamiento del repositorio. | Historial, badges y disparo del CI. | Trabajo colaborativo y trazabilidad. |

### Metodologías y prácticas

| Metodología / práctica | Cómo se aplica en este repo |
|---|---|
| Infraestructura como código (IaC) | La configuración de nginx vive en una plantilla versionada y se aplica con Ansible; no hay pasos manuales. |
| Configuración declarativa e idempotente | Las tareas describen el estado final (paquete presente, archivo con este contenido, servicio activo). Molecule corre el rol dos veces y falla si la segunda marca cambios. |
| Pruebas automatizadas de infraestructura (converge → idempotence → verify) | `verify.yml` expresa el comportamiento esperado (200 en `/healthz`, cabeceras en 200, 404 y 405) y el CI lo comprueba en cada cambio. No es TDD: el rol y sus pruebas entraron en el mismo commit, la prueba no se escribió antes que el código. |
| Shift-left / DevSecOps | El endurecimiento y su prueba están en el CI: una cabecera que falte o una versión expuesta rompe el build antes de llegar a un servidor. |
| Hardening y defensa en profundidad | Varias capas chicas: sin versión, cabeceras, métodos limitados, timeouts, límite de cuerpo, sin listado de carpetas. |
| Validar antes de aplicar | `validate: nginx -t -c %s`: una plantilla inválida nunca reemplaza la configuración que está funcionando. |
| Health checks (práctica SRE) | `/healthz` da a balanceadores y monitoreo una señal barata de que nginx responde. |
| Infraestructura efímera e inmutable | Cada prueba crea un contenedor nuevo y lo destruye; la imagen está fijada por digest. |
| Reproducibilidad y seguridad de la cadena de suministro | Versiones fijadas en `requirements.txt` y `requirements.yml`, imagen por digest y acciones de GitHub fijadas por SHA. |
| Mínimo privilegio en CI | `permissions: contents: read` en el CI; `pages: write` e `id-token: write` sólo en el job de deploy. |
| Integración continua y trunk-based | Una sola rama `main`; cada push corre lint y pruebas. |
| Documentación como código | README y página viven en el repo y se publican desde el mismo pipeline. |

## Qué salió mal y cómo lo resolví

La primera corrida del CI pasó en verde, pero llegar a esa configuración tuvo obstáculos reales:

- **No puedo correr Ansible ni Docker en mi equipo (Windows).** ansible-core no funciona como controlador en Windows nativo y no tengo Docker local. Resolví usar GitHub Actions como entorno de ejecución y leer el código fuente de Molecule, molecule-plugins, ansible-core y ansible-lint (las versiones exactas fijadas) antes de escribir la configuración, en lugar de ir probando a ciegas.
- **Molecule 26 ya no agrega `roles/` al roles path.** Lo vi en `provisioner/ansible.py`: sólo exporta `ANSIBLE_CONFIG`. Lo resolví con `ANSIBLE_ROLES_PATH: ${MOLECULE_PROJECT_DIRECTORY}/roles` en `molecule.yml`.
- **El driver docker reemplaza el comando del contenedor por un `sleep`.** Así systemd no arranca y `service` falla. Lo resolví con `override_command: false`, `privileged`, `cgroupns_mode: host` y el volumen `/sys/fs/cgroup`.
- **`nginx -t -c <temporal>` resuelve los `include` relativos contra la carpeta del temporal.** Para que la validación no falle, la plantilla usa rutas absolutas (`/etc/nginx/mime.types`, `/etc/nginx/modules-enabled/*.conf`).
- **`add_header` dentro de un `location` borra los heredados**, y sin `always` no se manda en errores. Por eso las cabeceras van en el `server` con `always`, y `verify` comprueba que las respuestas 404 y 405 también tengan las cinco.
- **Una revisión encontró que el README prometía más de lo que probaba:** `verify` sólo miraba dos cabeceras en el 405 y nunca probaba el 404, la portada presentaba la práctica como TDD sin que el historial lo respaldara, el diagrama era ilegible en celular y el inicio rápido fallaba en Ubuntu 24.04/WSL2. Agregué las pruebas que faltaban, saqué la etiqueta TDD, rehice el diagrama en vertical y sumé el job `quickstart-ubuntu`.
- **ansible-core 2.22.1 exige Python 3.13 o más.** El CI fija Python 3.13.
- **La primera corrida del workflow de Pages falló** porque se disparó con el push mientras el repo seguía privado y Pages no estaba habilitado (Pages gratis sólo funciona en repos públicos). Lo resolví publicando el repo después del CI en verde y de revisar el historial en busca de secretos, habilitando Pages con `build_type=workflow` y relanzando el deploy con `workflow_dispatch`.
- **Queda una advertencia de Molecule:** `Missing roles requirements file`, porque el paso `dependency` también busca un archivo de roles y este proyecto sólo usa colecciones. No afecta la prueba.

## Qué mejoraría

- Agregar TLS (certificado de prueba autofirmado en Molecule, `ssl_protocols TLSv1.2 TLSv1.3` y `Strict-Transport-Security`).
- Un segundo escenario con Debian 12 o Rocky Linux para probar en más distribuciones.
- Rate limiting (`limit_req`) y un escáner de cabeceras externo en el CI.
- Publicar el rol en Ansible Galaxy con versiones semánticas.

## Licencia

MIT.
