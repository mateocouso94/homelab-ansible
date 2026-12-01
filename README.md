# homelab-ansible

Ansible para los dos mini PC de mi homelab (Debian 13): `homelab-red` (DNS/DHCP y monitorización) y `homelab-apps` (contenedores, entre ellos [mcouso.es](https://mcouso.es)).

## Fase 1: adoptar sin cambiar

El homelab ya funciona y está configurado a mano. Igual que hice al [pasar Cloudflare a Terraform](https://mcouso.es/notas/mi-cloudflare-en-terraform/), la primera fase tiene una sola regla: **Ansible tiene que describir lo que ya existe sin modificar nada**.

**Estado (1 de diciembre de 2026): conseguido.** Los dos equipos pasan `--check --diff` con `changed=0`:

```
homelab-apps : ok=34   changed=0   unreachable=0   failed=0   skipped=10
homelab-red  : ok=39   changed=0   unreachable=0   failed=0   skipped=15
```

Por eso, con los valores por defecto, el playbook **solo comprueba**. Si algo no está como se espera, falla y dice qué; no lo corrige por su cuenta. El objetivo es que esto termine con `changed=0` en los dos equipos:

```bash
ansible-playbook site.yml --check --diff
```

## Qué comprueba

| Rol | Comprueba | Modo que cambia cosas |
|---|---|---|
| `base` | Debian 13, zona horaria Europe/Madrid, paquetes básicos (git, curl, restic, sqlite3...) | `base_manage_timezone: true` |
| `docker` | Docker instalado, servicio habilitado y Compose v2 | Si falta Docker, lo instala desde el repositorio oficial |
| `stacks` | `/opt/ci` viene del repo correcto y **todos** los contenedores de cada stack están en marcha | `stacks_apply: true` → `docker compose up -d` |
| `timers` | Los timers de systemd (git-autocommit, copias, despliegue de la web, informe) están habilitados y activos | `timers_apply: true` |

Qué stacks y timers tiene cada equipo está en `inventory/host_vars/`.

## Cómo se ejecuta

Desde `homelab-red`, el mismo equipo que ejecuta Terraform:

```bash
sudo apt install ansible            # o pipx install ansible-core
git clone https://github.com/mateocouso94/homelab-ansible && cd homelab-ansible

ansible-playbook site.yml --check --diff                # comprobar todo
ansible-playbook site.yml --check --diff --limit homelab-apps
ansible-playbook site.yml --check --tags stacks         # solo los contenedores
```

`homelab-red` se gestiona en local y `homelab-apps` por SSH con clave, con el usuario `mattcouso94` y `sudo` (`-K` pide su contraseña).

## Siguientes fases

1. ~~Conseguir `changed=0` en los dos equipos~~ (hecho). Dejarlo como comprobación periódica.
2. Reconstruir un mini PC desde cero con el playbook (`stacks_apply` y `timers_apply` a `true`), restaurando los datos desde restic.
3. Añadir la réplica de la Raspberry Pi.

## CI

Cada push pasa `ansible-playbook --syntax-check` y `ansible-lint` con el perfil `production`.
