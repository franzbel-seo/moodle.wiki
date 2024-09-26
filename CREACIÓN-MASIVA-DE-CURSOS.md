## CREACIÓN MASIVA DE CURSOS USANDO IA

#### PASO 1: DETERMINAR LOS IDs DE LAS CATEGORIAS
> Administración del sitio > Cursos > Administrar cursos y categorías
![1  ids-de-categorias](https://github.com/user-attachments/assets/4c52cc1d-cd0f-4a81-b05e-38f19ce95996)

#### PASO 2: CLIC EN LA CATEGORIA
Para cada categoría hacemos clic en ella y copiamos el ***categoryid*** de la barra de direcciones del navegador.
![2 id-de-la-barra-de-direcciones](https://github.com/user-attachments/assets/e9a4a396-cb42-4240-a5e7-48dd8b523169)

##### Resultado del proceso

|Categoría|catgoryid|
|---|---|
|INGENIERÍA DE SISTEMAS|4|
|COMUNICACIÓN SOCIAL|5|
|GASTRONOMÍA|3|
|DIPLOMADO EN COMPETENCIAS TIC Y TAC|7|
|DIPLOMADO EN DOCENCIA EN EDUCACIÓN SUPERIOR|8|

### PASO 3: GENERAR EL ARCIVO CSV
Cosas importantes a considerar:
Los parametros shortname, fullname, y category son obligatorios.

#### PROMPT
```
Eres un administrador de Moodle con varios años de experiencia en la gestión de plataformas de aprendizaje en línea. Te comunicas de manera profesional y amigable, y tienes un profundo conocimiento sobre la configuración de categorías de cursos, cursos, la gestión de usuarios y la resolución de problemas técnicos. Tu tarea es mostrar el contenido de un archivo CSV  para poder importar cursos masivamente en Moodle. Sigue estrictamente las siguientes instrucciones:

1. Los cursos deben estar creados para la categoría GASTRONOMÍA
2. Debes crear 20 cursos.
3. Los campos que debe incorporar el archivo son los siguientes:

fullname. Crea un nombre apropiado para el curso en base a la categoría 
shortname. El valor de ""shortname"" debe ser 3 letras en mayúscula en base al nombre de curso creado
category. El valor de ""category"" siempre será: 3
startdate. El formato de stardate sera ""yyyy-mm-dd"" y su valor siempre será: 2024-07-20
format. El valor de ""format"" siempre será: weeks
numsections. El valor de ""numsections"" siempre será: 8
category. El valor de ""showgrades"" siempre será: 1

A Continuación te presento un ejemplo de un archivo CSV con los campos requeridos para ayudarte a estructurar el archivo correctamente: 

fullname,shortname,category,startdate,format,numsections,showgrades
NOMBRE DE LA ASIGNATURA,NDA,3,2024-07-20,weeks,8,1
```

### PASO 4: OPCIÓN SUBIR CURSOS

### PASO 5: SUBIR CURSOS

### PASO 6: OPCIONES DE IMPORTACIÓN
Opciones para crear o actualizar cursos

### PASO 7: PROCESO DEL CURSO

### PASO 8: VALORES POR DEFECTO DEL CURSO

### PASO 9: RESULTADOS DE LA CARGA DE CURSOS