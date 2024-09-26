## CREACIÓN MANUAL DE USUARIO
Como administradores podemos crear una cuenta manualmente.
### PLANIFICACIÓN INICIAL
<table>
    <tbody>
        <tr>
            <th colspan="3">GENERAL</th>
        </tr>
        <tr>
            <th>Campo</th><th>Valor</th><th>Descripción</th>
        </tr>
        <tr>
            <td>Nombre de usuario</td>
            <td>juanp</td>
            <td>
            El usuario utilizará este nombre de usuario para iniciar sesión en la instancia de Moodle. Este se puede cambiar. El nombre de un usuario solo puede contener letras minúsculas, números, guiones "-", guiones bajos "_", puntos "." o un carácter arroba "@", a menos que habilite "Permitir caracteres extendidos en los nombres de usuario" (Administración del sitio > Seguridad > Políticas del sitio)
            </td>
        </tr>
        <tr>
            <td>Escoger un método de identificación:</td>
            <td>Cuentas manuales</td>
            <td>La configuración especifica cómo comprobará Moodle si la contraseña especificada por el usuario es correcta. Las cuentas creadas por un administrador utilizan el método de Cuentas manuales.</td>
        </tr>
        <tr>
            <td>Cuenta suspendida</td>
            <td>
                <input type="checkbox">
            </td>
            <td>Las cuentas de usuario suspendidas no pueden iniciar sesión</td>
        </tr>
        <tr>
            <td>Generar contraseña y notificar al usuario</td>
            <td><input type="checkbox"></td>
            <td>Moodle generará una contraseña temporal y enviará un correo electrónico al usuario con instrucciones sobre cómo iniciar sesión y cambiarla.</td>
        </tr>
        <tr>
            <td>Nueva contraseña</td>
            <td>Ucb.1234</td>
            <td>Esta es la contraseña del usuario. Está sujeta a la política de contraseñas que se encuentra en las Políticas del sitio. El usuario puede cambiar su contraseña a través del menú Usuario > Preferencias.</td>
        </tr>
        <tr>
            <td>Forzar cambio de contraseña</td>
            <td><input type="checkbox"></td>
            <td>Se le pide al usuario que cambie su contraseña en el próximo acceso.</td>
        </tr>
        <tr>
            <td>Nombre</td>
            <td>Juan</td>
            <td>Nombre del usuario. Se muestra junto con el apellido en mensajes, publicaciones en foros, listas de participantes, informes y en cualquier lugar donde se muestre información sobre el usuario en la página.</td>
        </tr>
        <tr>
            <td>Apellido(s)</td>
            <td>Perez</td>
            <td>Apellidos del usuario. Se muestra junto con el nombre en mensajes, publicaciones en foros, listas de participantes, informes y en cualquier lugar donde se muestre información sobre el usuario en la página.</td>
        </tr>
        <tr>
            <td>Dirección de correo</td>
            <td>juanp@ucb.edu.bo</td>
            <td>Dirección de correo del usuario. Los avisos de restablecimiento de contraseña, resúmenes del foro y otros mensajes se envían a esta dirección de correo electrónico desde el sitio Moodle.</td>
        </tr>
        <tr>
            <td>Visibilidad del correo electrónico</td>
            <td>Visible para los participantes del curso</td>
            <td>
            <strong>Oculto</strong>: sólo los usuarios con los permisos correspondientes, como los profesores, pueden ver su dirección de correo electrónico.
            <br/><br/>
            <strong>Visible para todos</strong>: todos los usuarios del sitio pueden ver su dirección de correo electrónico.
            <br/><br/>
            <strong>Visible para los participantes del curso</strong>: Sólo los participantes de los cursos en los que está inscrito pueden ver su dirección de correo electrónico.</td>
        </tr>
        <tr>
            <td>ID perfil MoodleNet</td>
            <td></td>
            <td>Su ID perfil MoodleNet enlaza su perfil MoodleNet con este sitio.</td>
        </tr>
        <tr>
            <td>Ciudad</td>
            <td></td>
            <td>Ciudad del usuario</td>
        </tr>
        <tr>
            <td>Seleccione su país</td>
            <td></td>
            <td>País del usuario</td>
        </tr>
        <tr>
            <td>Zona horaria</td>
            <td>Zona horaria del servidor</td>
            <td>Esta configuración se utiliza para ajustar los horarios de los mensajes y las fechas de entrega de tareas/exámenes para que coincidan con la hora local del usuario.</td>
        </tr>
        <tr>
            <td>Idioma preferido</td>
            <td>Español</td>
            <td>Idioma preferido del usuario</td>
        </tr>
        <tr>
            <td>Descripción</td>
            <td></td>
            <td>Esta caja le permite escribir un texto sobre el usuario. Luego se mostrará en la página del perfil del usario para que otras personas puedan verlo.</td>
        </tr>
        <tr>
            <th colspan="3">IMAGEN DE USUARIO</th>
        </tr>
        <tr>
            <th>Campo</th><th>Valor</th><th>Descripción</th>
        </tr>
        <tr>    
            <td>Imagen nueva</td>
            <td></td>
            <td>La imagen del usuario. Se puede mostrar junto a su nombre y junto a cualquier contenido que haya publicado en actividades de Moodle, como el foro. La imagen será recortada a un cuadrado y escalada a 100 x 100 pixeles.</td>
        </tr>    
        <tr>    
            <td>Descripción de la imagen</td>
            <td></td>
            <td>Descripción de la imagen</td>
        </tr>
        <tr>
            <th colspan="3">NOMBRES ADICIONALES</th>
        </tr>
        <tr>
            <th>Campo</th><th>Valor</th><th>Descripción</th>
        </tr>
        <tr>    
            <td>Nombre - fonético</td>
            <td></td>
            <td>Pronunciación del nombre</td>
        </tr>
        <tr>    
            <td>Apellido(s) - fonético</td>
            <td></td>
            <td>Pronunciación de los apellidos</td>
        </tr>
        <tr>    
            <td>Nombre intermedio</td>
            <td></td>
            <td>segundo nombre de los angloparlantes</td>
        </tr>
        <tr>    
            <td>Nombre alternativo</td>
            <td></td>
            <td>Apodo</td>
        </tr>
        <tr>
            <th colspan="3">INTERESES</th>
        </tr>
        <tr>
            <th>Campo</th><th>Valor</th><th>Descripción</th>
        </tr>
        <tr>    
            <td>Lista de intereses</td>
            <td></td>
            <td>Introduzca los intereses del usuario, uno por uno, estos intereses se mostrarán después en su página de perfil como etiquetas</td>
        </tr>
        <tr>
            <th colspan="3">OPCIONAL</th>
        </tr>
        <tr>
            <th>Campo</th><th>Valor</th><th>Descripción</th>
        </tr>
        <tr>    
            <td>Número de ID</td>
            <td></td>
            <td></td>
        </tr>
        <tr>    
            <td>Institución</td>
            <td></td>
            <td></td>
        </tr>
        <tr>    
            <td>Departamento</td>
            <td></td>
            <td></td>
        </tr>
        <tr>    
            <td>Teléfono</td>
            <td></td>
            <td></td>
        </tr>
        <tr>    
            <td>Teléfono móvil</td>
            <td></td>
            <td></td>
        </tr>
        <tr>    
            <td>Dirección</td>
            <td></td>
            <td></td>
        </tr>        
    </tbody>
</table>

### CREAR UN USUARIO
#### CREAR UN NUEVO USUARIO
![1  Opcion-crear-nuevo](https://github.com/user-attachments/assets/911de0d7-2bf9-4f92-8355-17bc4387e9ad)

#### GENERAL
![2 general](https://github.com/user-attachments/assets/0c8ddf8f-c562-41c2-a6fc-3206568f44a9)

#### IMAGEN
![3  Imagen](https://github.com/user-attachments/assets/f744f29b-0389-4969-87c6-2111a43e2cc8)

#### NOMBRES ADICIONALES
![4  nombres-adicionales](https://github.com/user-attachments/assets/d917b54d-675d-4c45-ad4b-75ca5161a6db)

#### INTERESES
![5  intereses](https://github.com/user-attachments/assets/6dcadb11-5e44-4b93-928c-bc0ac564ef9a)

#### OPCIONAL
![6 opcional](https://github.com/user-attachments/assets/c2e76b72-a102-4f15-8830-29e9988a7362)
