## Pre requisitos:

* Python 3.6
* Git version 2.17
* virtualenvwrapper `$ pip install virtualenvwrapper` https://virtualenvwrapper.readthedocs.io/en/latest/ 

## Instalación

1. Clonar el proyecto clonar o projeto
    ```
    git clone https://github.com/dgb-sistemas/biblat-manager.git
    ```
2. Crear un virtualevn: 
   ```
   mkvirtualenv biblat-manager
   ```
3. Instalar las dependencias: 
   ```
   pip install -r requirements.txt
   ```
4. Crear las variables de entorno
   ```
   export FLASK_APP=biblat_manager.app
   export BIBLAT_CONFIG=development
   ```
5. Compilar los mensajes de las traducciones
   ```
   flask compile_messages
   ```
   **Nota**: El comando se ejecuta dentro del directorio biblat-manager

6. Iniciar el servicio y acceder a http://localhost:5000
   ```
   flask run
   ```
   **Nota**: El comando se ejecuta dentro del directorio biblat-manager 