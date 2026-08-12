# Master of Files — TP Sistemas Operativos (2C 2025)

Trabajo práctico grupal de la materia **Sistemas Operativos** (UTN FRBA), que consiste en la implementación de un **sistema de archivos distribuido**, donde múltiples procesos colaboran para planificar la ejecución de queries, administrar memoria virtual y persistir datos en disco con deduplicación de bloques.

## Arquitectura del sistema

El sistema está compuesto por 4 módulos independientes, capaces de ejecutarse en distintas máquinas:

```
Query Control(s)  →  Master  ←  Worker(s)  →  Storage
```

- **Query Control**: envía una query (archivo con instrucciones sobre archivos del FS) al sistema.
- **Master**: planifica y distribuye las queries entre los Workers disponibles.
- **Worker**: interpreta y ejecuta las instrucciones de cada query, con su propia memoria interna paginada.
- **Storage**: sistema de archivos persistente sobre el que operan los Workers, con deduplicación de bloques por hash (MD5).

## Mi rol: Módulo Master

Implementé el **módulo Master**, responsable de:

- **Recibir conexiones** de múltiples procesos Query Control y Workers en simultáneo, manteniéndolas activas durante toda la ejecución de cada query.
- **Planificar las queries** entrantes bajo un esquema de estados (READY → EXEC → EXIT), asignándoles un ID único autoincremental.
- **Implementar dos algoritmos de planificación** configurables:
  - **FIFO**: asignación por orden de llegada.
  - **Prioridades con desalojo y aging**: las queries de mayor prioridad pueden desalojar a otras en ejecución; las que llevan mucho tiempo esperando incrementan su prioridad automáticamente para evitar starvation.
- **Gestionar el desalojo de queries**: al desalojar una query de un Worker, recibir su Program Counter (PC) para poder reanudarla correctamente más adelante.
- **Manejar conexión/desconexión dinámica** de Workers y Query Control en tiempo de ejecución, replanificando o cancelando queries según corresponda.
- **Reenviar mensajes** de lectura desde los Workers hacia el Query Control correspondiente.

### Aspectos técnicos destacados

- **Concurrencia y multihilo**: manejo de múltiples hilos para atender conexiones simultáneas de Query Controls y Workers sin bloquear el proceso principal.
- **Sincronización**: uso de mecanismos de exclusión mutua para proteger estructuras compartidas (cola de queries, estado de los Workers) ante el acceso concurrente de múltiples hilos.
- **Comunicación entre procesos**: diseño de un **protocolo propio sobre sockets TCP**, con handshake inicial entre módulos y un esquema de mensajes tipados (op-code) para identificar el tipo de información enviada — por ejemplo, `WORKER_READ_RESULT` (lectura realizada por un Worker), `WORKER_DESALOJO` (desalojo de una query) o `QUERY_RESPONSE_END` (finalización exitosa de una query). Esto permite que cada módulo interprete correctamente los mensajes recibidos según su tipo.
- **Planificación de procesos**: implementación práctica de conceptos de scheduling (FIFO, prioridades, aging, desalojo) vistos en la teoría de la materia.
- **Logging estructurado**: registro de eventos mínimos y obligatorios (conexiones, desconexiones, cambios de prioridad, desalojos, envío/finalización de queries) mediante la biblioteca provista por la cátedra.

## Tecnologías

- **Lenguaje:** C
- **Entorno:** Linux
- **Comunicación:** Sockets TCP
- **Biblioteca:** so-commons-library (provista por la cátedra, para logs, configuración y estructuras de datos)

## Equipo

Trabajo grupal (5 integrantes) desarrollado para la cátedra de Sistemas Operativos, UTN FRBA — 2° cuatrimestre 2025.
## Dependencias

Para poder compilar y ejecutar el proyecto, es necesario tener instalada la
biblioteca [so-commons-library] de la cátedra:

```bash
git clone https://github.com/sisoputnfrba/so-commons-library
cd so-commons-library
make debug
make install
```

## Compilación y ejecución

Cada módulo del proyecto se compila de forma independiente a través de un
archivo `makefile`. Para compilar un módulo, es necesario ejecutar el comando
`make` desde la carpeta correspondiente.

El ejecutable resultante de la compilación se guardará en la carpeta `bin` del
módulo. Ejemplo:

```sh
cd kernel
make
./bin/kernel
```

## Importar desde Visual Studio Code

Para importar el workspace, debemos abrir el archivo `tp.code-workspace` desde
la interfaz o ejecutando el siguiente comando desde la carpeta raíz del
repositorio:

```bash
code tp.code-workspace
```

