# Usuarios, Grupos y Permisos — Comandos clave

> Apunte del **26 de agosto de 2026** — Día 2 HTB-Plan · Kali Linux.

---

## Comandos y qué devuelven

| Comando | Qué devuelve |
|---|---|
| `whoami` | Tu usuario actual — ej: `paredes` |
| `id` | Tu usuario + todos tus grupos — ej: `uid=1001(paredes) gid=1001(paredes) groups=27(sudo)` |
| `cat /etc/passwd` | Lista de todos los usuarios del sistema con su home y shell |
| `cat /etc/group` | Lista de todos los grupos y qué usuarios pertenecen a cada uno |
| `sudo cat /etc/shadow` | Hashes de contraseñas — solo root puede leerlo |
| `sudo su` | Cambia al usuario root |
| `su - paredes` | Cambia al usuario paredes (carga su entorno completo) |
| `find / -user paredes` | Todos los archivos que pertenecen al usuario paredes |
| `find / -group sudo` | Todos los archivos que pertenecen al grupo sudo |
| `find / -perm 777` | Archivos con permisos totales — peligrosos en producción |

---

## Lo que aprendiste hoy

- `*` en `/etc/shadow` → cuenta sin contraseña (sistema)
- `!` en `/etc/shadow` → cuenta bloqueada (servicios)
- `$y$` en `/etc/shadow` → contraseña hasheada con **yescrypt**
- Solo `root` puede leer `/etc/shadow`
- `find / -perm 777` es el primer comando que corre un atacante tras entrar al sistema

---

*Apunte creado el 2026-08-26 — Día 2 HTB-Plan · Kali Linux.*
