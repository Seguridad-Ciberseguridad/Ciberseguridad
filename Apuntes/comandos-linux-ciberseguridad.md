# Comandos Linux para Ciberseguridad

> Apunte de referencia rápida — Kali Linux.
> Creado: 2026-08-25

---

## 1 — Navegación y sistema de archivos

| Comando | Para qué sirve | Ejemplo |
|---|---|---|
| `pwd` | Ver en qué directorio estás | `pwd` |
| `ls` | Listar archivos | `ls` |
| `ls -la` | Listar con permisos, ocultos y detalles | `ls -la` |
| `cd` | Entrar a una carpeta | `cd /home/paredes` |
| `cd ..` | Subir un nivel | `cd ..` |
| `cd ~` | Ir al directorio home | `cd ~` |
| `tree` | Ver estructura en árbol | `tree /home` |
| `find` | Buscar archivos | `find / -name "*.txt"` |
| `locate` | Buscar archivos rápido (usa base de datos) | `locate passwd` |
| `which` | Ver dónde está un programa | `which python3` |
| `whereis` | Ver todas las rutas de un programa | `whereis nmap` |

```bash
pwd
ls -la
cd /home/paredes
cd ..
find / -name "*.txt"
which python3
tree /home
```

---

## 2 — Archivos y directorios

| Comando | Para qué sirve | Ejemplo |
|---|---|---|
| `touch` | Crear archivo vacío | `touch archivo.txt` |
| `mkdir` | Crear directorio | `mkdir proyectos` |
| `mkdir -p` | Crear estructura completa | `mkdir -p proyectos/seguridad/scripts` |
| `cp` | Copiar archivo | `cp archivo.txt copia.txt` |
| `cp -r` | Copiar carpeta completa | `cp -r carpeta/ backup/` |
| `mv` | Mover o renombrar | `mv archivo.txt documentos/` |
| `rm` | Borrar archivo | `rm archivo.txt` |
| `rm -rf` | Borrar carpeta completa | `rm -rf carpeta/` |
| `cat` | Ver contenido de archivo | `cat /etc/passwd` |
| `less` | Ver archivo página por página | `less /var/log/syslog` |
| `head` | Ver primeras líneas | `head -n 20 archivo.txt` |
| `tail` | Ver últimas líneas | `tail -n 20 /var/log/auth.log` |
| `tail -f` | Ver logs en tiempo real | `tail -f /var/log/syslog` |
| `nano` | Editor de texto fácil | `nano script.sh` |
| `vim` | Editor de texto profesional | `vim config.txt` |

```bash
touch archivo.txt
mkdir -p proyectos/seguridad/scripts
cp -r carpeta/ backup/
mv archivo.txt documentos/
rm -rf carpeta/
cat /etc/passwd
tail -f /var/log/syslog
nano script.sh
```

---

## 3 — Permisos y usuarios

| Comando | Para qué sirve | Ejemplo |
|---|---|---|
| `chmod` | Cambiar permisos | `chmod 755 script.sh` |
| `chown` | Cambiar dueño | `chown paredes archivo.txt` |
| `chgrp` | Cambiar grupo | `chgrp sudo archivo.txt` |
| `whoami` | Ver usuario actual | `whoami` |
| `id` | Ver usuario y grupos | `id paredes` |
| `su` | Cambiar de usuario | `su - paredes` |
| `sudo` | Ejecutar como root | `sudo apt update` |
| `adduser` | Crear usuario | `sudo adduser paredes` |
| `deluser` | Borrar usuario | `sudo deluser --remove-home kali` |
| `usermod` | Modificar usuario | `sudo usermod -aG sudo paredes` |
| `passwd` | Cambiar contraseña | `passwd paredes` |
| `cat /etc/passwd` | Ver todos los usuarios | `cat /etc/passwd` |
| `cat /etc/group` | Ver todos los grupos | `cat /etc/group` |
| `cat /etc/shadow` | Ver hashes de contraseñas (root) | `sudo cat /etc/shadow` |

```bash
chmod 755 script.sh
chmod 600 clave-privada.pem
chown paredes:paredes archivo.txt
chown -R paredes carpeta/
sudo adduser paredes
sudo usermod -aG sudo paredes
id paredes
su - paredes
```

---

## 4 — Procesos y servicios

| Comando | Para qué sirve | Ejemplo |
|---|---|---|
| `ps aux` | Ver todos los procesos | `ps aux` |
| `ps aux | grep nginx` | Buscar proceso específico | `ps aux \| grep ssh` |
| `top` | Monitor de procesos en tiempo real | `top` |
| `htop` | Monitor mejorado (más visual) | `htop` |
| `kill` | Matar proceso por PID | `kill 1234` |
| `kill -9` | Forzar cierre de proceso | `kill -9 1234` |
| `killall` | Matar proceso por nombre | `killall firefox` |
| `systemctl start` | Iniciar servicio | `sudo systemctl start ssh` |
| `systemctl stop` | Detener servicio | `sudo systemctl stop apache2` |
| `systemctl status` | Ver estado de servicio | `systemctl status ssh` |
| `systemctl enable` | Activar servicio al inicio | `sudo systemctl enable ssh` |
| `jobs` | Ver procesos en segundo plano | `jobs` |
| `bg` | Enviar proceso al fondo | `bg %1` |
| `fg` | Traer proceso al frente | `fg %1` |

```bash
ps aux | grep ssh
kill -9 1234
sudo systemctl start ssh
sudo systemctl status ssh
sudo systemctl enable ssh
htop
```

---

## 5 — Red y conectividad

| Comando | Para qué sirve | Ejemplo |
|---|---|---|
| `ip a` | Ver interfaces de red e IPs | `ip a` |
| `ip r` | Ver tabla de rutas | `ip r` |
| `ping` | Verificar conectividad | `ping google.com` |
| `traceroute` | Ver ruta de paquetes | `traceroute google.com` |
| `netstat -tulpn` | Ver puertos abiertos y servicios | `netstat -tulpn` |
| `ss -tulpn` | Ver puertos abiertos (moderno) | `ss -tulpn` |
| `curl` | Hacer peticiones HTTP | `curl https://ejemplo.com` |
| `wget` | Descargar archivos | `wget https://ejemplo.com/archivo.zip` |
| `ssh` | Conectarse a servidor remoto | `ssh paredes@192.168.1.10` |
| `scp` | Copiar archivos por SSH | `scp archivo.txt paredes@192.168.1.10:/home/paredes` |
| `nc` (netcat) | Conexiones TCP/UDP, escuchar puertos | `nc -lvnp 4444` |
| `whois` | Info de dominio | `whois google.com` |
| `dig` | Consultas DNS | `dig google.com` |
| `nslookup` | Resolver nombres DNS | `nslookup google.com` |
| `arp -a` | Ver tabla ARP (IPs y MACs) | `arp -a` |

```bash
ip a
ping google.com
ss -tulpn
ssh paredes@192.168.1.10
nc -lvnp 4444
dig google.com
wget https://ejemplo.com/archivo.zip
curl https://ejemplo.com
```

---

## 6 — Búsqueda y filtrado

| Comando | Para qué sirve | Ejemplo |
|---|---|---|
| `grep` | Buscar texto en archivos | `grep "root" /etc/passwd` |
| `grep -r` | Buscar recursivamente | `grep -r "password" /var/www/` |
| `grep -i` | Buscar sin distinguir mayúsculas | `grep -i "error" /var/log/syslog` |
| `grep -v` | Excluir líneas que coincidan | `grep -v "^#" config.txt` |
| `awk` | Procesar texto por columnas | `awk -F: '{print $1}' /etc/passwd` |
| `sed` | Reemplazar texto | `sed 's/viejo/nuevo/g' archivo.txt` |
| `cut` | Extraer columnas | `cut -d: -f1 /etc/passwd` |
| `sort` | Ordenar líneas | `sort archivo.txt` |
| `uniq` | Eliminar duplicados | `sort archivo.txt \| uniq` |
| `wc -l` | Contar líneas | `wc -l /etc/passwd` |
| `xargs` | Pasar resultados como argumentos | `find . -name "*.txt" \| xargs grep "error"` |

```bash
grep "root" /etc/passwd
grep -r "password" /var/www/
grep -i "error" /var/log/syslog
awk -F: '{print $1}' /etc/passwd
cut -d: -f1 /etc/passwd
sort archivo.txt | uniq
find . -name "*.txt" | xargs grep "error"
```

---

## 7 — Compresión y archivos

| Comando | Para qué sirve | Ejemplo |
|---|---|---|
| `tar -czf` | Comprimir carpeta en .tar.gz | `tar -czf backup.tar.gz carpeta/` |
| `tar -xzf` | Descomprimir .tar.gz | `tar -xzf backup.tar.gz` |
| `zip` | Comprimir en .zip | `zip -r archivo.zip carpeta/` |
| `unzip` | Descomprimir .zip | `unzip archivo.zip` |
| `gzip` | Comprimir archivo | `gzip archivo.txt` |
| `gunzip` | Descomprimir .gz | `gunzip archivo.txt.gz` |

```bash
tar -czf backup.tar.gz carpeta/
tar -xzf backup.tar.gz
zip -r archivo.zip carpeta/
unzip archivo.zip
```

---

## 8 — Hashing y criptografía

| Comando | Para qué sirve | Ejemplo |
|---|---|---|
| `md5sum` | Generar hash MD5 | `md5sum archivo.txt` |
| `sha256sum` | Generar hash SHA256 | `sha256sum archivo.txt` |
| `sha1sum` | Generar hash SHA1 | `sha1sum archivo.txt` |
| `openssl enc` | Cifrar archivo | `openssl enc -aes-256-cbc -in archivo.txt -out cifrado.enc` |
| `openssl dec` | Descifrar archivo | `openssl enc -d -aes-256-cbc -in cifrado.enc -out archivo.txt` |
| `openssl genrsa` | Generar clave RSA privada | `openssl genrsa -out clave.pem 2048` |
| `gpg` | Cifrar/firmar con GPG | `gpg -c archivo.txt` |
| `base64` | Codificar en base64 | `echo "hola" \| base64` |
| `base64 -d` | Decodificar base64 | `echo "aG9sYQ==" \| base64 -d` |

```bash
sha256sum archivo.txt
md5sum archivo.txt
openssl enc -aes-256-cbc -in archivo.txt -out cifrado.enc
openssl enc -d -aes-256-cbc -in cifrado.enc -out archivo.txt
openssl genrsa -out clave.pem 2048
echo "hola" | base64
echo "aG9sYQ==" | base64 -d
```

---

## 9 — Logs y auditoría

| Comando | Para qué sirve | Ejemplo |
|---|---|---|
| `tail -f /var/log/syslog` | Ver logs del sistema en tiempo real | `tail -f /var/log/syslog` |
| `tail -f /var/log/auth.log` | Ver intentos de login en tiempo real | `tail -f /var/log/auth.log` |
| `journalctl` | Ver logs del sistema (systemd) | `journalctl -xe` |
| `journalctl -u ssh` | Ver logs de un servicio específico | `journalctl -u ssh` |
| `last` | Ver últimos logins | `last` |
| `lastlog` | Ver último login de cada usuario | `lastlog` |
| `who` | Ver usuarios conectados ahora | `who` |
| `w` | Ver usuarios conectados con actividad | `w` |
| `history` | Ver historial de comandos | `history` |
| `ausearch` | Buscar en logs de auditoría | `ausearch -m LOGIN` |

```bash
tail -f /var/log/syslog
tail -f /var/log/auth.log
journalctl -xe
journalctl -u ssh
last
who
history
```

---

## 10 — Herramientas de seguridad (Kali)

| Comando | Para qué sirve | Ejemplo |
|---|---|---|
| `nmap` | Escanear puertos y servicios | `nmap -sV 192.168.1.1` |
| `nmap -A` | Escaneo agresivo con OS y versiones | `nmap -A 192.168.1.0/24` |
| `nikto` | Escanear vulnerabilidades web | `nikto -h http://192.168.1.1` |
| `hydra` | Fuerza bruta de contraseñas | `hydra -l admin -P passwords.txt ssh://192.168.1.1` |
| `john` | Crackear hashes (John the Ripper) | `john --wordlist=rockyou.txt hashes.txt` |
| `hashcat` | Crackear hashes (GPU) | `hashcat -m 0 hash.txt rockyou.txt` |
| `gobuster` | Fuerza bruta de directorios web | `gobuster dir -u http://192.168.1.1 -w wordlist.txt` |
| `sqlmap` | Detectar y explotar SQL injection | `sqlmap -u "http://ejemplo.com?id=1"` |
| `metasploit` | Framework de explotación | `msfconsole` |
| `burpsuite` | Proxy para análisis de tráfico web | `burpsuite` |
| `wireshark` | Captura y análisis de paquetes | `wireshark` |
| `tcpdump` | Captura de paquetes en terminal | `tcpdump -i eth0 -w captura.pcap` |
| `aircrack-ng` | Auditoría de redes WiFi | `aircrack-ng captura.cap` |
| `gitleaks` | Detectar secretos en repositorios | `gitleaks detect --source .` |
| `trivy` | Escanear vulnerabilidades en contenedores | `trivy image nginx` |

```bash
nmap -sV 192.168.1.1
nmap -A 192.168.1.0/24
nikto -h http://192.168.1.1
hydra -l admin -P passwords.txt ssh://192.168.1.1
john --wordlist=rockyou.txt hashes.txt
gobuster dir -u http://192.168.1.1 -w wordlist.txt
tcpdump -i eth0 -w captura.pcap
gitleaks detect --source .
trivy image nginx
```

---

## 11 — Variables de entorno y sistema

| Comando | Para qué sirve | Ejemplo |
|---|---|---|
| `env` | Ver todas las variables de entorno | `env` |
| `echo $PATH` | Ver el PATH del sistema | `echo $PATH` |
| `export` | Crear variable de entorno | `export MI_VAR="valor"` |
| `uname -a` | Ver info del sistema operativo | `uname -a` |
| `hostname` | Ver nombre del equipo | `hostname` |
| `uptime` | Ver tiempo encendido y carga | `uptime` |
| `df -h` | Ver espacio en disco | `df -h` |
| `du -sh` | Ver tamaño de carpeta | `du -sh /home/paredes` |
| `free -h` | Ver memoria RAM disponible | `free -h` |
| `lscpu` | Ver info del procesador | `lscpu` |

```bash
env
echo $PATH
export MI_VAR="valor"
uname -a
hostname
df -h
du -sh /home/paredes
free -h
lscpu
```

---

## 12 — Pipes y redirección (muy usados en seguridad)

| Símbolo | Para qué sirve | Ejemplo |
|---|---|---|
| `\|` | Pasar salida de un comando al siguiente | `ps aux \| grep ssh` |
| `>` | Guardar salida en archivo (sobreescribe) | `nmap 192.168.1.1 > resultado.txt` |
| `>>` | Agregar salida al final de archivo | `echo "dato" >> log.txt` |
| `<` | Usar archivo como entrada | `john < hashes.txt` |
| `2>` | Redirigir errores | `comando 2> errores.txt` |
| `2>&1` | Redirigir errores a la misma salida | `comando > todo.txt 2>&1` |
| `&&` | Ejecutar segundo comando si el primero fue exitoso | `apt update && apt upgrade` |
| `;` | Ejecutar comandos en secuencia | `cd /tmp; ls; pwd` |

```bash
ps aux | grep ssh
nmap 192.168.1.1 > resultado.txt
echo "dato" >> log.txt
apt update && apt upgrade
cd /tmp; ls; pwd
comando > todo.txt 2>&1
```

---

*Documento creado el 2026-08-25 — referencia rápida para el plan HTB + Kali Linux.*
