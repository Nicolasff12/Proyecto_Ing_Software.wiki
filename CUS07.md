|  CAMPO   | INFORMACION |
|------------|-----------|
|   AUTOR    |    Nicolas Fonseca  03/03/2024        |
|   NOMBRE    |  Penalización cancelación despues 24H  |
|   DESCRIPCION    | El afiliado tendrá la oportunidad de cancelar citas antes de 24 horas con el filtro de tipo de cita, nombre del medico y fecha de la cita, pasando las 24 horas el afiliado deberá pagar la totalidad de la cita   |
|   DATOS ENTRADA    |   tipo de cita, nombre del medico y fecha de la cita           |
|   DATOS SALIDA    |   Señ@r XXXX XXXX XXXX usted ha solicitado la cancelación de la cita de XXXX XXX XXXX para la fecha XXX XXX XXX con el doctor XXXX XXXX XXXX, gracias por su tiempo      |
|   ACTOR    |    Afiliado      |
|   REQUERIMIENTO BASE    |   RQ03    |
|   PRECONDICIONES    |   Tener cita agendada     |
|   POSTCONDICIONES    |      N/A        |
|   MOCKUP    |       N/A       |



# Flujo

|  AUTOR | SISTEMA |
|------------|-----------|
| 1. Diligenciar campos requeridos  |           |
| 2. Afiliado pulsara el botón Cancelar  |   3.   Se realiza el envió al correo de la solicitud        |


# Excepciones

|  PASO | SOLUCION |
|------------|-----------|
| 1. Diligenciar campos requeridos     |  |
| 2. Afiliado pulsara el botón Cancelar  |   3.   Se paso del tiempo de cancelación debe pagar la totalidad de la cita      |
