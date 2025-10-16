# Taller 2 (Laboratorio): Configuración de uso de Git y GitHub

## Actividades

En el presente repositorio realizar la siguientes tareas:

1. Clonar (git clone) el repositorio en sus máquinas personales; usar git-bash

<img width="734" height="381" alt="image" src="https://github.com/user-attachments/assets/5871939a-d35b-4712-b44b-8ddda71f2080" />

2. Crear un proyecto con el **IDE de programación Netbeans**, llamado **proyecto01**, el proyecto debe **ser ubicado en la carpeta** creada mediante el proceso de clonación.}

<img width="338" height="157" alt="image" src="https://github.com/user-attachments/assets/1be8cff3-8d3f-4446-856b-146a4a475f90" />


3. En la clase Java (.java) creada mediante el proyecto de Netbeans, agregar el siguiente texto, **dentro del método main**, para que se presente dicha información al ejecutar el programa:

```
Ejemplo básico de Java
Versionado a través de Git
Manejado desde GitHub
```
  Recuerde usar la sentencia

```java
System.out.println("Ejemplo básico de Java Versionado a través de Git Manejado desde GitHub");

```
<img width="1161" height="556" alt="image" src="https://github.com/user-attachments/assets/bb140e67-4efd-44c8-a8fc-10f97106f4c3" />


4. Regresar al git-bash (verificar que estemos dentro de la carpeta clonada, pwd)
5. Ejecutar el comando

```
git status
```
Analizar la salida en consola


<img width="722" height="285" alt="image" src="https://github.com/user-attachments/assets/6c1488f8-7c9e-4968-84d4-3332a695ef1e" />


6. Ejecutar el comando

```
git add .
```

<img width="755" height="337" alt="image" src="https://github.com/user-attachments/assets/dd9dd296-2c35-4ffc-8e07-715c85451a27" />




7. Ejecutar el comando

```

git commit -a -m "primer commit"
```


8. Ejecutar el comando


<img width="753" height="242" alt="image" src="https://github.com/user-attachments/assets/11e638c2-4ae8-4820-b512-d3232feddd95" />


git push
```
Es posible que deba usar el proceso de autenticación con el token (creado previamente)

<img width="744" height="194" alt="image" src="https://github.com/user-attachments/assets/6b2efa66-39b6-4ee0-97d9-5a3db49e3d5e" />




9. Verificar que el repositorio en su cuenta de GitHub esté actualizado; en caso de no estar actualizado, **debe revisar los casos previos**.

10. Regresar al IDE Netbeans, en su máquina persona y modificar la clase de Java creada en el proyecto de Netbeans, con el siguiente texto, para que se muestre cuando se ejecute el programa:

```
Ejemplo de Java
Manejado desde GitHub
Versionado a través de Git
Creado por <ubicar su usuario de github>
```

<img width="1159" height="777" alt="image" src="https://github.com/user-attachments/assets/ca375b9f-1fd6-48bf-8981-65df2284475f" />


11. Ejecutar el comando

```
git add .
```

<img width="753" height="82" alt="image" src="https://github.com/user-attachments/assets/b2319670-5fcb-4a35-a8bc-d35c720b5f08" />



En esta **circunstacia el comando git add sería opcional**; pues, no hay archivos nuevos que gestionar, solo archivos modificados.

12. Ejecutar el comando

```
git commit -a -m "segundo commit"
```


<img width="744" height="125" alt="image" src="https://github.com/user-attachments/assets/44c5a9f6-517c-41db-8130-9e199e8a1fce" />


13. Ejecutar el comando

```
git push
```

<img width="740" height="230" alt="image" src="https://github.com/user-attachments/assets/aba11b8a-fc25-4737-afe0-b60f8d76c876" />


14. Verificar que el repositorio en su cuenta de github esté actualizado.


<img width="1140" height="115" alt="image" src="https://github.com/user-attachments/assets/43331116-50d7-44f4-9f66-915234066138" />


15. Crear un proyecto con el **IDE de programación Netbeans**, llamado proyecto02, el proyecto debe ser ubicado en la carpeta creada mediante el proceso de clonación.

<img width="240" height="130" alt="image" src="https://github.com/user-attachments/assets/e63641f9-e38a-45c0-9459-3fc0de695041" />


16. En la clase de Java creada mediante el proyecto de Netbeans, agregar el siguiente texto, para que se presente al ejecutar el programa:

```
Ejemplo dos básico de Java
Versionado a través de Git
Manejado desde GitHub
Además se usar GitHubClassroom
```
<img width="1088" height="709" alt="image" src="https://github.com/user-attachments/assets/611d5666-6005-4474-bb40-8050c05b0ab1" />



17. Regresar al git-bash (verificar que estemos dentro de la carpeta clonada)
18. Ejecutar el comando

```
git status
```
<img width="744" height="316" alt="image" src="https://github.com/user-attachments/assets/3d3029a5-299c-434d-bde6-a371f5a4901f" />


Analizar la salida en consola

19. Ejecutar el comando

```
git add .
``

<img width="750" height="74" alt="image" src="https://github.com/user-attachments/assets/69b66bdc-63a4-4c22-8056-1fac5f4eb3c5" />
`



20. Ejecutar el comando

```
git commit -a -m "tercer commit, trabajando con Git y GitHubClassroom"
```
<img width="737" height="277" alt="image" src="https://github.com/user-attachments/assets/56bf9137-2b18-4200-8489-e1b9102f8066" />



21. Ejecutar el comando

```
git push
```
<img width="757" height="227" alt="image" src="https://github.com/user-attachments/assets/bb11c8d5-0237-456d-9447-e457a7e6995e" />


22. Verificar que el repositorio en su cuenta de **GitHub** esté actualizado.


<img width="429" height="297" alt="image" src="https://github.com/user-attachments/assets/59d66e8c-f49a-411e-adec-8e29caef6d82" />



23. Simular un cambio remoto, para ello se generará un cambio directo en la plataforma GitHub

* Localiza el archivo README.md
* Haz clic en el ícono de edición (lápiz) para modificar el archivo directamente en GitHub.
* Agrega una línea de texto simple, como:

```md
# Cambio en GitHub
* Este cambio fue hecho directamente en GitHub
```
* Haz Commit del cambio directamente en la interfaz web de GitHub (usando el botón "Commit changes")
* **Atención**: El repositorio en GitHub tiene un commit que tu máquina local aún no tiene.

<img width="966" height="420" alt="image" src="https://github.com/user-attachments/assets/3b633937-e13d-4334-b616-a45acd0bccc0" />


24. Sincronizar cambios a la Máquina Local (Usando git pull)
* Regresar a Git-Bash en tu máquina local (dentro de la carpeta clonada)
* Analizar la salida en consola: Git mostrará que ha descargado un commit y ha fusionado (merged) los cambios en tu rama local.

25. Verificar la integración del Cambio

<img width="1481" height="916" alt="image" src="https://github.com/user-attachments/assets/d4109924-3ec3-48d8-8af0-b6b74f30e8d2" />

* Abrir el archivo README.md y verificar que la línea que agregaste en GitHub
# Cambio en GitHub




* Este cambio fue hecho directamente en GitHub
