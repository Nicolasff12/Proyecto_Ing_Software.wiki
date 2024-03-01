|  CAMPO   | INFORMACION |
|------------|-----------|
|   AUTOR    |    Nicolas Fonseca          |
|   NOMBRE    |   Autenticación de Afiliados  |
|   DESCRIPCION    |  El Usuario podrá autenticar por medio de su usuario y contraseña, el sistema le avisara si esta activo o inactivo   |
|   DATOS ENTRADA    |  Nombre del Usuario, Contraseña             |
|   DATOS SALIDA    |  N/A            |
|   ACTOR    |     Afiliado         |
|   REQUERIMIENTO BASE    |     RQ01       |
|   PRECONDICIONES    |     Existencia del afiliado         |
|   POSTCONDICIONES    |      N/A        |
|   MOCKUP    |       N/A       |



# Flujo

|  AUTOR | SISTEMA |
|------------|-----------|
| 1. Ingresar usuario y contraseña   | 1.   Las credenciales son validas         |
| 2. Afiliado dará pulsar el botón guardar   |            |


# Excepciones

|  PASO | SOLUCION |
|------------|-----------|
| 1. Si el afiliado ingresa el usuario o la contraseña mal        | 1. Generar un mensaje: usuario o contraseña incorrecta      |
|                                                                 | 2.   Debe reingresar de nuevo el usuario y la contraseña     |



