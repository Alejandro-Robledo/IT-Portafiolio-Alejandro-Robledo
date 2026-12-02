# 06 - Gestión de paquetes en Linux

## Objetivo

Aprender a administrar paquetes en AlmaLinux 9 mediante DNF y RPM, comprendiendo cómo buscar, consultar, instalar, verificar y eliminar software, además de revisar el historial de transacciones.

## Entorno de práctica

- **Sistema operativo:** AlmaLinux 9.9
- **Máquina virtual:** RHCSA-server-lab-new
- **Virtualización:** VirtualBox
- **Administración del entorno:** Vagrant

## Herramientas utilizadas

- `dnf`: administrador de paquetes de alto nivel.
- `rpm`: herramienta para consultar y verificar paquetes RPM.
- `systemctl`: se utilizará en el siguiente bloque para administrar servicios.

## Actividades realizadas

### 1. Consulta de repositorios y paquetes

Se revisaron los repositorios habilitados y se consultó información sobre paquetes disponibles e instalados.

```bash
dnf repolist
dnf search nginx
dnf info nginx
dnf list installed
dnf list nginx
```

Se comprobó que un paquete puede estar disponible en un repositorio sin estar instalado en el sistema.

### 2. Instalación de Nginx

Se instaló el servidor web Nginx mediante DNF.

```bash
sudo dnf install nginx
```

La transacción finalizó correctamente e instaló los siguientes paquetes:

- nginx
- nginx-core
- nginx-filesystem
- almalinux-logos-httpd

### 3. Verificación e inspección del paquete

Se utilizaron comandos RPM para consultar el estado, los metadatos y los archivos asociados al paquete.

```bash
rpm -q nginx
rpm -qi nginx
rpm -ql nginx
rpm -V nginx
```

La consulta confirmó la instalación de Nginx. La verificación `rpm -V nginx` no mostró diferencias en los archivos comprobados.

### 4. Historial de transacciones

Se consultó el historial de DNF para identificar las operaciones realizadas.

```bash
dnf history
dnf history info 3
```

Se identificó la transacción de instalación y se revisaron sus detalles.

### 5. Eliminación controlada

Se eliminó Nginx mediante DNF, revisando previamente los paquetes que serían retirados.

```bash
sudo dnf remove nginx
```

DNF eliminó el paquete principal y tres dependencias que quedaron sin uso.

La operación se verificó con:

```bash
rpm -q nginx
dnf history
```

El resultado confirmó que Nginx ya no estaba instalado y que la transacción de eliminación quedó registrada en el historial.

### 6. Diferencia entre paquete disponible e instalado

Se consultó el paquete `httpd` como ejemplo de software disponible en los repositorios.

```bash
dnf info httpd
rpm -q httpd
```

DNF mostró el estado `Available Packages`, mientras que RPM confirmó que el paquete no estaba instalado.

## Conocimientos adquiridos

- Consultar repositorios habilitados.
- Buscar paquetes por nombre.
- Diferenciar paquetes disponibles de paquetes instalados.
- Instalar y eliminar software mediante DNF.
- Consultar información y archivos de un paquete con RPM.
- Verificar archivos administrados por RPM.
- Revisar el historial de transacciones.
- Interpretar las dependencias que DNF propone eliminar.

## Resultado

Se completó una práctica de administración de paquetes en AlmaLinux 9, utilizando Nginx como caso práctico para recorrer el ciclo de consulta, instalación, inspección y eliminación.

Esta práctica forma parte del laboratorio personal de preparación para RHCSA y del portafolio de administración Linux.

## Evidencias

Las capturas de pantalla de la práctica se incorporarán en la carpeta `evidencias/`, mostrando comandos ejecutados y resultados reales del laboratorio.
