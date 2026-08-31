# Permisos en Linux

> Apunte del **25 de agosto de 2026** — Día 1 del plan HTB.
> Practicado directamente en Kali Linux.

---

## 1 — Estructura de permisos

Cuando ejecutas `ls -la` ves algo así:
```
drwxr-xr-x  2 paredes paredes 4096 Aug 25 10:01 proyectos
-rwxr-xr-x  1 paredes paredes   52 Aug 25 10:01 script.sh
lrwxrwxrwx  1 paredes paredes    7 Aug 25 10:01 enlace -> archivo
```

---

## 2 — El primer carácter — tipo de archivo

| Símbolo | Qué es |
|---|---|
| `-` | Archivo normal |
| `d` | Directorio |
| `l` | Enlace simbólico |
| `c` | Dispositivo de caracteres |
| `b` | Dispositivo de bloques |

---

## 3 — Los 9 caracteres siguientes — permisos

Se dividen en 3 grupos de 3:
```
rwx  r-x  r-x
 ↑    ↑    ↑
 │    │    └── Others (todos los demás usuarios)
 │    └─────── Group  (usuarios del mismo grupo)
 └──────────── Owner  (dueño del archivo)
```

Cada grupo tiene 3 posiciones:
```
r = leer      (posición 1)
w = escribir  (posición 2)
x = ejecutar  (posición 3)
- = sin permiso
```

---

## 4 — La tabla de números (octal)

```
r = 4
w = 2
x = 1
- = 0
```

| Binario | Octal | Permisos | Significado |
|---|---|---|---|
| `111` | `7` | `rwx` | todo |
| `110` | `6` | `rw-` | leer y escribir |
| `101` | `5` | `r-x` | leer y ejecutar |
| `100` | `4` | `r--` | solo leer |
| `011` | `3` | `-wx` | escribir y ejecutar |
| `010` | `2` | `-w-` | solo escribir |
| `001` | `1` | `--x` | solo ejecutar |
| `000` | `0` | `---` | sin permisos |

---

## 5 — Permisos más usados en la práctica

| Permiso | Número | Cuándo usarlo |
|---|---|---|
| `rwxr-xr-x` | `755` | Scripts y programas públicos |
| `rw-r--r--` | `644` | Archivos de texto públicos |
| `rw-------` | `600` | Archivos privados (claves SSH) |
| `rwx------` | `700` | Scripts solo para el dueño |
| `rwxrwxrwx` | `777` | Todos tienen todo — **peligroso** |

---

## 6 — Ejemplos reales leídos hoy

```
-rw-rw-r-- 1 paredes paredes 52 Aug 29 10:01 ejemplo.py
```
- Owner (paredes): `rw-` → 6 → leer y escribir
- Group (paredes): `rw-` → 6 → leer y escribir
- Others: `r--` → 4 → solo leer
- **Permiso total: 664**

```
-rwxr-xr-x 1 paredes paredes 52 Aug 29 10:01 ejemplo.py
```
- Owner (paredes): `rwx` → 7 → leer, escribir y ejecutar
- Group (paredes): `r-x` → 5 → leer y ejecutar
- Others: `r-x` → 5 → leer y ejecutar
- **Permiso total: 755**

---

## 7 — Cómo cambiar permisos — chmod

**Con números:**
```bash
chmod 755 script.sh
chmod 600 clave-privada.pem
chmod 644 documento.txt
```

**Con letras:**
```bash
chmod +x script.sh      # agrega ejecutar a todos
chmod -w archivo.txt    # quita escritura a todos
chmod u+x script.sh     # agrega ejecutar solo al dueño
chmod o-r archivo.txt   # quita lectura a otros
```

Donde:
- `u` = owner (dueño)
- `g` = group (grupo)
- `o` = others (otros)
- `a` = all (todos)

---

## 8 — Cómo cambiar dueño — chown

```bash
chown paredes archivo.txt           # cambia el dueño
chown paredes:paredes archivo.txt   # cambia dueño y grupo
chown -R paredes carpeta/           # cambia todo dentro de la carpeta
```

---

## 9 — Caso real en ciberseguridad

Una clave privada SSH con permisos incorrectos:
```bash
-rw-r--r-- id_rsa    # MALO — otros pueden leerla
```
SSH la rechaza directamente. La solución:
```bash
chmod 600 id_rsa
-rw------- id_rsa    # CORRECTO
```

---

*Apunte creado el 2026-08-25 — Día 1 HTB-Plan · Kali Linux.*
