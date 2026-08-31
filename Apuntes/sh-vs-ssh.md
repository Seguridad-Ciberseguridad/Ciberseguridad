# Scripts Bash (.sh) — Cómo funcionan, cómo se usan y para qué sirven

> Apunte del **26 de agosto de 2026** — Día 2 HTB-Plan · Kali Linux.

---

## Qué es un script .sh

Es un archivo de texto con comandos Linux escritos en orden. Cuando lo ejecutas, Linux los corre uno por uno de arriba hacia abajo — como una receta.

---

## Estructura de un script

```bash
#!/bin/bash
# Esto es un comentario
echo "Hola desde Kali"
whoami
date
```

- `#!/bin/bash` → **shebang** — obligatorio en la primera línea, le dice al sistema que use bash
- `#` → comentario, no se ejecuta
- El resto → comandos normales de Linux

---

## Cómo crear y ejecutar un script

```bash
# 1. Crear el archivo
nano mi-script.sh

# 2. Dar permiso de ejecución
chmod +x mi-script.sh

# 3. Ejecutar
./mi-script.sh
```

---

## Variables

```bash
#!/bin/bash
NOMBRE="paredes"
echo "Hola $NOMBRE"
```

Salida:
```
Hola paredes
```

---

## Condicionales

```bash
#!/bin/bash
if [ -f /etc/passwd ]; then
    echo "El archivo existe"
else
    echo "No existe"
fi
```

- `-f` → verifica si es un archivo
- `-d` → verifica si es un directorio
- `-r` → verifica si tiene permiso de lectura

---

## Bucles

```bash
#!/bin/bash
for usuario in root paredes kali; do
    echo "Usuario: $usuario"
done
```

Salida:
```
Usuario: root
Usuario: paredes
Usuario: kali
```

---

## Recibir argumentos

```bash
#!/bin/bash
echo "Primer argumento: $1"
echo "Segundo argumento: $2"
```

Ejecutar:
```bash
./script.sh hola mundo
# Primer argumento: hola
# Segundo argumento: mundo
```

---

## Para qué se usa en ciberseguridad

| Uso | Ejemplo |
|---|---|
| **Reconocimiento** | Escanear usuarios, puertos y archivos peligrosos |
| **Hardening** | Aplicar permisos correctos a todo el sistema |
| **Auditoría** | Revisar logs y detectar anomalías |
| **Respuesta a incidentes** | Recolectar evidencia automáticamente |
| **Automatización** | Ejecutar varias herramientas en secuencia |

---

## Script real — Reconocimiento del sistema

```bash
#!/bin/bash
echo "==========================================="
echo " RECONOCIMIENTO DEL SISTEMA"
echo "==========================================="

echo "\n--- Usuario actual ---"
whoami

echo "\n--- Grupos ---"
id

echo "\n--- Usuarios del sistema ---"
cat /etc/passwd | grep /bin/bash

echo "\n--- Puertos abiertos ---"
ss -tulpn

echo "\n--- Archivos con permiso 777 (peligrosos) ---"
find / -perm 777 2>/dev/null

echo "\n--- Procesos corriendo ---"
ps aux

echo "==========================================="
echo " FIN DEL RECONOCIMIENTO"
echo "==========================================="
```

Guardarlo como `recon.sh`, darle permisos y ejecutar:
```bash
chmod +x recon.sh
./recon.sh
```

---

## Permisos recomendados para scripts

```bash
chmod 755 script.sh    # tú ejecutas, otros solo leen
chmod 700 script.sh    # solo tú puedes ejecutarlo
chmod 777 script.sh    # PELIGROSO — cualquiera puede modificarlo
```

---

*Apunte creado el 2026-08-26 — Día 2 HTB-Plan · Kali Linux.*
