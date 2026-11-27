# Práctica 1: Métodos de recuperación de una base de datos en MariaDB

**Alumno**:Franco Molina Javier
**Profesor**:Diego Alberto Bollas Paredes
**Materia:** Administración de bases de datos  
**Práctica:** Respaldo y recuperación de una base de datos  
**Semestre**:5 Semestre
**Carrera**:ING. Sistemas Computacionales

---

# 1. Introducción

La recuperación de bases de datos es un procedimiento importante dentro de la administración de sistemas de información, ya que permite restaurar los datos cuando ocurre algún problema, como la eliminación accidental de una base de datos o la pérdida de información.

En esta práctica se trabajó con MariaDB para realizar respaldos y posteriormente simular un error que provocara la eliminación de los datos. Se utilizaron dos métodos de recuperación: primero, mediante un respaldo lógico con `mariadb-dump`, y después mediante el registro binario o *binlog*, que permite recuperar los cambios realizados después de generar un respaldo.

El propósito fue comprobar cómo se pueden recuperar los datos y comprender la importancia de contar con diferentes mecanismos de respaldo.

# 2. Desarrollo de la práctica

## Parte A. Respaldo y restauración de una base de datos

### Paso 1. Crear la base de datos y sus registros

Primero se ingresó al cliente de MariaDB desde la terminal utilizando el usuario administrador.

Se creó una base de datos llamada `tienda` y dentro de ella una tabla llamada `clientes`, con tres campos: identificador, nombre y correo electrónico.

```sql
CREATE DATABASE tienda;
USE tienda;

CREATE TABLE clientes (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100),
    email VARCHAR(100)
);

INSERT INTO clientes (nombre, email) VALUES
('Ana Torres', 'ana@correo.com'),
('Luis Perez', 'luis@correo.com'),
('Maria Gomez', 'maria@correo.com'),
('Carlos Ruiz', 'carlos@correo.com'),
('Sofia Diaz', 'sofia@correo.com');

SELECT COUNT(*) FROM clientes;
```

**Resultado obtenido:**

Se creó correctamente la tabla y se insertaron cinco registros de clientes. Al ejecutar la consulta `SELECT COUNT(*)`, se obtuvo un total de 5 registros.

### Paso 2. Crear el respaldo

Después se salió del cliente de MariaDB y se utilizó la herramienta `mariadb-dump` para generar un respaldo lógico de la base de datos.

```bash
mariadb-dump -u root -p --databases tienda > tienda_backup.sql
```

Para comprobar que el archivo se había creado correctamente, se utilizó:

```bash
ls -lh tienda_backup.sql
```

**Resultado obtenido:**

Se generó correctamente el archivo `tienda_backup.sql`, con un tamaño aproximado de 2.5 KB.

Este archivo contiene las instrucciones SQL necesarias para reconstruir la estructura y los datos de la base de datos.

### Paso 3. Simular la eliminación de la base de datos

Para comprobar que el respaldo funcionaba, se simuló un error mediante la eliminación completa de la base de datos.

```sql
DROP DATABASE tienda;
SHOW DATABASES;
```

**Resultado obtenido:**

MariaDB confirmó que la consulta se ejecutó correctamente. Al consultar las bases de datos disponibles, `tienda` ya no aparecía en la lista.

Con esto se simuló una pérdida de información.

### Paso 4. Restaurar el respaldo

Para recuperar la base de datos se utilizó nuevamente el archivo generado anteriormente.

```bash
mariadb -u root -p < tienda_backup.sql
```

El comando ejecutó las instrucciones SQL almacenadas en el respaldo, reconstruyendo la base de datos y su contenido.

### Paso 5. Verificar la recuperación

Finalmente, se consultaron los registros recuperados:

```bash
mariadb -u root -p -e "SELECT * FROM tienda.clientes;"
```

**Resultado obtenido:**

Se recuperaron correctamente los cinco clientes originales:

- Ana Torres
- Luis Perez
- Maria Gomez
- Carlos Ruiz
- Sofia Diaz

La Parte A se completó satisfactoriamente, demostrando que es posible recuperar una base de datos utilizando un respaldo lógico.

---

## Parte B. Recuperación de datos posteriores al respaldo mediante el binlog

En esta segunda parte se utilizó el registro binario de MariaDB para recuperar también los cambios realizados después de generar el respaldo.

A diferencia de la primera parte, este procedimiento permite recuperar información hasta un momento determinado, evitando aplicar una operación que haya provocado la pérdida de datos.

### Paso 1. Activar el registro binario (binlog)

Primero se modificó el archivo de configuración de MariaDB:

```bash
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
```

Se agregaron los siguientes parámetros:

```ini
[mariadbd]
log_bin = /var/lib/mysql/mariadb-bin
server_id = 1
```

Después se reinició el servicio:

```bash
sudo systemctl restart mariadb
```

Para comprobar que el registro binario estuviera habilitado se ejecutó:

```bash
mariadb -u root -p -e "SHOW VARIABLES LIKE 'log_bin';"
```

**Resultado obtenido:**

La variable `log_bin` mostró el valor `ON`, confirmando que el registro binario se encontraba activado correctamente.

### Paso 2. Crear un respaldo con la posición del binlog

Se generó un nuevo respaldo utilizando las opciones `--flush-logs` y `--master-data=2`.

```bash
mariadb-dump -u root -p --databases tienda --flush-logs --master-data=2 > tienda_pitr.sql
```

Posteriormente, se buscó la posición del registro binario guardada dentro del archivo:

```bash
grep "CHANGE MASTER" tienda_pitr.sql
```

**Resultado obtenido:**

Se obtuvo la siguiente información:

```sql
-- CHANGE MASTER TO MASTER_LOG_FILE='mariadb-bin.000027', MASTER_LOG_POS=389;
```

Esto indica que el respaldo quedó asociado al archivo `mariadb-bin.000027`, comenzando desde la posición 389 para aplicar los cambios posteriores.

### Paso 3. Insertar nuevos registros

Se ingresó nuevamente a MariaDB y se agregaron dos clientes nuevos a la tabla.

```sql
USE tienda;

INSERT INTO clientes (nombre, email) VALUES
('Pedro Nunez', 'pedro@correo.com'),
('Laura Vega', 'laura@correo.com');

SELECT COUNT(*) FROM clientes;
```

**Resultado obtenido:**

La consulta mostró un total de 7 registros, correspondientes a los cinco clientes originales y los dos nuevos.

Después se esperaron aproximadamente cinco segundos y se consultó la hora del servidor:

```sql
SELECT NOW();
```

**Hora obtenida:**

```text
2026-11-26 23:04:53
```

Esta hora se utilizó como referencia para realizar la recuperación hasta antes de la eliminación accidental.

### Paso 4. Simular el error

Para simular la pérdida de información se ejecutó una instrucción que eliminó todos los registros de la tabla.

```sql
DELETE FROM clientes;

SELECT COUNT(*) FROM clientes;
```

**Resultado obtenido:**

MariaDB confirmó que se eliminaron siete registros. Al consultar nuevamente la cantidad de clientes, el resultado fue 0.

Con esto se simuló la eliminación accidental de los datos.

### Paso 5. Restaurar el respaldo

Se restauró el respaldo generado anteriormente:

```bash
mariadb -u root -p < tienda_pitr.sql
```

En este momento se recuperaron los cinco clientes originales, pero todavía faltaban Pedro Nunez y Laura Vega, porque fueron agregados después de generar el respaldo.

### Paso 6. Aplicar el registro binario hasta antes del error

Para recuperar los registros posteriores al respaldo sin repetir la instrucción `DELETE`, se utilizó `mariadb-binlog`.

```bash
sudo mariadb-binlog --start-position=389 --stop-datetime="2026-11-26 23:04:53" /var/lib/mysql/mariadb-bin.000027 | mariadb -u root -p
```

El comando permitió reproducir los cambios registrados después del respaldo, utilizando como límite la hora anotada anteriormente.

De esta manera se recuperaron las operaciones de inserción de los dos clientes nuevos, sin aplicar la eliminación accidental.

### Paso 7. Verificar la recuperación

Finalmente, se consultó nuevamente la tabla:

```bash
mariadb -u root -p -e "SELECT * FROM tienda.clientes;"
```

**Resultado obtenido:**

Se recuperaron correctamente los siete registros:

| ID | Nombre | Correo |
|---|---|---|
| 1 | Ana Torres | ana@correo.com |
| 2 | Luis Perez | luis@correo.com |
| 3 | Maria Gomez | maria@correo.com |
| 4 | Carlos Ruiz | carlos@correo.com |
| 5 | Sofia Diaz | sofia@correo.com |
| 6 | Pedro Nunez | pedro@correo.com |
| 7 | Laura Vega | laura@correo.com |

La Parte B se completó satisfactoriamente, recuperando tanto los registros originales como los dos registros agregados después del respaldo, evitando la operación que provocó la eliminación de los datos.

---

# 3. Preguntas y respuestas

## Responde las siguientes preguntas

**1. ¿Qué datos se habrían perdido si solo hubieras usado el respaldo de la Parte A?**

Se habrían perdido los dos registros agregados después de generar el respaldo: Pedro Nunez y Laura Vega. Esto sucede porque el respaldo de la Parte A únicamente contiene la información existente en el momento en que se creó. Por lo tanto, cualquier modificación posterior no queda incluida en ese archivo.

**2. ¿Para qué sirve la opción `--master-data=2`?**

Sirve para guardar dentro del archivo de respaldo la información del archivo binario y su posición exacta desde donde se deben reproducir los cambios posteriores. El valor 2 hace que la instrucción `CHANGE MASTER TO` se guarde como comentario SQL, permitiendo consultarla sin ejecutarla durante la restauración normal.

**3. ¿Por qué es necesario activar el binlog antes de que ocurra el error?**

Porque el binlog registra las operaciones realizadas en la base de datos a partir del momento en que se activa. Si se habilita después del error, no tendrá almacenadas las operaciones anteriores y no será posible utilizarlas para recuperar los cambios perdidos.

**4. ¿Por qué se esperaron 5 segundos antes y después de anotar la hora?**

Se esperaron cinco segundos para establecer una separación de tiempo entre las operaciones de inserción, el registro de la hora y la eliminación accidental. Esto facilita identificar las operaciones en el binlog y establecer un límite temporal para la recuperación, evitando que se reproduzca la instrucción `DELETE`.

**5. [Pregunta pendiente de proporcionar].**

---

# 4. Conclusiones

Durante esta práctica se aprendió a realizar respaldos y recuperar bases de datos utilizando MariaDB desde la terminal.

En la primera parte se comprobó que `mariadb-dump` permite generar respaldos lógicos y restaurar una base de datos después de eliminarla. Sin embargo, también se identificó una limitación importante: los cambios realizados después de crear el respaldo no se recuperan mediante ese mismo archivo.

En la segunda parte se utilizó el registro binario para recuperar los cambios posteriores al respaldo. Gracias a las opciones `--master-data=2` y `--stop-datetime`, fue posible identificar desde dónde comenzar a reproducir las operaciones y establecer hasta qué momento realizar la recuperación.

Finalmente, se comprobó que utilizar respaldos junto con el registro binario proporciona una mayor protección de la información, ya que permite recuperar datos que no estaban incluidos en el respaldo inicial y evitar operaciones que provocaron la pérdida de información.

---

# 5. Anexo: Investigación de términos y herramientas

## 5.1. MariaDB

MariaDB es un sistema de gestión de bases de datos relacional de código abierto. Permite almacenar, organizar, consultar y administrar información mediante el lenguaje SQL.

## 5.2. Respaldo lógico

Es una copia de seguridad que contiene instrucciones SQL para reconstruir una base de datos, incluyendo sus tablas y registros. Se puede generar mediante la herramienta `mariadb-dump`.

## 5.3. Binlog (Binary Log)

Es un registro binario que almacena las modificaciones realizadas en una base de datos, como inserciones, actualizaciones y eliminaciones. Se utiliza para la replicación y para recuperar información hasta un momento determinado.

## 5.4. PITR (Point-in-Time Recovery)

Significa recuperación a un punto en el tiempo. Es un procedimiento que combina un respaldo completo con los registros binarios para restaurar una base de datos hasta un momento específico, por ejemplo, justo antes de eliminar accidentalmente una tabla o sus registros.

## 5.5. `mariadb-dump`

Es una herramienta de MariaDB que permite crear respaldos lógicos de bases de datos. Genera archivos SQL que posteriormente pueden utilizarse para restaurar la información.

## 5.6. `mariadb-binlog`

Es una herramienta que permite consultar, interpretar y reproducir los eventos almacenados en los registros binarios de MariaDB. También permite establecer límites mediante posiciones o fechas.

## 5.7. `--master-data=2`

Es una opción de `mariadb-dump` que agrega al respaldo la información del archivo binario y su posición. Con el valor 2, la instrucción se almacena como comentario.

## 5.8. `--flush-logs`

Es una opción que permite cerrar y rotar los archivos de registro binario al iniciar el respaldo. Esto facilita identificar los registros correspondientes a las operaciones posteriores.

## 5.9. `--start-position`

Es una opción de `mariadb-binlog` que establece la posición inicial desde donde se comenzarán a leer los eventos del registro binario.

## 5.10. `--stop-datetime`

Permite establecer una fecha y hora límite para leer los eventos del registro binario. Es útil para realizar recuperaciones hasta antes de una operación que provocó la pérdida de información.

## 5.11. Terminal Linux (WSL)

WSL (Windows Subsystem for Linux) es una herramienta de Windows que permite ejecutar un entorno Linux. En esta práctica se utilizó para ejecutar comandos de MariaDB y administrar los respaldos desde la terminal.

## 5.12. Comandos auxiliares utilizados

| Comando | Función |
|---|---|
| `mkdir` | Crea directorios. |
| `cd` | Permite cambiar de directorio. |
| `ls -lh` | Muestra archivos y sus tamaños. |
| `grep` | Busca texto dentro de archivos. |
| `sudo` | Ejecuta comandos con permisos administrativos. |
| `systemctl restart` | Reinicia un servicio del sistema. |
| `nano` | Permite editar archivos de texto desde la terminal. |

---

# 6. Repositorio de GitHub

**Enlace al repositorio:**

https://github.com/Javiery20/practicaRecuperacion.git

---

**Fin de la documentación.**