
# Clase 1
## Archivo: capa_datos.log
Este archivo es un registro (log) que muestra operaciones relacionadas con la capa de datos de la aplicación. Las operaciones incluyen el inicio de métodos, la creación del pool de conexiones, la obtención de conexiones y la actualización de usuarios.

## Archivo: conexion.py

### Clase `Conexion`
**Atributos de clase**:
- `_DATABASE`: Nombre de la base de datos.
- `_USERNAME`: Nombre de usuario para la conexión.
- `_PASSWORD`: Contraseña para la conexión.
- `_DB_PORT`: Puerto de la base de datos.
- `_HOST`: Host de la base de datos.
- `_MIN_CON` y `_MAX_CON`: Número mínimo y máximo de conexiones en el pool.
- `_pool`: Pool de conexiones.

**Métodos de clase**:
- `obtenerConexion()`: Obtiene una conexión del pool.
- `obtenerCursor()`: Método marcador de posición.
- `obtenerPool()`: Obtiene el pool de conexiones.
- `liberarConexion(conexion)`: Devuelve una conexión al pool.
- `cerrarConexiones()`: Cierra todas las conexiones en el pool.

## Archivo: cursor_del_pool.py

### Clase `CursorDelPool`
**Atributos**:
- `_conexion`: Conexión obtenida del pool.
- `_cursor`: Cursor obtenido de la conexión.

**Métodos**:
- `__enter__(self)`: Obtiene un cursor de la conexión.
- `__exit__(self, tipo_exception, valor_exception, detalle_exception)`: Realiza un `commit` o `rollback` dependiendo de si hay excepciones, y luego cierra el cursor.

## Archivo: logger_base.py
Configura y define un logger para la aplicación usando el módulo `logging` de Python.

## Archivo: menu_app_usuario.py
Proporciona un menú interactivo para operaciones CRUD en usuarios. Las opciones incluyen listar usuarios, agregar usuarios, modificar usuarios, eliminar usuarios y salir.

## Archivo: Persona.py

### Clase `Persona`
**Atributos**:
- `_id_persona`: ID de la persona.
- `_nombre`: Nombre de la persona.
- `_apellido`: Apellido de la persona.
- `_email`: Email de la persona.

**Métodos**:
- Constructor para inicializar la instancia.
- `__str__`: Representación en cadena de la instancia.
- Getters y Setters para cada atributo.

## Archivo: persona_dao.py

### Clase `PersonaDAO`
**Constantes de clase**:
- Consultas SQL para operaciones CRUD.

**Métodos de clase**:
- `seleccionar()`: Lista todas las personas.
- `insertar(persona)`: Inserta una nueva persona.
- `actualizar(persona)`: Actualiza una persona existente.
- `eliminar(persona)`: Elimina una persona.

## Archivo: Usuario.py

### Clase `Usuario`
**Atributos**:
- `_id_usuario`: ID del usuario.
- `_username`: Nombre de usuario.
- `_password`: Contraseña del usuario.

**Métodos**:
- Constructor para inicializar la instancia.
- `__str__`: Representación en cadena de la instancia.
- Getters y Setters para cada atributo.

## Archivo: usuario_dao.py

### Clase `UsuarioDAO`
**Constantes de clase**:
- Consultas SQL para operaciones CRUD.

**Métodos de clase**:
- `seleccionar()`: Lista todos los usuarios.
- `insertar(usuario)`: Inserta un nuevo usuario.
- `actualizar(usuario)`: Actualiza un usuario existente.
- `eliminar(usuario)`: Elimina un usuario.



#CLASE 2
Trabajando con Tipos de Datos y Sistemas de Numeración

## Notación Exponencial en Python

En Python, se puede representar números muy grandes o muy pequeños de forma concisa utilizando la notación exponencial. 

Ejemplos:
- `3e5` representa 300,000. Es decir, 3 multiplicado por 10 a la potencia de 5.
- `3e-5` representa 0.00003. Aquí, el número se calcula como 3 multiplicado por 10 a la potencia de -5.

Cualquier cálculo que incluya un número flotante resultará en un número flotante, incluso si los otros números son enteros.

## Uso de Bases Numéricas en Python

Python permite trabajar con diferentes bases numéricas y ofrece la flexibilidad de convertir entre ellas.

Ejemplos:
- Convertir una cadena en base 10 a un entero: `a = int('23', 10)`
- Convertir una cadena en base 2 (binario) a un entero: `a = int('10111', 2)`
- Convertir una cadena en base 8 (octal) a un entero: `a = int('27', 8)`
- Convertir una cadena en base 16 (hexadecimal) a un entero: `a = int('17', 16)`
- Convertir una cadena en una base arbitraria (por ejemplo, base 5) a un entero: `a = int('34', 5)`

Además, se puede controlar la cantidad de decimales mostrados en un flotante utilizando las f-strings y especificando el número de decimales después de un punto, por ejemplo: `{a:.2f}`.

## Manejo de Valores Infinitos en Python

Python puede representar valores infinitos, lo que es útil en diversas aplicaciones matemáticas y lógicas.

Ejemplos:
- Representar infinito positivo: `infinito_positivo = float('inf')` o `infinito_positivo = math.inf`
- Representar infinito negativo: `infinito_negativo = float('-inf')` o `infinito_negativo = -math.inf`

Para comprobar si un valor es infinito, se puede usar la función `math.isinf()`, como en `math.isinf(infinito_positivo)`.

También se puede trabajar con el módulo `decimal` para representar infinitos:

- Infinito positivo: `infinito_positivo = Decimal('Infinity')`
- Infinito negativo: `infinito_negativo = Decimal('-Infinity')`

De nuevo, `math.isinf()` se utiliza para comprobar si un número es infinito, independientemente de si se utiliza `float` o `Decimal`.

## Representación de Números en Diferentes Sistemas de Numeración

Python soporta la representación de números en varios sistemas de numeración.

Ejemplos:
- Sistema decimal: `a = 10`
- Sistema binario: `a = 0b1010` (el prefijo `0b` indica que el número está en binario)

La función `int()` en Python es extremadamente versátil y permite la conversión entre diferentes sistemas numéricos, como se demostró en los ejemplos anteriores de conversión entre bases numéricas.


### Clase 01 Laboratorio con Python - 14 de Agosto de 2023.

1.1 Comenzamos con el laboratorio de usuario: como tarea se debe crear el UML<br>
1.2 Comenzamos a cargar la base de datos -> continuamos con postgresql<br>
1.3 Vamos a avanzar con la clase entidad Usuario<br>
1.4 Comenzamos con la Clase de UsuarioDAO<br>
1.5 Comenzamos las pruebas de la Clase UsuarioDAO y menu_app_usuario<br>
1.6 Comenzamos a generar las diferentes opciones en menu_app_usuario<br>
1.7 Prueba final<br>

  #### 1.0 Dato importante sobre Visual Studio Code por Tamara Piccini
  [Video Visual Studio Code ](https://campus.frsr.utn.edu.ar/moodle/pluginfile.php/94092/mod_lesson/intro/VSC%20Extensions%20Server%20%20Share.mp4)
  
  #### 1.1 Comenzamos con el laboratorio de usuario: como tarea se debe crear el UML
  
  [video 1 ](https://drive.google.com/file/d/1-cVysuksfoL50bc_rqZxGYbhTg0ea0vJ/view?usp=drive_link)
  
  #### 1.2 Comenzamos a cargar la base de datos -> continuamos con postgresql
   
  [video 2](https://drive.google.com/file/d/1-E9DQ7xrN1vjk4PlCE6_YYuNQlWcVK0L/view?usp=drive_link)
  
  #### 1.3 Vamos a avanzar con la clase entidad Usuario
  [video 3](https://drive.google.com/file/d/1BD1PqDA0TV0H9D13KRwcCVOpClE9prji/view?usp=drive_link)
  
  #### 1.4 Comenzamos con la Clase de UsuarioDAO
  [video 4](https://drive.google.com/file/d/1lDv_tW3s2UPzhT6w99E20d15BYgDXo7N/view?usp=drive_link)
  
  [video 5](https://drive.google.com/file/d/1RcfOxogqHQdTfqiu8qSemXMulyQdiBc2/view?usp=drive_link)
  
  #### 1.5 Comenzamos las pruebas de la Clase UsuarioDAO y menu_app_usuario
  [video 6](https://drive.google.com/file/d/1b2VmnrjeSsIRzWQQkOczITjJYSKFqZD0/view?usp=drive_link)
  
  #### 1.6 Comenzamos a generar las diferentes opciones en menu_app_usuario
  [video 7](https://drive.google.com/file/d/1fo83Tq3IVaJ_c_-pQGHgPKQMNflSd3y-/view?usp=drive_link)
  
  [video 8](https://drive.google.com/file/d/1EN0ilUDkICjTquF8ABXTZX8by8jdUnPT/view?usp=drive_link)
  
  [video 9](https://drive.google.com/file/d/1ceL-VGphZGZ0SaFbpXmUgnn3MHBKy5Eh/view?usp=drive_link)
  
  [video 10](https://drive.google.com/file/d/1YEa_p0aop3PCSNkBuiQ0YU4mCbDrdIkv/view?usp=drive_link)
  
  #### 1.7 Prueba final
  Para todos los que no quieren parar de crecer, les comparto cursos dictados desde la escuela de EDteam, todos son gratuitos, aquí esta el enlace:
  
  [Curso EDTeam](https://ed.team/blog/que-puedes-estudiar-completamente-gratis-en-edteam-incluye-certificado? 
  utm_source=brevo&utm_campaign=%20Newsletter%20104%20%20cursos%20gratis%20en%20EDteam%20%20no%20premium&utm_medium=email)



