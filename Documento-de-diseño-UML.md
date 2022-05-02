## 1. ARQUITECTURA

Para implementar el MVC en nuestro proyecto, hemos añadido tres nuevos tipos de clases: un modelo, en el que tenemos como atributos las clases que hemos creado para el programa; un controlador en el que se incluye el modelo creado, junto con todas las vistas que muestran las opciones que el usuario puede realizar. En cuanto al tipo de MVC que hemos implementado, hemos utilizado la variante activa ya que el programa responde a las entradas del usuario que se puedan producir durante la ejecución del programa, modificando las vistas correspondientes.

![](https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20secuencias/mvc.png)

En cuanto a la estructura del programa, dentro del model tenemos los siguientes atributos: una lista de usuarios en la que nada más ejecutar el programa se cargan los datos de nuestra base de datos (en txt), en esta lista guardamos información de los usuarios que se hayan registrado en el sistema, también tenemos una lista de transportes y de alojamientos mediante las cuales el gestor podrá crear viajes seleccionando dos transportes y un alojamiento, una lista de viajes, donde se guardan los datos de los viajes que han sido creados, y por último, tenemos una lista de reservas, donde se guarda el identificador del usuario y del viaje que ha sido reservado por ese usuario.

## 2. DIAGRAMA DE DOMINIO

![](https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20dominio.png)

Diagrama de clases de todo el sistema

Todo cliente tiene unos datos personales. No puede haber datos personales sin cliente. Así mismo, no se es cliente hasta que se realiza una reserva.

La reserva se realiza mediante un cliente que elige uno de los viajes diseñados por el gestor.

Cada viaje cuenta con dos medios de transporte y con un alojamiento.

El transporte puede ser tanto en avión, como en barco.

## 3. DIAGRAMAS DE SECUENCIAS DE LAS HISTORIAS DE USUARIO

### 3.1 Gestión de usuarios

**3.1.1 Iniciar sesión**

![](https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20secuencias/Iniciar%20sesi%C3%B3n.png)

Para realizar el inicio de sesión en nuestro programa, comprobamos que el id de usuario y la contraseña que han sido introducidas se encuentren en la lista de usuarios del modelo, en caso afirmativo, el usuario consigue iniciar sesión con su cuenta, si no aparece ese id con esa contraseña en la lista de usuarios, mostramos un mensaje de error al intentar iniciar sesión.

**3.1.2 Registrar usuario**

![](https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20secuencias/Registrar%20usuario.png)

Para registrarse, al pulsar el botón "Registrarse", el usuario tendrá que introducir los campos que se le piden en un formulario y en caso de que no deje ninguno vacío y que no haya ningún usuario con el mismo id, ese nuevo usuario se guardará en la lista de usuarios, en caso contrario se mostrará un mensaje de error al proceder al registro.

**3.1.3 Modificar información de usuario**

![](https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20secuencias/Modificar%20informaci%C3%B3n%20usuario.png)

Una vez se haya registrado el usuario y haya introducido sus datos, es posible modificar algunos de ellos si lo desea. Para ello tendrá que pulsar el botón "Modificar mis datos". Le aparecerá una pantalla con los 3 campos que tiene posibilidad de modificar (Id, contraseña y teléfono). Una vez pulse el botón "Confirmar cambios" en la esquina inferior derecha, los cambios se habrán efectuado y guardado.

**3.1.4 Dar de baja al usuario**

![]( https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20secuencias/Dar%20de%20baja%20al%20usuario.png)

Esta función permite eliminar al usuario con el que se ha iniciado sesión de la aplicación. Una vez dado de baja, se eliminará de la Base de Datos y no tendrá más acceso a la aplicación. Si quiere volver a acceder, tendrá que registrarse de nuevo.

### 3.2 Gestión de transportes

La gestión de los transportes es tarea del gestor y por lo tanto, solo podrá tener acceso a estas funciones si se inicia sesión como tal. Estas funciones te permiten añadir, modificar o eliminar transportes de la lista de transportes.

**3.2.1 Añadir transporte.**

![](https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20secuencias/A%C3%B1adir%20transporte.png)

La función añadir transporte te permite añadir a la lista, un transporte determinado. Te da opción a elegir entre barco o avión, una vez seleccionado, el gestor tendrá que introducir el id y la capacidad del transporte deseado. 

**3.2.2 Modificar transporte**

![](https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20secuencias/Modificar%20transporte.png)

Te permite modificar la capacidad del transporte que desees. Para ello, hay que introducir el id del transporte en concreto e introducir la nueva capacidad. En caso de que los campos estén vacíos o el id introducido no coincida con ninguno de la lista, se mostrará mensaje de error. 

**3.2.3 Dar de baja transporte**

![](https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20secuencias/Dar%20de%20baja%20transporte.png)

Dada una lista de transportes, te permite seleccionar el que queremos suprimir y se elimina de la lista.

### 3.3 Gestión de alojamientos

Al igual que en la gestión de transportes, la gestión de alojamientos también es tarea del gestor y por lo tanto, solo podrá tener acceso a estas funciones si se inicia sesión como tal. Estas funciones te permiten añadir, modificar o eliminar alojamientos de la lista de alojamientos.

**3.3.1 Añadir alojamiento**

![](https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20secuencias/DiagramaSecuenciaAnadirAlojamiento%20-%20DSecAnadirAlojamiento.png)

La función añadir alojamiento te permite añadir a la lista, un alojamiento determinado. Para ello el gestor introducirá los datos correspondientes del alojamiento (id, capacidad, dirección, nombre del hotel y ciudad). Si se deja algún campo vacío, el sistema te notificará con un mensaje de error. Para guardar el nuevo alojamiento es necesario pulsar el botón "Añadir alojamiento".

**3.3.2 Eliminar alojamiento**

![](https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20secuencias/DiagramaEliminarAnadirAlojamiento%20-%20DSecEliminarAlojamiento.png)

Dada una lista de alojamientos, te permite seleccionar el que queremos suprimir y se elimina de la lista. Puedes seleccionarlo en la propia tabla pulsando sobre él o bien, seleccionando el alojamiento que se desea suprimir en el desplegable. Para eliminarlo definitivamente, hay que pulsar el botón "Eliminar", y en caso contrario, el botón "Atrás" para volver al menú de gestión de alojamientos. 

**3.3.3 Modificar alojamiento**

![](https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20secuencias/DiagramaSecuenciaModificarAlojamiento%20-%20DSecModificarAlojamiento.png)

Si lo desea, el gestor puede modificar la información de algunos datos de los alojamientos guardados. Para ello, necesita proporcionar el id del alojamiento del que se quiere modificar la información. Hay que tener en cuenta que ningún campo puede estar vacío, y que por lo tanto, en el caso de que no se quieran modificar todos los datos y sólo sean uno o varios en concreto, se debe rellenar la información en los campos que se quieran mantener iguales, con la misma proporcionada anteriormente en estos. En caso de que los campos estén vacíos o el id introducido no coincida con ninguno de la lista, se mostrará mensaje de error. 

### 3.4 Gestión de viajes

La gestión de los viajes es tarea del gestor y es una tarea fundamental en nuestra aplicación ya que vincula los alojamientos y las reservas antes creados. Para acceder a las funciones de la gestión de viajes (diseñar viaje, modificar, eliminar o consultar) es necesario que se inicie sesión como gestor. 

**3.4.1 Diseñar viaje**

![](  https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20secuencias/Dise%C3%B1ar%20viaje.png)

La función de diseñar viaje le permite al gestor crear un nuevo viaje proporcionando un id, eligiendo el alojamiento de los que hay disponibles, el transporte de ida y de vuelta, la capacidad y por supuesto, el precio. Si se deja algún campo vacío o el precio no se introduce en el formato correcto (sólo números), el sistema le notificará con un mensaje de error.


**3.4.2 Modificar viaje**

![](https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20secuencias/Modificar%20viaje.png)

Una vez creados los viajes, es posible modificar algunos datos. Para ello, se debe introducir el id del viaje que deseamos y seleccionamos de los alojamientos y transportes existentes los que queremos modificar. Para guardar los cambios es necesario pulsar el botón de 

**3.4.3 Eliminar viaje**

![](https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20secuencias/Eliminar%20viaje.png)

Dada una lista de viajes, te permite seleccionar el que queremos suprimir y se elimina de la lista. Puedes seleccionarlo en la propia tabla pulsando sobre él o bien, seleccionando el viaje que se desea suprimir en el desplegable. Para eliminarlo definitivamente, hay que pulsar el botón "Eliminar", y en caso contrario, el botón "Atrás" para volver al menú de gestión de viajes. 

**3.4.4 Consultar viaje**

![](https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20secuencias/Consultar%20viaje.png)

Te proporciona una lista dada de viajes para consultar cuántos hay y los datos de cada uno.

### 3.5 Gestión de reservas

**3.5.1 Reservar viaje**

![](https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20secuencias/Reservar%20viaje.png)

Como usuario, se puede reservar un nuevo viaje. Antes, tendrá que elegir entre viajes Low-Cost o viajes VIP, dependiendo del precio que quiera pagar. Según la opción elegida, se le proporciona una lista de viajes acorde con las características. Para reservarlo puede pulsar sobre el deseado en la tabla o bien elegirlo del desplegable situado más abajo. Para que se guarde la elección es necesario pulsar el botón "Reservar viaje".

**3.5.2 Eliminar reserva**

![](https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20secuencias/Cancelar%20reserva.png)

Dada una lista de reservas elegidas por el usuario, te permite seleccionar el que queremos suprimir y se elimina de la lista. Puedes seleccionarlo en la propia tabla pulsando sobre él o bien, seleccionando la reserva que se desea suprimir en el desplegable. Para eliminarla definitivamente, hay que pulsar el botón "Eliminar", y en caso contrario, el botón "Atrás" para volver al menú del usuario. 

**3.5.3 Consultar reservas**

![](https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20secuencias/Consultar%20reservas.png)

Te proporciona una lista dada de las reservas del cliente con el que hemos iniciado sesión, para consultar cuántos tiene y los datos de cada uno.

## 4. DIAGRAMAS DE CLASES DE LOS SUBSISTEMAS

### 4.1 Gestión usuarios

![](https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20clases/DC%20-%20Gesti%C3%B3n%20usuarios.png)

Para la gestión de los usuarios tenemos el usuario con sus datos personales, en el que se guarda su información privada con los métodos correspondientes para obtener esos datos y modificarlos, y operaciones propias que puede realizar el usuario. Cada usuario pertenece a una lista de usuarios en el que se guardan todos los usuarios registrados en un arrayList y con sus métodos respectivos para la gestión de los usuarios.

### 4.2 Gestión transportes

![](https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20clases/DC%20-%20Gesti%C3%B3n%20transportes.png)

Para la gestión de los transportes, tenemos el avión y el barco que heredan de la clase abstracta transporte. Los transportes tienen un id único y una capacidad determinada y dependiendo de su tipo, puede ser un avión o un barco. Cada transporte pertenece a una lista de transportes donde se almacenan todos los transportes que hay en un arrayList, con los métodos correspondientes que permiten realizar acciones sobre la lista y gestionarlo.

### 4.3 Gestión alojamientos

![](https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20clases/DC%20-%20Gesti%C3%B3n%20alojamientos.png)

Para la gestión de los alojamientos, cada alojamiento tiene un id único, una capacidad, la ciudad en la que están, la dirección y el nombre y los métodos para obtener y modificar esta información. Cada alojamiento pertenece a una lista de alojamientos en el que están todos los alojamientos dados de alta en el sistema, y esta lista tiene los métodos necesarios para realizar acciones de gestión.

### 4.4 Gestión viajes

![](https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20clases/DC%20-%20Gesti%C3%B3n%20viajes.png)

En un viaje intervienen el alojamiento (uno), el transporte de ida (uno) y el de vuelta (uno),  las reservas disponibles, el precio del viaje y su id (único). Un viaje puede eliminar reservas si el cliente cancela su reserva y añadir reserva si el cliente realiza una reserva. Cada viaje pertenece a una lista de viajes en que se guardan todos los viajes creados por el gestor en un arrayList, con los métodos propios para llevar a cabo acciones sobre la lista y gestionar los viajes.

### 4.5 Gestión reservas

![](https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20clases/DC%20-%20Gesti%C3%B3n%20reservas.png)

Una reserva tiene un único id, el usuario que la realizó, el viaje al que está asociado y si se puede cancelar. Cada reserva se almacena en una lista de reservas el cual puede realizar una serie de métodos para gestionar las reservas.

## 5. PATRONES DE DISEÑO IMPLEMENTADOS

### 5.1 Patrón Observer

![](https://github.com/alvives/Imalala/blob/main/Patrones%20de%20dise%C3%B1o/Patr%C3%B3n%20Observer.png)

Para implementar el patrón observer, hemos creado una interfaz Observable y Observer (observador). La interfaz Observable la implementa el modelo, el cual contiene un array de observadores, que son las clases gestión alojamientos, gestión viajes, gestión transportes y gestión reservas (view 1). 

Entonces, cada vez que ocurra un cambio que afecta al modelo, el modelo lo notifica a los observadores, y estos ejecutaran el dataUpdate actualizando los correspondientes cambio de forma simultánea en las vistas.

### 5.2 Patrón Estrategia

![](https://github.com/alvives/Imalala/blob/main/Patrones%20de%20dise%C3%B1o/Patr%C3%B3n%20estrategia.png)

Para implementar el patrón estrategia, hemos añadido una interfaz EstrategiaPrecios, la cual tiene un método que devuelve un listado de viajes. Hay dos clases que implementan esta interfaz: EstrategiaPreciosCaros y EstrategiaPreciosBaratos. Por tanto en el momento en el que el usuario decide hacer una reserva, debe elegir entre viajes low-cost o VIP, en función de su elección se crea una de las dos anteriores clases, ejecutando posteriormente su método mostrar viajes y mostrando al usuario los viajes acordes a su elección.

### 5.3 Patrón Singleton

![](https://github.com/alvives/Imalala/blob/main/Patrones%20de%20dise%C3%B1o/Patr%C3%B3n%20Singelton.png)

Hemos implementados el patrón singleton sobre el Gestor, que es el que se encarga de gestionar los viajes, los transportes y los alojamientos. Con esto limitamos que sólo haya una única cuenta gestor en nuestro proyecto que pueda realizar estas acciones y no múltiples cuentas de gestor pues esto podría ocasionar problemas.


