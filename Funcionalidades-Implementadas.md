## 1. Menú principal

EL programa tiene un menú principal que da la opción al usuario de escoger entre el modo incógnito y el modo usuario:

![](https://github.com/valeriaarango/imagenes/blob/main/Captura%20de%20pantalla%20(1).png)


    
**Modo incógnito:** 

  En este modo, el usuario tiene capacidad de acceder a funciones básicas sin tener que iniciar sesión o crear una nueva cuenta; las funcionalidades 
  disponibles en este modo son:
     
   -Lectura de datos de generación eléctrica desde archivos
    
   -Cálculos estadísticos a partir de los datos de generación eléctrica
    
   -Cálculos estadísticos a partir de datos añadidos por el usuario

   AQUÍ debajo, se encuentra parte del código que ofrece al usuario escoger qué operación desea realizar:

     `#include <stdio.h>
      #include <string.h>
      #include <float.h>

      #include "estructuras_de_datos.h"
      #include "sesion_incognito.h"

      int sesionIncognito() {

    printf("\nHas elegido el modo incognito.\n");
    printf("Tienes un accesso solo al menu incognito y no puedes guaardar calculaciones.\n");
    char eleccion;
    generacionElectrica generacionDatos;

    do
    {
        printf("\nEliga una de las opciones (Escriba el numero de la opcion).\n");
        printf("------------------------\n");
        printf("1. Leer los datos\n");
        printf("2. Hacer calculos (es necesario haber leido los datos)\n");
        printf("3. Anadir nuevos datos\n");
        // printf("2. ...\n");
        printf("\"v\" Volver a la ultima pantalla\n");
        printf("\"q\" Salir del programa\n");
        printf("------------------------\n");
        scanf(" %c", &eleccion);
        switch (eleccion)`
  
 **Modo usuario:** 
    En este modo el usuario, puede iniciar sesión o crear una cuenta (con la capacidad de volver a la última pantalla o salir al menú principal);una vez 
    que se ha iniciado sesión, se tiene acceso a funciones adicionales, como:

   -Ayuda con la contraseña(para restablecerla o recordarla)
   -Guardar y cargar sesiones anteriores
   -Visualizar datos específicos
   -Realizar cálculos personalizados(según el usuario) sobre los datos de generación eléctrica
   AQUÍ debajo se encuentra parte del código que incluye las preguntas que hace el programa al usuario tras elegir el modo usuario:

    `#include <stdio.h>

     #include <stdbool.h>

     #include <string.h>

     #include "estructuras_de_datos.h"

     #include "sesion_usuario.h"

    int sesionUsuario(){

    printf("\nHas elegido el modo usuario.\n");

    char eleccion;
    
    do
    {  printf("\nEliga una de las opciones (Escriba el numero de la opcion).\n");
        printf("------------------------\n");
        printf("1. Iniciar una sesion\n");
        printf("2. Crear una cuenta\n");
        printf("\"v\" Volver a la ultima pantalla\n");
        printf("\"q\" Salir del programa\n");
        printf("------------------------\n");
        scanf(" %c", &eleccion);
        switch (eleccion)`  
    
   Después de crear una cuenta o iniciar sesión, el programa te llevará al menú incognito, donde te ofrecerá escoger entre distintas opciones(las que 
    aparecen en la pequeña parte de código en modo incógnito); después dependiendo de la opción que se escoja, te ofrecerá más opciones como cálculos de 
    distintos tipos para un periodo de meses que el usuario desee.

       

## 2. Guía de utilización del programa

 1)Ejecuta el programa y selecciona el modo que desees (usuario o incógnito);

   (a) Si eliges el modo Usuario, puedes optar por iniciar sesión si ya tienes una cuenta o crear una cuenta nueva

   (b) Una vez que hayas iniciado sesión(o bien con una nueva cuenta o bien con una ya existente), podrás acceder a las funcionalidades adicionales 
             del programa en el menú incógnito

 2)Sigue las instrucciones que saldrán en pantalla para realizar las operaciones que quieras, como leer datos, realizar cálculos y visualizar 
       resultados...




## 3. Explicación de las funciones implementadas

   El programa cuenta con las siguientes funciones implementadas

   `menuPrincipal()`: muestra el menú principal y solicita al usuario su elección.

   `sesionUsuario()`: administra las opciones disponibles en el modo usuario, y permite iniciar sesión o crear una cuenta.

   `sesionIncognito()`: gestiona las opciones disponibles en el modo incógnito, y permite leer datos de generación eléctrica y realizar cálculos.

   `lecturaGeneracion(generacionElectrica* generacionDatos)`: lee datos de generación eléctrica desde archivos.

   `calculoDatos(generacionElectrica* generacionDatos)`: realiza cálculos diversos a partir los datos de generación eléctrica.

   `crearCuenta()`: inventa una cuenta nueva, guardando su nombre de usuario y contraseña.

   `iniciarSesion()`: carga los datos ya calculados con un nombre de usuario y contraseña ya existentes.

   `ayudaContrasena()`: en caso de olvidar la contraseña, pide el nombre de usuario, seguidamente lee los datos del usuario, haciendo una pregunta de 
                         seguridad; si la respuesta es correcta, permite al usuario restablecer la contraseña, en cambio si no lo es, no se podrá 
                         restablecer esta.

   `eleccionPreguntaSeguridad(usuario *usuarioNuevo)`: para no perder el acceso a la cuenta, te ofrece escoger y seguidamente responder a una pregunta 
                                                           de seguridad.

   `contrasenaCorrecta(char contrasena[])`: verifica si la contraseña cumple con las condiciones necesarias.


## 4. Ficheros utilizados 

   -`nombreArchivo.txt`: archivo de texto que almacena los datos de los usuarios que se registran; cada línea del archivo contiene el nombre de 
                             usuario y la contraseña.

   -`generacion_por_tecnologias_21_22_puntos_simplificado.csv`: archivo que almacena los datos de la generación eléctrica por tecnologías, estos se 
                                                                           agrupan por meses de los años 2021 y 2022 y por tipos de tecnologías.


   El programa usa funciones de lectura y escritura, para acceder a los datos que almacenan los ficheros; así, se usaran estos para operaciones que el 
     usuario desee

   



   



     
