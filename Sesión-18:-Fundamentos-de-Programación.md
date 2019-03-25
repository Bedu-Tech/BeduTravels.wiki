## Índice

* [Preámbulo](#preambulo)
* [Objetivos](#objetivo)
* [Alcance 0: Gestión del proyecto](#alcance-0)
* [Alcance 1: Crea un arreglo de objetos "tours](#alcance-1)
* [Alcance 2: Crea una variable "usuario"](#alcance-2)
* [Alcance 3: Crea una variable "usuario"](#alcance-3)
* [Alcance 4: Crea una variable "usuario"](#alcance-4)
* [Alcance 5: Crea una variable "usuario"](#alcance-5)

## Preámbulo
Nuestro equipo empieza a conseguir los primeros tours para nuestra plataforma. 

Decididos en nuestro equipo de desarrollo, empezamos a construir la funcionalidad sobre la búsqueda de tours a partir de la lista con la información de los tours.

## Objetivo
Crearemos un programa que busque tours alrededor del mundo.

## ALCANCE 0: Gestión del proyecto
Dentro de nuestro GitHub Project, movemos nuestra historia de usuario:
"Como cliente quiero buscar un destino para agendar un viaje".
Dentro, creamos un issue que vincularemos con un "commit"

## ALCANCE 1: Crea un arreglo de objetos
- Haz un arreglo de objetos que cumpla con las propiedades descritas posteriormente. Ésta será tu representación de tours. 
- Deberás incluir México, Guatemala y Colombia con 3 tours en cada uno.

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
                },
                {// Tour 002   
                    id: 002,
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
            ]
        },
        GUA: {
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
                },
                {// Tour 002   
                    id: 002,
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
            ]
        },
        COL: {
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
                },
                {// Tour 002   
                    id: 002,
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
            ]
        }
    }
]

```

## ALCANCE 2. Crea una variable de usuario

- Crea una variable "const" con un objeto que incluya los datos del usuario con las siguientes propiedades:

```javascript
const usuario = {
    nick: "mikenieva",
    nombre: "Miguel",
    apellido: "Nieva"
}
```

## ALCANCE 3. Crea una función "buscarToursPorPais" 

- Incluye como parámetros el arreglo de objetos a buscar y un string que indique el país de tours que queremos buscar. 
- Debe devolver un objeto con los datos de los tours de ese país

// searchToursByCountry(data, country)

```javascript
const buscarToursPorPais = (datosTours, datosUsuario) => {
    return 
}
```


## ALCANCE 4. Crea una variable "countryForNextVacations" 

- Incluye un String que incluya el país que te gustaría buscar.

```javascript
const pais = "MEX"
```


## ALCANCE 5. Invoca "searchToursByCountry" agregando como argumentos "tours" y "countryForNextVacations". 

- Guarda el resultado en una constante llamada "result".

```javascript
const resultadoBusqueda = buscarToursPorPais(tours, pais)
```

## ALCANCE 6. Realiza un console.log() donde indiques cuántos tours encontraste en ese país.

```shell
console.log(`${usuario.nick} encontró ${resultadoBusqueda.length} tours en  `)
```javascript