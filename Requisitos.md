# Indice
## Modelo de dominio ([link](#modelo))

## Versiones ([link](#versiones))
1. [Versión Básica](#basica)
> * [release/v1.0](#release/v1.0)
> * [release/v1.1](#release/v1.1)

2. [Versión Básica Ampliada](#ampliada) (FIXME)
_Los diagramas no se corresponden con la realidad, la herramienta está indisponible_
> * [release/v2.0](#release/v2.0)
> * [release/v2.1](#release/v2.1)
> * [release/v2.2](#release/v2.2)

3. [Versión Avanzada](#avanzada) (FIXME)
_Los diagramas no se corresponden con la realidad, la herramienta está indisponible_
> * [release/v3.0](#release/v3.0)
> * [release/v3.1](#release/v3.1)
> * [release/v3.2](#release/v3.2)
***

# <a name="modelo">Modelo de dominio
![Domain model](https://github.com/manupuchades/urjc-adcs/blob/master/docs/modelo_de_dominio.png)

***

# <a name="versiones">Versiones
## <a name="basica">Básica
**Descripción:** El jugador trata de descubrir el código secreto establecido aleatoriamente por la máquina mediante una serie de intentos. La partida finaliza cuando el jugador acierta el código, o cuando el tablero está completo. El jugador puede entonces iniciar otra partida o salir del juego. El tamaño del código, los colores de las fichas y el número de intentos son fijos.

* ### <a name="release/v1.0">release/v1.0
**Descripción:** Implementación de la funcionalidad básica.

`Diagrama de actores y casos de uso`

![Use Case Diagram v1.0](https://github.com/manupuchades/urjc-adcs/blob/release/v1.0/docs/use-case-diagram.png)

`Diagrama de actividad`

![Activity Diagram v1.0](https://github.com/manupuchades/urjc-adcs/blob/release/v1.0/docs/activity-diagram.png)

* ### <a name="release/v1.1">release/v1.1
**Descripción:** Reestructuración del código, sin cambios en la funcionalidad. (ver [Versiones](https://github.com/manupuchades/urjc-adcs/wiki/Versiones))

`Diagrama de actores y casos de uso`

![Use Case Diagram v1.0](https://github.com/manupuchades/urjc-adcs/blob/release/v1.1/docs/use-case-diagram.png)

`Diagrama de actividad`

![Activity Diagram v1.0](https://github.com/manupuchades/urjc-adcs/blob/release/v1.1/docs/activity-diagram.png)

## <a name="ampliada">Básica ampliada
**Descripción:** Al iniciar la partida se plantea al jugador si desea que los participantes sean usuarios o máquinas.
* ### <a name="release/v2.0">release/v2.0
**Descripción:** El jugador determina al inicio de la partida si el código secreto es generado por la máquina o por un usuario.

`Diagrama de actores y casos de uso`

![Use Case Diagram v2.0](https://github.com/manupuchades/urjc-adcs/blob/release/v2.0/docs/use-case-diagram.png)

`Diagrama de actividad`

![Activity Diagram v2.0](https://github.com/manupuchades/urjc-adcs/blob/release/v2.0/docs/activity-diagram.png)

* ### <a name="release/v2.1">release/v2.1
**Descripción:** El jugador determina al inicio de la partida si los intentos son generados por la máquina o por un usuario.

`Diagrama de actores y casos de uso`

![Use Case Diagram v2.0](https://github.com/manupuchades/urjc-adcs/blob/release/v2.1/docs/use-case-diagram.png)

`Diagrama de actividad`

![Activity Diagram v2.0](https://github.com/manupuchades/urjc-adcs/blob/release/v2.1/docs/activity-diagram.png)

* ### <a name="release/v2.2">release/v2.2
**Descripción:** Reestructuración del código, sin cambios en la funcionalidad. (ver [Versiones](https://github.com/manupuchades/urjc-adcs/wiki/Versiones))

`Diagrama de actores y casos de uso`

![Use Case Diagram v2.2](https://github.com/manupuchades/urjc-adcs/blob/release/v2.2/docs/use-case-diagram.png)

`Diagrama de actividad`

![Activity Diagram v2.2](https://github.com/manupuchades/urjc-adcs/blob/release/v2.2/docs/activity-diagram.png)

## <a name="avanzada">Avanzada
**Descripción:** El jugador puede deshacer y rehacer movimientos efectuados previamente.
* ### <a name="release/v3.0">release/v3.0
**Descripción:** Versión internacionalizada. Los mensajes de la aplicación han sido extraidos a ficheros de propiedades externos.

`Diagrama de actores y casos de uso`

![Use Case Diagram v3.0](https://github.com/manupuchades/urjc-adcs/blob/release/v3.0/docs/use-case-diagram.png)

`Diagrama de actividad`

![Activity Diagram v3.0](https://github.com/manupuchades/urjc-adcs/blob/release/v3.0/docs/activity-diagram.png)

* ### <a name="release/v3.1">release/v3.1
**Descripción:** El jugador tiene la posibilidad de deshacer movimientos realizados, o rehacer un movimiento deshecho previamente.

`Diagrama de actores y casos de uso`

![Use Case Diagram v3.0](https://github.com/manupuchades/urjc-adcs/blob/release/v3.1/docs/use-case-diagram.png)

`Diagrama de actividad`

![Activity Diagram v3.0](https://github.com/manupuchades/urjc-adcs/blob/release/v3.1/docs/activity-diagram.png)

* ### <a name="release/v3.2">release/v3.2
**Descripción:** Reestructuración del código, sin cambios en la funcionalidad. (ver [Versiones](https://github.com/manupuchades/urjc-adcs/wiki/Versiones))

`Diagrama de actores y casos de uso`

![Use Case Diagram v3.2](https://github.com/manupuchades/urjc-adcs/blob/release/v3.2/docs/use-case-diagram.png)

`Diagrama de actividad`

![Activity Diagram v3.2](https://github.com/manupuchades/urjc-adcs/blob/release/v3.2/docs/activity-diagram.png)
