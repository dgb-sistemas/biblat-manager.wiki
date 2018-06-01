## Pre requisitos:

* Python 3.6
* Git version 2.17
* virtualenvwrapper `$ pip install virtualenvwrapper` https://virtualenvwrapper.readthedocs.io/en/latest/ 

## Instalación

1. Clonar el proyecto clonar o projeto: `git clone https://github.com/dgb-sistemas/biblat-manager.git`
2. Crear un virtualevn: `mkvirtualenv biblat-manager`
3. Instalar las dependencias: `pip install -r requirements.txt`
4. Crear las variables de entorno
```
export FLASK_APP=biblat_manager.app
export BIBLAT_CONFIG=development
```
5. Iniciar el servicio: `flask run` (El comando se ejecuta dentro del directorio biblat-manager) y acceder a http://localhost:5000