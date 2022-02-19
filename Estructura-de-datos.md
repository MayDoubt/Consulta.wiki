**1. Registro de clientes**

Utilizaremos un ArrayList de ArrayList debido a que no conocemos el volumen de clientes ni los datos de los clientes son homogéneos.
Los datos del registro serán:

| Position | Campo | Tipo de dato |
| ------------- | ------------- | ------------- |
|  posición ArrayList | IdCliente | int |
| 0.  | DniCliente | String |
| 1.  | Nombre | String |
| 2.  | Apellidos | String |
| 3.  | Especialidad | int |


**2. Registro de Especialistas**

Utilizaremos un Array de ArrayList debido a que conocemos el volumen de especialistas pero si los datos de los mismo que no son homogéneos.
Los datos del registro serán:

| Position | Campo | Tipo de dato |
| ------------- | ------------- | ------------- |
| posición ArrayList  | IdEspecilista | int |
| 0.  | Nombre | String |
| 1.  | Apellidos | String |
| 2.  | Especialidad1 | int |
| 3.  | Especialidad2 | int |
| 4.  | porcentajeBeneficios | int |


**3. Registro de visitas**

Utilizaremos un ArrayList de Array debido a que no conocemos el volumen de visitas pero los datos si serán fijos y homogeneos.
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