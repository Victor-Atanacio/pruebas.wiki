# **_Reporte Primer Programa y Repositorio de Git_**

Lo primero que tenemos que a hacer es crear nuestras carpetas donde se encontrara nuestros trabajos en este caso crearemos dos carpetas una **llamada POO** y otra **llamada Programas**, para crear carpetas desde terminal usaremos **_mkdir_** una vez creada nuestra carpeta entraremos a ella con el comado **_cd_**.

Una vez que entremos a la carpeta de Programas, usaremos el siguiente comando lo que a hace es mostrarnos un archivo donde podremos trabajar para crear un programa en java

![Captura de pantalla 2025-05-13 213433](https://github.com/user-attachments/assets/05ca7f87-76d8-4fb3-8624-386786364214)

Un vez que se creo el archivo para poder escribir en el tenemos que dar clic a la letra **i** de nuestro teclado esto sirve para poder escribir en el archivo dentro del archivo vamos a escribir lo siguiente

![image](https://github.com/user-attachments/assets/792cfbd3-bc6b-4d29-9ac5-0404159cf110)

Después para guardar los cambios primero tenemos que usar la tecla **ESC** después escribir **_:wq_**

![image](https://github.com/user-attachments/assets/34b21e5f-2caf-4f1e-b336-97f2c6b2f297)

Para mostrar el contenido de el archivo de vemos usar el siguiente comando **_java NombreDelArchivo.java_**

![image](https://github.com/user-attachments/assets/ca793b07-2c9d-4c52-a990-110fa521aeb4)

# _CONFIGURACIÓN DE GIT_

Para configurar GIT tenemos que poner estos comanos en nuestra terminal, el primero es el nombre del usuario de GitHup y lo segundo es es poner el correo electronico de nuestra cuenta y para verificar que todo este correcto vamos a poner el comando **git config --global --list** y se mostrara nuestro usuario y correo de nuestra cuenta de GitHup

![WhatsApp Image 2025-05-14 at 5 21 02 PM](https://github.com/user-attachments/assets/f5c46e13-e624-443c-886b-1e58382e4a43)

Después vamos a la carpeta que creamos anteriomente de **POO** una vez que estemos ahi vamos a utilizar el siguiente comando

![Captura de pantalla 2025-05-13 221712](https://github.com/user-attachments/assets/fff125f9-8765-4c3e-b303-9a618958c78b)

Esto lo que hace es crear una carpeta git para que podamos trabajar, para poder visualizar la carpeta usaremos el siguiente comando **ls -a** y así nos debe de salir

![Captura de pantalla 2025-05-13 222839](https://github.com/user-attachments/assets/0328a3a6-d625-453d-810b-045ab751b374)

La cuando usamos el comando de git init la carpeta de POO se mostrara como **master** en está parte le podemos dejar el mismo nombre o se lo podemos cambiar a **main** con el siguiente comando **_git branch -m master main_**

![Captura de pantalla 2025-05-13 222805](https://github.com/user-attachments/assets/70c7c6cc-f8f8-4029-bc88-35db43eeba4f)

Usaremos los siguientes comando en git 

**git status** :  Sirve para mostrar el estado actual del repositorio.
**git add .** : Sirve para agregar archivos poder hacer el commit. 
**git commit** : Sirve para guardar los cambios.

![Captura de pantalla 2025-05-13 224008](https://github.com/user-attachments/assets/174f4c7f-45a9-48c3-a144-6e544a139f03)

![Captura de pantalla 2025-05-13 224018](https://github.com/user-attachments/assets/5ab4fa8b-25c6-4a1b-84b4-7b12833c5b0b)

![Captura de pantalla 2025-05-13 224026](https://github.com/user-attachments/assets/688f9acb-5ed0-4539-ad68-0d178ba1e394)

![Captura de pantalla 2025-05-13 224031](https://github.com/user-attachments/assets/bf9ef43e-2699-4977-9eb8-d5b6d0aac036)

Para poder ignorar archivos o carpetas tenemos que que crear un archivo con el siguiente comando **vim .gitignore**

![Captura de pantalla 2025-05-13 230149](https://github.com/user-attachments/assets/76e25490-13f4-4ef5-ba84-48efdd6d308c)

Dentro de este documento tenemos que poner los archivos que queremos ignorar o carpetas

![image](https://github.com/user-attachments/assets/18df1f70-4dcf-4dd7-9c8e-0e840292f417)

Agregamos el archivo para hacer el commit 

![Captura de pantalla 2025-05-13 230211](https://github.com/user-attachments/assets/82bacafc-dae7-42e9-b641-6decadd24e72)
 
Luego hacemos el commit le pondremos **git commit -m "Prueba ignorar carpeta"**

Para conectar con GitHup

usaremos los siguientes comandos 

git remote add origin https://github.com/Victor-Atanacio/**AQUI_VA_EL_NOMBRE_DE_NUESTRO_DIRECTORIO**.git
En mi caso es:  
git remote add origin https://github.com/Victor-Atanacio/**PruebaLaptop**.git

Este comando lo que a hace es que iniciemos sesión en nuestro GITHUP y se nos subira nuestra carpeta que hicimos

**git push origin mai**

![image](https://github.com/user-attachments/assets/b20822ec-e66c-468a-b4a4-2edd33a80909)

















