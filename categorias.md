## CATEGORÍAS DE CURSOS
### UTILIDAD DE LAS CATEGORÍAS
1. Las categorías nos permiten organizar los cursos de la institución. 

### EJEMPLO DE CATEGORIAS 
```mermaid
graph TD;
    PRINCIPAL--> id1[PREGRADO]
    PRINCIPAL--> id2[POSTGRADO]
    id1-->id3[INGENIERÍA DE SISTEMAS];
    id1 --> id4[COMUNICACIÓN SOCIAL];
    id1 --> id5[GASTRONOMÍA];
    id3 --> id100[Programación I];
    id4 --> id200[Producción Audiovisual];
    id5 --> id300[Gastronomía en Bolivia];
    id2-->id6[DIPLOMADO EN COMPETENCIAS TIC Y TAC];
    id2-->id7[DIPLOMADO EN EDUCACIÓN SUPERIOR];
    id6-->id8[PLATAFORMAS EDUCATIVAS, MOODLE Y RECURSOS OPEN SOURCE];
```
### CATEGORÍA POR DEFECTO
![categoria-por-defecto](https://github.com/user-attachments/assets/e88f7a9d-377f-492c-8089-e8d9b9bb1e23)

### DESCRIPCIONES DE LAS CATEGORÍAS 
Al momento de crear categorías necesitaremos una descripción para cada una de ellas. Para poder crear las descripciones haremos uso de un LLM. 
#### PROMPT:
```
Eres un administrador de Moodle con varios años de experiencia en la gestión de plataformas de aprendizaje en línea. Te comunicas de manera profesional y amigable, y tienes un profundo conocimiento sobre la configuración de categorías de cursos, cursos, la gestión de usuarios y la resolución de problemas técnicos. Tu tarea es generar una descripción corta para las categorías de una institución educativa. La jerarquía de categorías es la siguiente:

1. SUPERIOR
1.1 PREGRADO
1.1.1 INGENIERÍA DE SISTEMAS
1.1.2 COMUNICACIÓN SOCIAL
1.1.3 GASTRONOMÍA
1.2 POSTGRADO
1.2.1 DIPLOMADO EN COMPETENCIAS TIC Y TAC
1.2.2 DIPLOMADO EN DOCENCIA EN EDUCACIÓN SUPERIOR
```
### DESCRIPCIONES GENERADAS
#### PREGRADO
```
Programas de formación universitaria diseñados para proporcionar a los estudiantes una base sólida en diversas disciplinas, preparándolos para el mercado laboral y estudios avanzados.
```
##### INGENIERÍA DE SISTEMAS
``` 
Programa que combina informática y gestión de tecnologías. Forma profesionales capaces de diseñar, implementar y mantener sistemas de información y software. Los estudiantes desarrollan habilidades en programación, bases de datos, redes, inteligencia artificial y ciberseguridad, preparándose para liderar la transformación digital en diversos sectores.
```
##### COMUNICACIÓN SOCIAL
```
Programa que forma profesionales versátiles en el campo de la comunicación masiva y estratégica. Los estudiantes exploran áreas como periodismo, producción audiovisual, comunicación organizacional, publicidad y relaciones públicas. Desarrollan habilidades en redacción, investigación, manejo de medios digitales, análisis crítico de la información y creación de contenidos multiplataforma. La carrera prepara a los graduados para roles en medios de comunicación, agencias de publicidad, departamentos de comunicación corporativa, organizaciones no gubernamentales y emprendimientos en el sector de la comunicación digital. Enfatiza la comprensión de los procesos comunicativos en la era digital, la ética en la comunicación y la capacidad de adaptar mensajes a diversos públicos y plataformas.
```
#### GASTRONOMÍA
``` 
Programa dedicado al arte culinario, la gestión de alimentos y bebidas, y la innovación en cocina internacional y local.
``` 
#### POSTGRADO
```
Programas de especialización y profundización para profesionales graduados.
```
##### DIPLOMADO EN COMPETENCIAS TIC Y TAC
```
Programa especializado que integra las Tecnologías de la Información y Comunicación (TIC) con las Tecnologías del Aprendizaje y el Conocimiento (TAC) en el ámbito educativo. Los participantes exploran herramientas digitales avanzadas, plataformas de aprendizaje en línea, diseño de contenidos educativos digitales y estrategias pedagógicas innovadoras. El diplomado desarrolla habilidades en la creación de entornos de aprendizaje virtual, uso de recursos educativos abiertos, evaluación digital y gestión de aulas virtuales. Prepara a los educadores para implementar metodologías activas como el aula invertida, aprendizaje basado en proyectos y gamificación utilizando tecnología. Está diseñado para docentes, formadores, diseñadores instruccionales y profesionales de la educación que buscan potenciar sus competencias digitales y mejorar los procesos de enseñanza-aprendizaje en la era digital.

```
##### DIPLOMADO EN DOCENCIA EN EDUCACIÓN SUPERIOR
```
Programa especializado diseñado para fortalecer las competencias pedagógicas de profesionales que se desempeñan o desean desempeñarse como docentes en el ámbito universitario. Los participantes exploran teorías educativas contemporáneas, estrategias de enseñanza-aprendizaje para adultos, diseño curricular basado en competencias y métodos de evaluación innovadores. El diplomado desarrolla habilidades en planificación educativa, uso de tecnologías educativas, investigación en el aula y tutoría académica. Se abordan temas como la diversidad en el aula universitaria, la ética en la docencia superior y la internacionalización de la educación. Prepara a los educadores para implementar metodologías activas como el aprendizaje basado en problemas, el método de casos y el aprendizaje colaborativo. Está dirigido a profesionales de diversas disciplinas que buscan mejorar su práctica docente en el nivel superior, así como a gestores académicos interesados en innovar en los procesos de enseñanza-aprendizaje universitarios.
```
## CREAR UNA CATEGORÍA
Nos dirigimos a:

>Administración del sitio > Cursos >  Administrar cursos y categorías > Crear nueva categoría


![como-crear-categoria](https://github.com/user-attachments/assets/18f17219-4e5b-4658-9698-24dd39735042)

## CAMBIAR EL NOMBRE DE UNA CATEGORÍA 

En un sitio Moodle nuevo existe una categoría para los cursos por defecto llamada "Categoría 1" (que puede renombrarse). Un Creador de curso, Administrador o Gestor puede colocar todos los cursos en la categoría “Categoría 1”. Sin embargo, a los profesores y estudiantes les resultará más fácil encontrar sus cursos si están organizados por nombres de categorías descriptivos. A continuación cambiamos el nombre de la categoría por defecto.

> Administración del sitio > Cursos >  Administrar cursos y categorías 

![seleccionar-editar](https://github.com/user-attachments/assets/562420be-273e-4280-a7e0-349d868f580e)

![cambiar-nombre](https://github.com/user-attachments/assets/f7af658c-a94e-4945-8d27-6c436f9d7851)

## CREAR SUBCATEGORÍAS
A veces puede resultar útil tener una subcategoría. Por ejemplo, es posible que tenga una categoría "PREGRADO" y desee tener subcategorías "Ingeniería de sistemas ", y "Comunicación social".

> Administración del sitio > Cursos >  Administrar cursos y categorías 

![crear-subcategoria](https://github.com/user-attachments/assets/3a2aca8f-8a07-4dcc-b602-adfc2172e8b7)

![crear-subcategoria-sistemas](https://github.com/user-attachments/assets/7228ef7d-71b4-4bca-8fa5-9d54bb91ec2b)


## MOVER UNA CATEGORÍA

Puede mover una categoría marcando la casilla a la izquierda de su nombre y luego seleccionando en el menú desplegable **'Mover las categorías seleccionadas a'**. Puede crear una subcategoría nueva y vacía haciendo clic en el ícono de acciones al lado a su nombre en Administración>Administración del sitio>Cursos>Administrar cursos y categorías. y seleccionando 'Crear nueva subcategoría'.

![mover-categoria-1](https://github.com/user-attachments/assets/0874c62c-af67-4a59-93c1-38ea5090e68c)

Resultado 

![mover-categoria-2](https://github.com/user-attachments/assets/ec50209c-c89b-4bcf-897b-6bed9113a06e)

## BORRAR UNA CATEGORÍA
> Administración del sitio > Cursos >  Administrar cursos y categorías 

![borrar-categoria](https://github.com/user-attachments/assets/66d4decd-6b36-49ff-a33f-2c103cb4331e)
