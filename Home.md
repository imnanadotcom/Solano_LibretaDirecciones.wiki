
***
# Proyecto - Aplicación de consola "Libreta de Direcciones"
## Sección A - Descripción
Este sistema de consola es un programa de libreta de direcciones que permite realizar operaciones como agregar, buscar y eliminar, además de permitir entradas desde un archivo de texto. 
### A.1) Estado del sistema
Los registros se pueden agregar, eliminar, buscar por apellido, mostrarse en orden alfabético y agregar entradas desde un txt. Todas las funcionalidades principales están implementadas y funcionan según las pruebas proporcionadas. 
### A.2) Lista de clases
* **AddressBook:** Gestiona la lista de entradas. Permite agregar, eliminar, buscar y mostrar las entradas. Para almacenar las direcciones hace uso de una lista.
* **AddressEntry:** Representa una entrada de dirección individual con atributos como nombre, apellido, calle, ciudad, estado, código postal, número de teléfono y dirección de correo electrónico.
* **AddressBookApplication:** El método main inicializa el sistema. 
* **Menu:** Proporciona la interfaz para interactuar con el sistema. Se hace uso del bucle while para manejar las entradas del usuario y las distintas opciones implementan los métodos de AddressBook. 
* **AddressBookTest:** Contiene pruebas unitarias con JUnit para la clase AddressBook.
* **AddressEntryTest:** Contiene pruebas unitarias con JUnit para la clase AddressEntry.
* **AddressBookApplication: **Contiene pruebas unitarias con JUnit para la clase AddressBook.
* **MenuTest:** Contiene pruebas unitarias con JUnit para la clase Menu.
## Sección B - URL de JavaDoc
https://addressbook.demos.mx/address/data/package-summary.html 
## Sección C - UML/Diseños
### C.1) Diagrama UML
![UML Diagram](https://github.com/imnanadotcom/Solano_LibretaDirecciones/assets/126527776/55f4d440-2dea-4eec-90f1-d463aaad0b0e)
## Sección D - Capturas de pantalla del sistema
### D.1) Evidencia 1: 
Leer entradas del archivo de datos seguidas de Mostrar
listado. El archivo de datos debe contener un mínimo de 2 direcciones. Incluir
captura de pantalla de salida y también mostrar el contenido correspondiente
del archivo de datos.
![image](https://github.com/imnanadotcom/Solano_LibretaDirecciones/assets/126527776/3c354149-fb7e-407e-a2ad-fd5ea65a3f72)
![image](https://github.com/imnanadotcom/Solano_LibretaDirecciones/assets/126527776/9e8a7b8f-03c4-4ceb-ac75-6225c2dd2108)
### D.2) Evidencia 2:
inmediatamente después de D.1, agregue un nuevo objeto AddressEntry seguido de un mostrar el resultado de un nuevo listado en consola.  
![image](https://github.com/imnanadotcom/Solano_LibretaDirecciones/assets/126527776/e6b4aa0f-8b4a-4941-8bc1-96d87c74fa1e)
![image](https://github.com/imnanadotcom/Solano_LibretaDirecciones/assets/126527776/7c8590f8-3cc4-462a-a501-9325bfa6c5ce)
### D.3) Evidencia 3: 
Inmediatamente después de D.2 hacer una eliminación de
una entrada seguida de un mostrar listado
![image](https://github.com/imnanadotcom/Solano_LibretaDirecciones/assets/126527776/cfe156c6-173d-4014-88bf-39cec3f0b072)
![image](https://github.com/imnanadotcom/Solano_LibretaDirecciones/assets/126527776/f17850ba-d0ff-4572-b088-fc724321f37f)
### D.4) Evidencia 4: 
Inmediatamente siguiendo D.3 hago una búsqueda usando
una entrada que debería recuperar al menos una entrada. Ahora haga una
búsqueda usando una entrada que no debería recuperar ninguna entrada.
![image](https://github.com/imnanadotcom/Solano_LibretaDirecciones/assets/126527776/c31e61ef-eca3-49a8-9fc2-9a17ee6da2b1)
![image](https://github.com/imnanadotcom/Solano_LibretaDirecciones/assets/126527776/51fb17eb-2a21-471b-bc21-044b3f9c9023)
## Extra
![image](https://github.com/imnanadotcom/Solano_LibretaDirecciones/assets/126527776/f3c31c3e-844a-4b14-b050-b0bbbf7548ea)
## Sección E - Historial de Commits
![Captura de pantalla 2024-06-02 212730](https://github.com/imnanadotcom/Solano_LibretaDirecciones/assets/126527776/9e73e0be-84d0-40ae-b0fc-d2380eeef443)
![Captura de pantalla 2024-06-02 212740](https://github.com/imnanadotcom/Solano_LibretaDirecciones/assets/126527776/f14a31cd-0f1a-4614-a4e9-e50c72f7fe80)
![Captura de pantalla 2024-06-02 212746](https://github.com/imnanadotcom/Solano_LibretaDirecciones/assets/126527776/9f88f719-ea09-463a-98be-8f8f8e944d46)


