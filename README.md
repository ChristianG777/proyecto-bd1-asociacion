# Sistema de Gestión de Asociación

Materia: Bases de Datos | Periodo: 2025-2 | Estado: Completado (entrega académica)

## Equipo de trabajo

Confirma los nombres y perfiles de los participantes en el informe del curso antes de publicar créditos adicionales.

## Capturas / Demo

![Vista principal](docs/screenshots/pantalla-principal.jpg)

[Ver todas las capturas](docs/screenshots/)

## Funcionalidad

- [x] Registro de miembros. [Commit](https://github.com/ChristianG777/proyecto-bd1-asociacion/commit/899d0678f44ba6287b307cceb4bac78baff20818)
- [x] Pago de membresías. [Commit](https://github.com/ChristianG777/proyecto-bd1-asociacion/commit/899d0678f44ba6287b307cceb4bac78baff20818)
- [x] Importación desde Excel. [Commit](https://github.com/ChristianG777/proyecto-bd1-asociacion/commit/899d0678f44ba6287b307cceb4bac78baff20818)

## Tecnologías

Java Swing | Maven | PostgreSQL | Apache POI

## Ejecución

Instala PostgreSQL, Maven y JDK 25 según el compilador configurado en el pom.xml. Crea la base proyecto_bd1, aplica el DDL y los scripts de funciones y triggers de database/ y revisa los parámetros de conexión local de DB.java antes de arrancar.

Clona el repositorio antes de ejecutar los pasos anteriores.

```powershell
git clone https://github.com/ChristianG777/proyecto-bd1-asociacion.git
Set-Location "proyecto-bd1-asociacion"
```

```powershell
Set-Location "App/Codigo Java Final"
mvn clean compile
mvn exec:java "-Dexec.mainClass=org.asociacion.App"
```

## Métricas de Progreso

| Indicador | Valor |
| --- | --- |
| Commits totales en la rama de trabajo | 4, con esta actualización |
| Issues cerrados / PR fusionados | Consultar [Issues](https://github.com/ChristianG777/proyecto-bd1-asociacion/issues?q=is%3Aissue+is%3Aclosed) y [PR fusionados](https://github.com/ChristianG777/proyecto-bd1-asociacion/pulls?q=is%3Apr+is%3Amerged) |
| Cobertura de pruebas | Sin medir |
| Última actualización | 2026-12-09 |

El conteo parte del [historial de main](https://github.com/ChristianG777/proyecto-bd1-asociacion/commits/eedef9314bea58b235add7e9a2ab7e65aa9b6958).

## Reflexión y Aprendizajes

Los procedimientos de PostgreSQL concentran operaciones sobre membresías y pagos, mientras Swing gestiona la interacción. Conviene probar los errores de conexión y validar la importación de hojas con datos incompletos antes de registrar filas.

## Documentación original

### Sistema de Gestión - Asociación (Base de Datos 1)

Este proyecto consiste en el diseño, implementación y desarrollo de una base de datos relacional junto con una interfaz gráfica en Java para la gestión de miembros, membresías, pagos y contratos de una asociación.

##  Estructura del Repositorio

* **`database/`**: Scripts SQL divididos en DDL (tablas y vistas) y lógica ejecutable (funciones y triggers).
* **`App/`**: Código fuente de la aplicación Swing/Java con gestión de dependencias vía Maven.
* **`docs/`**: Documentación técnica, asignaciones e informes.
* **`docs/screenshots/`**: Evidencias del funcionamiento de la interfaz.
