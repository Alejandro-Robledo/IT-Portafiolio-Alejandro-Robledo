# 07 - Administración de servicios con systemd

## Objetivo

Aprender a administrar servicios en AlmaLinux 9 mediante systemd, utilizando Nginx como caso práctico para comprender cómo consultar, iniciar, detener y habilitar servicios, además de revisar sus registros y comprobar su funcionamiento.

## Entorno de práctica

- **Sistema operativo:** AlmaLinux 9.9
- **Máquina virtual:** RHCSA-server-lab-new
- **Virtualización:** VirtualBox
- **Administración del entorno:** Vagrant
- **Servicio utilizado:** Nginx 1.20.1

## Herramientas y comandos utilizados

- `systemctl`: administrar y consultar servicios.
- `journalctl`: consultar registros del sistema y de servicios.
- `curl`: realizar peticiones HTTP para comprobar la respuesta del servidor.

## Actividades realizadas

### 1. Consultar el estado de un servicio

Se utilizó `systemctl status` para consultar el estado de Nginx.

```bash
systemctl status nginx
```

Se identificaron los siguientes estados:

- `active (running)`: el servicio está ejecutándose.
- `inactive (dead)`: el servicio está detenido.
- `enabled`: configurado para iniciarse automáticamente durante el arranque.
- `disabled`: no está configurado para iniciarse automáticamente.

También se consultaron los estados mediante:

```bash
systemctl is-active nginx
systemctl is-enabled nginx
```

### 2. Iniciar y detener servicios

Se practicó el inicio y la detención de Nginx:

```bash
sudo systemctl start nginx
sudo systemctl stop nginx
```

Se verificó que `start` inicia el servicio en el momento, mientras que `stop` lo detiene sin modificar su configuración de inicio automático.

### 3. Habilitar el inicio automático

Se configuró Nginx para que se inicie automáticamente durante el arranque del sistema:

```bash
sudo systemctl enable nginx
```

Se comprobó la configuración con:

```bash
systemctl is-enabled nginx
```

El resultado obtenido fue:

```text
enabled
```

También se observó la creación del enlace simbólico en:

```text
/etc/systemd/system/multi-user.target.wants/nginx.service
```

### 4. Diferenciar estado activo y habilitación

Se realizó una prueba deteniendo Nginx después de haberlo habilitado.

Los resultados fueron:

```text
systemctl is-active nginx
inactive

systemctl is-enabled nginx
enabled
```

Esto permitió comprobar que el estado actual del servicio y su configuración de inicio automático son independientes.

Un servicio puede estar detenido y continuar habilitado para iniciarse durante el próximo arranque del sistema.

### 5. Consultar registros con journalctl

Se consultaron los registros específicos de Nginx:

```bash
sudo journalctl -u nginx
sudo journalctl -u nginx -n 10
sudo journalctl -u nginx -b
```

Se identificaron mensajes relacionados con:

- Inicio del servicio.
- Validación de la configuración de Nginx.
- Confirmación de inicio exitoso.
- Detención del servicio.
- Desactivación correcta.

Los registros permitieron comprobar las operaciones realizadas y observar los eventos generados por systemd.

### 6. Comprobar el funcionamiento mediante HTTP

Se inició Nginx y se realizó una petición HTTP local:

```bash
sudo systemctl start nginx
curl -I http://localhost
```

La respuesta obtenida fue:

```text
HTTP/1.1 200 OK
Server: nginx/1.20.1
Content-Type: text/html
```

El código `200 OK` confirmó que el servidor web respondió correctamente a la petición.

### 7. Prueba integrada

Se realizó una secuencia de detención, comprobación y nuevo inicio del servicio.

Se verificaron los estados con:

```bash
sudo systemctl stop nginx
systemctl is-active nginx
systemctl is-enabled nginx

sudo systemctl start nginx
systemctl is-active nginx
curl -I http://localhost
```

Finalmente, se consultaron los últimos registros:

```bash
sudo journalctl -u nginx -n 8
```

La prueba confirmó que Nginx podía detenerse y volver a iniciarse correctamente, manteniendo su configuración de inicio automático.

## Errores encontrados y resolución

Durante la práctica aparecieron algunos errores de escritura y sintaxis:

| Comando incorrecto | Comando correcto |
|---|---|
| `system ctl status nginx` | `systemctl status nginx` |
| `systemctl is-enable nginx` | `systemctl is-enabled nginx` |
| `systemctl enabled nginx` | `systemctl enable nginx` para habilitarlo |
| `journalctl -u gninx` | `journalctl -u nginx` |

Estos errores permitieron reforzar la sintaxis de los comandos y distinguir entre consultar un estado y modificar la configuración de un servicio.

## Conocimientos adquiridos

- Consultar el estado de servicios administrados por systemd.
- Iniciar y detener servicios.
- Habilitar y deshabilitar el inicio automático.
- Diferenciar entre `active` e `enabled`.
- Consultar registros de servicios con journalctl.
- Interpretar mensajes de inicio, detención y validación.
- Comprobar la disponibilidad de un servidor web mediante curl.
- Realizar verificaciones prácticas después de administrar un servicio.

## Resultado

Se completó una práctica de administración de servicios en AlmaLinux 9 utilizando systemd y Nginx.

Se verificó el ciclo de inicio y detención del servicio, su configuración de inicio automático, sus registros y su respuesta HTTP local.

Esta práctica forma parte del laboratorio personal de preparación para RHCSA y del portafolio de administración Linux.

## Evidencias

Las capturas de pantalla de los comandos y resultados se encuentran en la carpeta `evidencias/` de esta unidad.
