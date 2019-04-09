# Índice

* [Preámbulo](#preambulo)
* [Objetivos](#objetivos)
* [Alcance 0: Gestión del proyecto](#alcance-0:-Gestión-del-proyecto)
* [Alcance 1: Crea un arreglo de objetos "tours](#alcance-1)
* [Alcance 2: Crea una variable "usuario"](#alcance-2)
* [Alcance 3: Crea una variable "usuario"](#alcance-3)
* [Alcance 4: Crea una variable "usuario"](#alcance-4)
* [Alcance 5: Crea una variable "usuario"](#alcance-5)

## Preámbulo

Nuestro equipo empieza a conseguir los primeros tours para nuestra plataforma.

Decididos en nuestro equipo de desarrollo, empezamos a construir la funcionalidad sobre la búsqueda de tours a partir de la lista con la información de los tours.

## Objetivos

Crearemos un programa que busque tours alrededor del mundo.

## ALCANCE 0: Gestión del proyecto

Dentro de nuestro **GitHub Project**, moveremos nuestra historia de usuario:

"Como cliente quiero buscar un destino para agendar un viaje".

Dentro, creamos un issue que vincularemos con un "commit".

## ALCANCE 1: Diseña el arreglo de objetos "tours"

* Crea un archivo llamado `tours.js`
  
* Crea una constante `tours` y asígnale un arreglo de objetos que cumpla con las siguientes propiedades:

```javascript
id: Number
titulo: String
operador: String
tipoDeTour: String
visitas: Array
acomodacionIncluida: Boolean,
transporteIncluido: true,
edadMinimaRequerida: Number,
requisitos: Object
    - depositoUSD: Number,
    - seguroDeViaje: Boolean
duracionTour: Number,
opiniones: null,
calificacion: null,
precioUSD: null,
fechasDisponibles: Object,
    - "[Año específico]": Object
        - "[Fecha específica]": Object
            - asientosDisponibles: Number,
            - asientosReservados: Number
```

Colocamos a continuación el primer tour con el primer país para que puedas guiarte.

Deberás crear tres países (MEX, GUA, COL) y cada uno deberá incluir 3 `fechasDisponibles`.

```javascript
const tours = [
    {
        MEX: {
            tours: [
                {// Tour 001
                    id: 001,
                    titulo: "México Desconectado",
                    operador: "Viajeros x el mundo",
                    tipoDeTour: "Tour en Grupo",
                    visitas: ["Puebla", "Ciudad de México, Chiapas"],
                    acomodacionIncluida: true,
                    transporteIncluido: true,
                    edadMinimaRequerida: 21,
                    requisitos: {
                        depositoUSD: 400,
                        seguroDeViaje: true
                    },
                    duracionTour: 15,
                    opiniones: null,
                    calificacion: null,
                    precioUSD: 1181,
                    fechasDisponibles: {
                        2019: {
                            "001-30Marzo": {
                                asientosDisponibles: 15,
                                asientosReservados: 4
                            },
                            "002-02Abril": {
                                asientosDisponibles: 15,
                                asientosReservados: 6
                            },
                            "003-25Abril": {
                                asientosDisponibles: 15,
                                asientosReservados: 1
                            }
                        }
                    }
                }
                ...
```

* Al final de tu archivo, recuerda exportarlo con `module.exports` para abrir disponibilidad de importación.

## ALCANCE 2. Crea una variable de usuario en `index.js`

* Crea un archivo llamado `index.js`

* Importa `tours.js` al inicio con `require`

* Crea una variable `const` con un objeto que incluya los datos del usuario, con las siguientes propiedades:

```javascript
const usuario = {
    nick: "mikenieva",
    nombre: "Miguel",
    apellido: "Nieva"
}
```

## ALCANCE 3. Crea una función "searchTours"

* Crea una función en una constante llamada `searchTours`.

Contendrá como parámetros:

    - `toursArray`. Un arreglo de objetos que contenga países con sus tours.

    - `countryString`. Un `string` que incluya la clave del país.

Y deberá retornar:

    - Un arreglo de objetos con los tours de ese país en específico.

Dejando como estructura:

```javascript
const searchTours = (toursArray, countryString) => {
    // Aquí tu objetivo será que, dado los dos datos recibidos, busques los tours y retornes un arreglo de objetos con los tours de ese país en específico.
}

buscarToursPorPais(tours, "MEX")
// =>   [
//          {
//              tour1  
//          },
//          {
//              tour2
//          },
//          {
//              tour3
//          }
//      ]

```

## ALCANCE 4. Realiza un console.log() donde indiques el nombre del usuario y cuántos tours tiene Colombia (COL)

```shell
console.log(`USUARIO encontró X tours en Colombia `)
```