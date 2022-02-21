# Control de la fecha

***

Trabajaremos con la fecha inicial de tipo _LocalDate_ y haremos cálculos en enteros conforme a dicha fecha con un método especifico para ello _generarDia()_ con el cual consultaremos en el **registro de visitas**.

# Registros

***

**1. Registro de clientes**

Utilizaremos un **ArrayList de ArrayList** debido a que no conocemos el volumen de clientes ni los datos de los clientes son homogéneos.
Los datos del registro serán:

| Position | Campo | Tipo de dato |
| ------------- | ------------- | ------------- |
|  posición ArrayList | IdCliente | int |
| 0.  | DniCliente | String |
| 1.  | Nombre | String |
| 2.  | Apellidos | String |
| 3.  | Especialidad | int |


**2. Registro de Especialistas**

Utilizaremos un **Array de ArrayList** debido a que conocemos el volumen de especialistas pero si los datos de los mismo que no son homogéneos.
Los datos del registro serán:

| Position | Campo | Tipo de dato |
| ------------- | ------------- | ------------- |
| posición ArrayList  | IdEspecilista | int |
| 0.  | Nombre | String |
| 1.  | Apellidos | String |
| 2.  | Especialidad1 | int |
| 3.  | Especialidad2 | int |


**3. Registro de visitas**

Utilizaremos un **ArrayList de Array** debido a que no conocemos el volumen de visitas pero los datos si serán fijos y homogéneos.
Los datos del registro serán:

| Position | Campo | Tipo de dato |
| ------------- | ------------- | ------------- |
| Posición ArrayList  | IdVisita | int |
| 0.  | IdCliente | int |
| 1.  | IdEspecialista | int |
| 2.  | especialidad | int |
| 3.  | tarifa | int |
| 4.  | tipoVisita | int |
| 5.  | fecha | int |

# Variables de generación

***

Hay un cierto número de variables de las que generamos los datos y de las que apuntamos con los índices para no cargar innecesariamente los registros.

|  | Campo | Tipo de dato | Descripción |
| ------------- | ------------- | ------------- | ------------- |
| 1.  | nEspecialistas | int | Número de especialistas, fijo por el ejercicio pero susceptible de cambio |
| 2.  | listaEspecialidad | String[] | Con dos valores prefijados pero que igualmente es susceptible a un cambio |
| 3.  | listaTarifas | double[] | Con dos valores prefijados pero que igualmente es susceptible a un cambio |
| 4.  | listaDni | ArrayList <String> | Variable para la generación de clientes y la que va a indicar si se trata del
| 5.  | tarifa | int |
| 6.  | tipoVisita | int |
| 7.  | fecha | int |