# 08 - Procesos y administración de tareas

## Objetivo

Aprender a consultar, supervisar y administrar procesos en Linux utilizando herramientas de Bash y comandos del sistema.

Las prácticas se realizaron en un entorno AlmaLinux 9.9, utilizando una máquina virtual administrada con Vagrant y VirtualBox.

## Contenidos trabajados

### 1. Identificación y consulta de procesos

Comandos utilizados:

- `ps`: consultar procesos.
- `ps aux`: mostrar procesos del sistema.
- `pgrep`: buscar procesos por nombre.
- `ps -p`: consultar un proceso específico.
- `top`: monitorear procesos y recursos en tiempo real.

Se trabajó con los siguientes identificadores:

- **PID:** identificador del proceso en el sistema.
- **PPID:** identificador del proceso padre.
- **Job ID:** identificador del trabajo dentro de la shell actual.

### 2. Monitoreo de recursos

Comandos utilizados:

- `top`: supervisar procesos, CPU y memoria.
- `free -h`: consultar el uso de memoria RAM y swap.
- `uptime`: consultar el tiempo de actividad y la carga promedio del sistema.

### 3. Estados de los procesos

Se identificaron y observaron diferentes estados:

| Estado | Descripción |
|---|---|
| R | Running: ejecutándose o listo para ejecutarse. |
| S | Sleeping: en espera interrumpible. |
| T | Stopped: proceso detenido. |
| Z | Zombie: proceso finalizado que aún conserva una entrada en la tabla de procesos. |

### 4. Administración mediante señales

Se practicaron las siguientes señales:

| Señal | Función |
|---|---|
| SIGTERM | Solicita la terminación de un proceso. |
| SIGSTOP | Detiene inmediatamente un proceso. |
| SIGCONT | Reanuda un proceso detenido. |
| SIGINT | Interrumpe un proceso, habitualmente mediante Ctrl + C. |

Ejemplos:

```bash
kill -SIGTERM PID
kill -SIGSTOP PID
kill -SIGCONT PID
```

### 5. Control de trabajos en Bash

Comandos y combinaciones utilizados:

| Comando / combinación | Función |
|---|---|
| `jobs` | Lista los trabajos de la shell. |
| `bg` | Reanuda un trabajo en segundo plano. |
| `fg` | Lleva un trabajo al primer plano. |
| Ctrl + Z | Suspende el trabajo en primer plano. |
| Ctrl + C | Envía SIGINT al trabajo en primer plano. |
| `&` | Ejecuta un comando en segundo plano. |

También se practicó la variable especial `$!`, que permite obtener el PID del último proceso ejecutado en segundo plano.

### 6. Administración de prioridades

Se trabajó con los comandos `nice` y `renice`.

**nice:** permite establecer el valor nice al iniciar un proceso.

```bash
nice -n 10 sleep 600 &
```

**renice:** permite modificar el valor nice de un proceso existente.

```bash
renice 15 -p PID
```

El rango de valores nice va de -20 a 19:

- Un valor menor representa una prioridad relativa mayor.
- Un valor mayor representa una prioridad relativa menor.

## Reto práctico integrado

Se realizó un ejercicio que combinó los conceptos aprendidos:

1. Crear un proceso en segundo plano con `nice -n 5`.
2. Identificar su PID mediante `pgrep`.
3. Consultar su prioridad con `ps`.
4. Modificar su valor nice a 12 mediante `renice`.
5. Suspenderlo con `SIGSTOP`.
6. Verificar el estado `T`.
7. Reanudarlo con `SIGCONT`.
8. Verificar el estado `S`.
9. Finalizarlo con `SIGTERM`.
10. Confirmar que el proceso y el trabajo ya no estaban activos.

**Resultado:** reto completado correctamente.

## Conclusión

Esta práctica permitió comprender cómo Linux administra los procesos y cómo un administrador puede supervisar su actividad, consultar el consumo de recursos, controlar tareas en segundo plano, enviar señales y modificar prioridades de ejecución.

Estos conocimientos son fundamentales para la administración de sistemas Linux y la resolución de problemas relacionados con procesos y recursos.

Procesos ps- pgrep
<br> <img width="1912" height="110" alt="01-procesos-ps-pgrep" src="https://github.com/user-attachments/assets/12b4ca6e-6da5-42f0-89d2-1bad75d5a600" /> <br>

Monitoreo-top
<br> <img width="1890" height="741" alt="02-monitoreo-top" src="https://github.com/user-attachments/assets/e8e3c7d1-4188-4cab-9636-1b885cb2f1f9" /> <br>

Memoria-uptime
<br> <img width="1912" height="137" alt="03-memoria-uptime" src="https://github.com/user-attachments/assets/fb5ad697-1045-4702-beae-9636f6a4d0d6" /> <br>

Señales-procesos
<br> <img width="1902" height="370" alt="04-señales-procesos" src="https://github.com/user-attachments/assets/8ad43fce-6d02-49a5-a891-0bfc62e60287" /> <br>

Control-trabajos
<br> <img width="1892" height="225" alt="05-control-trabajos" src="https://github.com/user-attachments/assets/43ee0d61-518e-4266-80c6-cccc57d2ab6f" /> <br>

Prioridades-reto
<br> <img width="1896" height="160" alt="06-prioridades-reto" src="https://github.com/user-attachments/assets/2774bd8b-e4fd-4c34-aabf-484800ee76ae" /> <br>





