Welcome to the sf1-u1-ev1-2022-10-klopiyaz wiki!

Solución Activación del display y desactivación de la bomba:

En el display: se inicializa el display con el display.init, se modifica el contraste con setContrast, par limpiar utilizamos el Clear, se alinea el texto con setTextAlignment y la fuente se pone con setFont.

En la parte de desactivación: Aquí se crearon unas variables para esta desactivación las cuales fueron un intervalo para las desactivación, un arreglo de botones que será mi password para desactivar la bomba y otro para almacenar los botones que se van a introducir, también se ve que se introduce un bool el cual viene siendo los estados de el password, luego de esto defino cuando el contador llegue a 0 va a encender el LED_COUNT, apagar el BOMB_OUT, se va a limpiar el display, va a aparecer un BOOM que indica quela bomba estallo y después de 3 segundos inicializa nuevamente el display, el contador, los led y después vuelve a el estado de CONFIG, luego se entra a la parte de verificación del password donde verifico que el array este lleno y verifico si la contraseña es correcta y limpiar vector, después el statePassword va ser igual a la función que retorna un bool true si la clave es correcta y la tarea de disarm va a almacenar los vectores que se van introduciendo y si si la clave es correcta entonces pase al estado CONFIG, sino limpiamos el vector y sigue la cuenta regresiva.


