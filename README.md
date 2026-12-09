# API de estudiantes con PHP y MySQL

**Asignatura:** Desarrollo de Plataformas Web

## 1. Descripción

Este proyecto presenta una API HTTP sencilla desarrollada con PHP, MySQL y PDO, sin utilizar frameworks. Permite realizar operaciones CRUD (Create, Read, Update y Delete) sobre una tabla de estudiantes.

El objetivo es comprender la comunicación entre aplicaciones mediante HTTP, independientemente de la tecnología utilizada para desarrollar el cliente.

La API recibe los parámetros de las operaciones POST mediante `application/x-www-form-urlencoded` y devuelve las respuestas en formato JSON.

## 2. Tecnologías y requisitos

- Servidor web Apache con soporte para PHP.
- PHP con las extensiones PDO y PDO MySQL (`pdo_mysql`).
- MySQL o un gestor compatible con el archivo SQL proporcionado.
- cURL o Postman para probar la API.
- Python y la librería `requests` (opcional, para desarrollar un cliente).

## 3. Estructura del proyecto

```text
.
├── create.php
├── database.sql
├── db.php
├── delete.php
├── details.php
├── info.php
├── list.php
├── README.md
└── update.php
```

| Archivo | Descripción |
|---|---|
| `create.php` | Registra un estudiante. |
| `database.sql` | Contiene el respaldo SQL de la base de datos. |
| `db.php` | Centraliza la conexión con MySQL mediante PDO. |
| `delete.php` | Elimina un estudiante por su identificador. |
| `details.php` | Consulta el nombre y la edad de un estudiante. |
| `info.php` | Presenta información sobre la configuración de PHP. |
| `list.php` | Lista todos los estudiantes. |
| `README.md` | Documentación del proyecto. |
| `update.php` | Actualiza los datos de un estudiante. |

## 4. Configuración del ambiente de trabajo

### 4.1. Obtener el proyecto

Descargue o clone el repositorio y ubique el directorio `api-demo` en una ruta accesible desde Apache. Conserve el nombre del directorio, ya que los archivos PHP utilizan la ruta relativa `../api-demo/db.php` para incluir la conexión.

Para los ejemplos de esta guía se utilizará la siguiente URL base:

```text
http://localhost/proyectos/api-demo/
```

La URL puede variar según la configuración de Apache. No es necesario utilizar exactamente la misma ruta física en todos los equipos.

Compruebe que PHP funciona accediendo a:

```text
http://localhost/proyectos/api-demo/info.php
```

### 4.2. Importar la base de datos

Desde la terminal, ingrese al directorio del proyecto y ejecute:

```bash
mysql -u root -p < database.sql
```

Si MySQL utiliza autenticación mediante el usuario del sistema en Ubuntu, puede utilizar:

```bash
sudo mysql < database.sql
```

Estos comandos presuponen que el respaldo incluye las instrucciones `CREATE DATABASE` y `USE`. Si no las incluye, cree primero la base e importe el archivo en ella:

```bash
mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS db_flutter"
mysql -u root -p db_flutter < database.sql
```

**Precaución:** revise el contenido del respaldo antes de importarlo. Puede contener instrucciones `DROP TABLE` que reemplazan tablas existentes. Utilice una base de datos de práctica.

### 4.3. Verificar la base de datos

```bash
mysql -u root -p
```

Dentro del cliente MySQL:

```sql
USE db_flutter;
SHOW TABLES;
DESCRIBE student;
SELECT * FROM student;
```

La API trabaja con los siguientes campos de la tabla `student`:

| Campo | Finalidad |
|---|---|
| `id` | Identificador del estudiante. |
| `name` | Nombre del estudiante. |
| `age` | Edad del estudiante. |

### 4.4. Configurar la conexión a MySQL

Modifique las variables del archivo `db.php` de acuerdo con su ambiente de trabajo:

```php
$db_name = "db_flutter";
$db_server = "127.0.0.1";
$db_user = "api_user";
$db_pass = "SU_CLAVE_LOCAL";
```

Se recomienda utilizar un usuario de MySQL específico para la aplicación. Si necesita crearlo, ejecute las siguientes instrucciones con una cuenta administradora, reemplazando la contraseña de ejemplo:

```sql
CREATE USER 'api_user'@'localhost' IDENTIFIED BY 'SU_CLAVE_LOCAL';
GRANT SELECT, INSERT, UPDATE, DELETE
ON db_flutter.* TO 'api_user'@'localhost';
```

No publique contraseñas reales en el repositorio. La importación de una base de datos no crea automáticamente el usuario de conexión.

## 5. Arquitectura de la aplicación

```text
Clientes: cURL / Postman / Python / JavaScript
                    |
               Petición HTTP
                    v
            Servidor web Apache
                    |
                 API PHP
                    |
                 PDO / SQL
                    v
              MySQL: db_flutter
                Tabla student
```

El servidor devuelve una respuesta HTTP con contenido JSON. Los clientes no necesitan conectarse directamente a MySQL ni conocer las sentencias SQL de la API.

## 6. Documentación de los endpoints

URL base: `http://localhost/proyectos/api-demo/`

| Operación CRUD | Endpoint | Método HTTP | Parámetros | Ejemplo con cURL |
|---|---|---|---|---|
| Create – Crear | `create.php` | POST | `name`, `age` | `curl -X POST http://localhost/proyectos/api-demo/create.php -d "name=Juan Perez" -d "age=22"` |
| Read – Listar | `list.php` | GET | Ninguno | `curl -X GET http://localhost/proyectos/api-demo/list.php` |
| Read – Consultar | `details.php` | POST | `id` | `curl -X POST http://localhost/proyectos/api-demo/details.php -d "id=1"` |
| Update – Actualizar | `update.php` | POST | `id`, `name`, `age` | `curl -X POST http://localhost/proyectos/api-demo/update.php -d "id=1" -d "name=Juan Torres" -d "age=23"` |
| Delete – Eliminar | `delete.php` | POST | `id` | `curl -X POST http://localhost/proyectos/api-demo/delete.php -d "id=1"` |

Los métodos de esta tabla corresponden a la implementación actual, que utiliza `$_POST` para recibir los parámetros. Los identificadores de ejemplo deben sustituirse por los de registros de prueba existentes.

## 7. Consumo de la API mediante cURL

### Listar estudiantes

```bash
curl -X GET http://localhost/proyectos/api-demo/list.php
```

### Crear un estudiante

```bash
curl -X POST http://localhost/proyectos/api-demo/create.php \
    --data-urlencode "name=Juan Perez" \
    -d "age=22"
```

Respuesta esperada si se ejecuta la inserción:

```json
{"success": true}
```

### Consultar un estudiante

```bash
curl -X POST http://localhost/proyectos/api-demo/details.php \
    -d "id=1"
```

Ejemplo de respuesta:

```json
{"result": {"name": "Juan Perez", "age": 22}}
```

Si no existe el identificador, la implementación actual devuelve `{"result": false}`.

### Actualizar un estudiante

```bash
curl -X POST http://localhost/proyectos/api-demo/update.php \
    -d "id=1" \
    --data-urlencode "name=Juan Torres" \
    -d "age=23"
```

### Eliminar un estudiante

```bash
curl -X POST http://localhost/proyectos/api-demo/delete.php \
    -d "id=1"
```

### Opciones de cURL

| Bandera | Finalidad |
|---|---|
| `-X` | Especifica el método HTTP. |
| `-d` | Envía datos en el cuerpo de la petición. Por defecto utiliza POST y el tipo de contenido de formulario. |
| `--data-urlencode` | Codifica los valores para enviar datos de formulario con espacios o caracteres especiales. |
| `-H` | Permite establecer cabeceras HTTP. |
| `-i` | Incluye las cabeceras de la respuesta. |
| `-v` | Muestra detalles de la comunicación. |

```bash
curl -i http://localhost/proyectos/api-demo/list.php
```

Si tiene instalado `jq`, puede utilizarlo para presentar el JSON de forma legible:

```bash
curl -s http://localhost/proyectos/api-demo/list.php | jq
```

## 8. Consumo de la API mediante Postman

Para listar estudiantes, seleccione `GET`, ingrese la URL de `list.php` y presione **Send**. No es necesario enviar un cuerpo.

Para crear un estudiante, seleccione `POST`, ingrese la URL de `create.php` y en **Body → x-www-form-urlencoded** registre:

| KEY | VALUE |
|---|---|
| name | Juan Perez |
| age | 22 |

Presione **Send** y examine el código de estado y el cuerpo de la respuesta. Para las demás operaciones, utilice los parámetros descritos en la tabla de endpoints.

No seleccione **raw → JSON** para las operaciones POST de esta versión, porque el código PHP espera recibir datos de formulario.

## 9. Consumo de la API mediante Python y Requests

Se recomienda crear un entorno virtual:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install requests
```

Ejemplo para listar estudiantes:

```python
import requests

url = "http://localhost/proyectos/api-demo/list.php"
respuesta = requests.get(url, timeout=10)
respuesta.raise_for_status()

for estudiante in respuesta.json():
    print(estudiante["id"], estudiante["name"], estudiante["age"])
```

Ejemplo para crear un estudiante:

```python
import requests

url = "http://localhost/proyectos/api-demo/create.php"
datos = {"name": "Maria Torres", "age": 24}

respuesta = requests.post(url, data=datos, timeout=10)
respuesta.raise_for_status()
print(respuesta.json())
```

Para consultar, actualizar o eliminar se puede utilizar igualmente `requests.post(url, data=datos)`, cambiando la URL y los parámetros según la documentación.

**Importante:** utilice `data=datos`, no `json=datos`, para enviar los parámetros a esta API. El método `respuesta.json()` se utiliza para interpretar el contenido JSON recibido desde el servidor.

## 10. Formatos de intercambio de información

| Dirección | Formato | Implementación |
|---|---|---|
| Cliente → servidor (operaciones POST) | `application/x-www-form-urlencoded` | `$_POST` en PHP |
| Servidor → cliente | `application/json` | `json_encode()` en PHP |

Una API no necesariamente recibe y devuelve información en el mismo formato. JSON es un formato de intercambio de datos, no un protocolo de comunicación ni un método HTTP.

## 11. Actividad práctica

1. Configure Apache, PHP y MySQL en su ambiente de trabajo.
2. Importe el archivo `database.sql` y configure `db.php`.
3. Consuma todos los endpoints utilizando cURL o Postman.
4. Cree un registro de prueba, consulte su identificador, actualícelo y elimínelo. Verifique los cambios mediante `list.php`.
5. Desarrolle un cliente con Python y `requests` u otra tecnología de su elección que permita realizar las operaciones CRUD.
6. Analice qué información necesita conocer el cliente y qué detalles pertenecen exclusivamente al servidor.

## 12. Consideraciones y oportunidades de mejora

El proyecto tiene fines académicos. Utiliza PDO y sentencias preparadas, pero no constituye una API lista para producción.

- Validar los parámetros de entrada y controlar los métodos HTTP admitidos.
- Incorporar códigos de estado HTTP adecuados y gestión de excepciones.
- Verificar las filas afectadas: `execute()` puede devolver `true` aunque no se haya actualizado o eliminado ningún registro.
- Incorporar autenticación, autorización y una política CORS apropiada.
- Evitar credenciales en el código fuente y retirar `info.php` de ambientes de producción.
- Evolucionar hacia endpoints orientados a recursos y métodos HTTP convencionales de REST.

Las cabeceras CORS que anuncian GET, POST, PUT y DELETE no implementan por sí solas el manejo de estos métodos. En esta versión se utiliza POST también para consultar un estudiante específico, actualizar y eliminar.

## 13. Reflexión final

Si se dispone de la URL de una API, sus endpoints, los métodos HTTP, los parámetros y los formatos de respuesta, ¿es necesario conocer el lenguaje con el que fue desarrollada para construir una aplicación cliente?

Una misma API puede ser consumida desde múltiples tecnologías. Este principio permite comprender la interoperabilidad, el desacoplamiento y la separación de responsabilidades en el desarrollo de plataformas web.
