## MATRICULACIÓN MASIVA DE ESTUDIANTES
### PREPARAR EL ARCHIVO CSV
Cosas importantes a considerar:
1. Para realizar la matriculación todos los parámetros son obligatorios.
El nombre de usuario ***(username)*** solo puede contener letras minúsculas del alfabeto, números, guión '-', guión bajo '_', punto '.' o arroba '@'

2. El valor de la contraseña debe cumplir con los siguientes requisitos:
* Longitud de la contraseña: 8
* Dígitos: 1
* Letras minúsculas: 1
* Letras mayúsculas: 1
* Caracteres no alfanuméricos: 1
3. El correo electrónico ***(email)*** tiene el formato: nombre@ejemplo.com
4. El valor del parámetro ***course1*** debe ser el nombre corto del curso

#### PROMPT
```
Eres un administrador de Moodle con varios años de experiencia en la gestión de plataformas de aprendizaje en línea. Te comunicas de manera profesional y amigable, y tienes un profundo conocimiento sobre la configuración de categorías de cursos, cursos, la gestión de usuarios y la resolución de problemas técnicos. Tu tarea es mostrar el contenido de un archivo CSV para poder matricular masivamente usuarios en un determinado curso de Moodle. Sigue estrictamente las siguientes instrucciones:

1. Los estudiantes se deben matricular en el curso: Gastronomía en Bolivia
2. Debes crear y matricular a:20 usuarios.
3. Los campos que debe incorporar el archivo son los siguientes:

username. El nombre del usuario se formará con el primer nombre y el primer apellido del usuario separados por un punto
firstname. Crea el apellido del usuario
password. El valor de ""password"" siempre sera Ucb.1234
email. Crear una dirección de correo electrónico donde el nombre de usuario sera el mismo que creas para username y el domino  siempre sera postgrado.ucb.edu.bo 
course1. El valor de ""course1"" siempre será: GAS
role1. El valor de ""role1"" siempre será: student

A continuación te presento un ejemplo de un archivo CSV con los campos requeridos para ayudarte a estructurar el archivo correctamente: 
username,firstname,lastname,password,email,course1,role1
franz.beltran,Franz,Beltran,Ucb.1234,franz.beltran@postgrado.ucb.edu.bo,SEG,student
```
#### PROMPT OPCIONAL
```
Muéstrame el resultado en forma de tabla
```
### PASO 1: OPCIÓN SUBIR USUARIOS
![1  opcion-subir-usuarios](https://github.com/user-attachments/assets/4e5ea5c9-16be-41e5-94d6-2aa63789c2de)

### PASO 2: SUBIR USUARIOS
![2  subir-usuarios](https://github.com/user-attachments/assets/788184c4-b75f-4a16-bd62-afb6c4a3fdd5)

### PASO 3: CONFIGURACIÓN Y VALORES POR DEFECTO
#### Tipo de subida
El tipo de subida especifica cómo manejar las cuentas existentes. Los valores posibles son:
* **Agregar sólo nuevos, pasar por alto usuarios existentes**: Es el tipo de carga predeterminado de Moodle. Crea una nueva cuenta de usuario para cada registro del archivo cargado. Si se encuentra un nombre de usuario en el archivo cargado que coincide con un nombre de usuario existente, se omite ese registro del archivo. Al omitir la cuenta, no se modifican los datos del registro existente (a diferencia de la opción "Agregar nuevos y actualizar usuarios existentes") y no se crea una segunda cuenta de usuario nueva (a diferencia de la opción "Agregar todo, añadir contador a nombres de usuarios si fuera necesario.").
* **Agregar todo, añadir contador a nombres de usuarios si fuera necesario.**: Crea una nueva cuenta de usuario para cada registro del archivo cargado. Si se encuentra una cuenta de usuario existente, se creará una nueva cuenta con un número agregado al nombre de usuario. Por ejemplo, si ya existe una cuenta de usuario para el nombre de usuario 'jsmith' y un nuevo registro en el archivo cargado contiene un registro para el nombre de usuario 'jsmith', se crea una cuenta de usuario adicional con un 1 agregado al nombre de usuario para producir el usuario 'jsmith1'.
* **Agregar nuevos y actualizar usuarios existentes**: Crea una nueva cuenta de usuario para cada usuario nuevo en el archivo cargado. Si se encuentra una cuenta de usuario existente con el mismo nombre de usuario, la información de la cuenta se actualiza con los datos del archivo cargado.
* **Actualizar sólo usuarios existentes**: Ignora los usuarios nuevos que se encuentran en el archivo cargado y actualiza la cuenta de usuario si se encuentra un registro de nombre de usuario coincidente en el archivo cargado.

#### Contraseña de nuevo usuario
Los valores posibles son:
* **Crear contraseña si es necesario y enviarla por correo electrónico**: crea una contraseña predeterminada aleatoria para cada nueva cuenta de usuario si no se proporciona una en el archivo cargado y envía por correo electrónico al usuario su información de usuario y la nueva contraseña.
* **Campo requerido en el archivo**: requiere que se proporcione una contraseña en el archivo cargado. Si no se proporciona una contraseña, se genera un error y no se crea la cuenta de usuario. No se envía ninguna notificación de esta información de usuario o contraseña al usuario.
#### Forzar cambio de contareña
La opción Forzar cambio de contraseña especifica cuándo etiquetar una cuenta de usuario para que el próximo intento de inicio de sesión requiera que el usuario cambie su contraseña. Los valores posibles son:
* **Usuarios con contraseña débil**: Si la cuenta de usuario tiene una contraseña débil según lo definido en la política de contraseñas del sitio, el usuario se verá obligado a cambiar la contraseña durante el próximo intento de inicio de sesión.
* **Ninguno**: Ninguno de los usuarios incluidos en el archivo cargado se verá obligado a cambiar la contraseña durante el próximo intento de inicio de sesión del usuario.
* **Todos**: Todos los usuarios en el archivo cargado estarán obligados a cambiar la contraseña durante el próximo intento de inicio de sesión del usuario.
#### Estandarizar nombres de usuario
La estandarización de nombres de usuario se utiliza de forma predeterminada para convertir el nombre de usuario a minúsculas y eliminar los caracteres no válidos. Es posible no estandarizar los nombres de usuario, pero no se recomienda hacerlo. Los valores posibles son:
* **Si**: Estandariza los nombres de usuario que se encuentran en el archivo cargado antes de actualizar cuentas de usuario existentes o crear nuevas para que el nombre de usuario solo contenga letras minúsculas y números.

* **No**: Omite la estandarización de los nombres de usuario que se encuentran en el archivo cargado, de modo que los nombres de usuario recién creados o actualizados serán exactamente como están en el archivo cargado (no recomendado).

#### Seleccionar para operaciones masivas con usuarios
Una vez que el archivo cargado haya terminado de procesarse (se hayan creado todas las cuentas nuevas y se hayan actualizado las cuentas existentes según lo especificado en la configuración anterior), existe una opción para seleccionar algunas de esas cuentas de usuario para realizar acciones de usuario en masa adicionales, como:
1. Confirmar cuentas de usuario creadas a través del autorregistro basado en correo electrónico que aún no hayan sido confirmadas por el usuario
2. Enviar un mensaje (requiere que la mensajería esté habilitada)
3. Eliminar cuentas de usuario
4. Mostrar una lista de usuarios en una página
5. Descargar datos de usuario en formato de archivo de texto, ODS o Excel
6. Forzar a los usuarios a cambiar sus contraseñas
7. Agregar usuarios a una cohorte
Por defecto, no se selecciona ningún usuario para acciones de usuario en masa.

![1  Configuracio y valores](https://github.com/user-attachments/assets/0ca7c3df-c9fd-482d-a8e8-a66bc3bf0944)

Puede proporcionar valores de usuario predeterminados para algunos campos que no están incluidos en el archivo cargado. Algunos campos incluyen:
* **Visibilidad del correo electrónico**
* **Subscripción automática al foro**:
* **Ciudad**:
* **Número de ID**:
* **Institución**:
* **Departamento**:
### PASO 4: RESULTADOS DE SUBIDA DE USUARIOS
![4  resultados-de-subida](https://github.com/user-attachments/assets/2054408c-f7d1-4f73-a42b-b452ad28e161)

### PASO 5: VERIFICAR LOS PARTICIPANTES DEL CURSO
#### PASO 5.1 Ir al curso
![5  verificar_participantes](https://github.com/user-attachments/assets/5820fdb3-2e3b-40a1-982f-35731ab4bee1)
#### PASO 5.2 Ver los participantes del curso
![6  participantes](https://github.com/user-attachments/assets/518f9ac6-1611-4389-a621-63e02a72c94a)
### PASO 6: VERIFICAR EL INGRESO DE UNO DE LOS MATRICULADOS
#### PASO 6.1 Iniciar sesión como estudiante
![7 login](https://github.com/user-attachments/assets/7157ad1b-0a63-4bf8-ad44-77701c1f37b6)

#### PASO 6.2 Ir a mis cursos
![8 mis_cursos](https://github.com/user-attachments/assets/8e9e2262-8397-4800-87a8-ff046649216a)


