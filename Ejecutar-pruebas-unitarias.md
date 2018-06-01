## Prerequisitos

* [Configuración e instalación](https://github.com/dgb-sistemas/biblat-manager/wiki/Configuraci%C3%B3n-e-instalaci%C3%B3n)

## Pruebas unitarias
1. Crear las variables de entorno
```
export FLASK_APP=biblat_manager.app
export BIBLAT_CONFIG=testing
```
2. Ejecutar pruebas unitarias: `flask test` o `flask test --coverage` para obtener el informe de cobertura.