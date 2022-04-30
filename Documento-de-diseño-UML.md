## 1. ARQUITECTURA

Para implementar el MVC en nuestro proyecto, hemos añadido tres nuevos tipos de clases: un modelo, en el que tenemos como atributos las clases que hemos creado para el programa; un controlador en el que se incluye el modelo creado, junto con todas las vistas que muestran las opciones que el usuario puede realizar. En cuanto al tipo de MVC que hemos implementado, hemos utilizado la variante activa ya que el programa responde a las entradas del usuario que se puedan producir durante la ejecución del programa, modificando las vistas correspondientes.

![](https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20secuencias/mvc.png)

En cuanto a la estructura del programa, dentro del model tenemos los siguientes atributos: una lista de usuarios en la que nada más ejecutar el programa se cargan los datos de nuestra base de datos (en txt), en esta lista guardamos información de los usuarios que se hayan registrado en el sistema, también tenemos una lista de transportes y de alojamientos mediante las cuales el gestor podrá crear viajes seleccionando dos transportes y un alojamiento, una lista de viajes, donde se guardan los datos de los viajes que han sido creados, y por último, tenemos una lista de reservas, donde se guarda el identificador del usuario y del viaje que ha sido reservado por ese usuario.

## 2. DIAGRAMA DE DOMINIO

![](https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20dominio.PNG)

Diagrama de clases de todo el sistema

Todo cliente tiene unos datos personales. No puede haber datos personales sin cliente. Así mismo, no se es cliente hasta que se realiza una reserva.

La reserva se realiza mediante un cliente que elige uno de los viajes diseñados por el gestor.

Cada viaje cuenta con dos medios de transporte y con un alojamiento.

El transporte puede ser tanto en avión, como en barco.

## 3. DIAGRAMAS DE SECUENCIAS DE LAS HISTORIAS DE USUARIO

### 3.1 Gestión de usuarios

**3.1.1 Iniciar sesión**

![](https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20secuencias/Iniciar%20sesi%C3%B3n.png)

**3.1.2 Registrar usuario**

![](https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20secuencias/Registrar%20usuario.png)

**3.1.3 Modificar información de usuario**

![](https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20secuencias/Modificar%20informaci%C3%B3n%20usuario.png)

**3.1.3 Dar de baja al usuario**

![]( https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20secuencias/Dar%20de%20baja%20al%20usuario.png)

### 3.2 Gestión de transportes

**3.2.1 Añadir transporte.**

![](https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20secuencias/A%C3%B1adir%20transporte.png)

**3.2.2 Modificar transporte**

![](https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20secuencias/Modificar%20transporte.png)

**3.2.3 Dar de baja transporte**

![](https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20secuencias/Dar%20de%20baja%20transporte.png)

### 3.3 Gestión de viajes

**3.3.1 Diseñar viaje**

![](  https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20secuencias/Dise%C3%B1ar%20viaje.png)

**3.3.2 Modificar viaje**

![](https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20secuencias/Modificar%20viaje.png)

**3.3.3 Eliminar viaje**

![](https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20secuencias/Eliminar%20viaje.png)

**3.3.4 Consultar viaje**

![](https://github.com/alvives/Imalala/blob/main/Diagrama%20de%20secuencias/Consultar%20viaje.png)





