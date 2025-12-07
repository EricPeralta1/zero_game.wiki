<div align="center">
<img width="140" height="150" alt="nav_icon" src="https://github.com/user-attachments/assets/b54bae32-eebc-4621-b470-210f0d10bc43" />
</div>

&nbsp;

**A continuación pasaremos pantalla por pantalla explicando el funcionamiento técnico de la aplicación.**

***

### 1. LOGIN Y REGISTRO

Empezando por la creación y inicio de usuario.
Nada más acceder, el usuario debe iniciar sesión. Si no tiene perfil, al clicar el texto REGISTRARSE, activara la ruta de REGISTRO.

REGISTRO recibe, por controlador, la lista de usuarios ya registrados.

REGISTRO tiene un formulario, que incluye 4 campos: username, email, password y confirm password.
En el documento, enviamos la lista de Usuarios al Javascript indicando la etiqueta script y entre este, la constante de Usuarios.

De esta forma, el script JS de Registro, podremos recuperar la lista de Usuarios.

El formulario tiene unas limitaciones/comprobaciones antes de crear el nuevo Usuario:
- El nombre y email no pueden estar ya registrados. El valor se toma y com. Esto se comprueba mediante un foreach que recorre la lista de usuarios y va comparando el email y username de cada uno con el de los campos. En caso de encontrar una coincidencia, se ejecuta un preventDefault, que cancela el proceso del formulario.

- Las contraseñas deben ser iguales. Se coge el value, que incluye el texto que está introducido en el campo del formulario, y se comparan ambos textos. Si no son iguales, se ejectua un preventDefault de igual manera.

Todos los campos del formulario contienen un required, que hace que tenga que tener algún valor dentro y impide que se ejecute el envió si está vacío.
Siempre que haya algún error, se rellenará un campo con la información del error.

Tras completar el REGISTRO, se le redirigirá por controlador a la ruta de LOGIN, y se le indicará que el registro se ha completado exitosamente gracias a un mensaje de éxito de sesión enviado por controlador.

En LOGIN, deberá introducir su nombre de usuario y contraseña. En caso de que algún dato sea incorrecto, aparecerá un mensaje de error.

Tras iniciar sesión exitosamente, el usuario quedará guardado en el AUTH, pudiendo identificar que hay una sesión autenticada activa.

Mientras el AUTH esté activo, el Login no será accesible, debido a que la carga de vista por controlador comprueba que no haya una sesión activa (Auth::check()). Y así, se le redirigirá a la Landing Page.

***

### 2. LANDING PAGE

***

### 3. LEVELS

***

### 4. JUEGOS

***

### 5. CLASIFICACIÓN

***

### 6. GESTIÓN DE USUARIOS Y PUNTUACIONES

***

### 7. MÉTRICAS





