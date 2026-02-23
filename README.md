# api-práctica
Ejercicio2 - Módulo VII - Vue

ejercicio desplegado: https://ramirezjm.github.io/api-practica/

[![MIT License](https://img.shields.io/badge/License-MIT-green.svg)](https://choosealicense.com/licenses/mit/)
![Static Badge](https://img.shields.io/badge/HTML5-%23f06529)
![Static Badge](https://img.shields.io/badge/CSS3-%232965f1)
![Static Badge](https://img.shields.io/badge/Javascript-%23f0db4f)
![Static Badge](https://img.shields.io/badge/Vue-2342b883)

## Consumo de Datos desde una API

### Petición a la API con Axios.
La petición se realizó utilizando el método GET de axios, dentro de una función asíncrona ejecutada en el hook onMounted() del componente.

```Javascript
const response = await axios.get(
  'https://reqres.in/api/users?page=1',
  {
    headers: {
      'x-api-key': 'reqres_...'
    }
  }
)
```
- axios.get() realiza una solicitud HTTP GET.
- Se utiliza async/await para manejar la asincronía.
- La respuesta del servidor se almacena en la variable response.
- Los datos reales vienen dentro de:
```Javascript
response.data.data
```
la API responde con una estructura similar a:
```Javascript
{
  "page": 1,
  "data": [ ...usuarios... ]
}
```
Luego esos usuarios se guardan en una variable reactiva (ref) para que Vue actualice el DOM automáticamente.


<div>
  <img src="public/images/usuarios.jpg" width=500>
</div>
<div>
  <img src="public/images/consola.jpg" width=500>
</div>

### la clave API (x-api-key)
La clave API se envió como un header HTTP personalizado dentro del objeto de configuración de axios:
```Javascript
{
  headers: {
    'x-api-key': 'reqres_08f1febd21a948fda1ced362c1650588'
  }
}
```
- x-api-key es el nombre del header que la API espera.
- El servidor verifica este header antes de permitir el acceso.

### ¿Qué ocurre si no se incluye la clave API?
Si la clave no se envía:
- El servidor responde con 403 Forbidden.
- La petición es entendida, pero rechazada por falta de autorización.

Esto ocurre porque la API requiere autenticación para permitir el acceso a los recursos.

### Manejo de errores con try/catch
La llamada a la API se envolvió en un bloque try...catch:
```Javascript
const fetchUsers = async () => {
  try {
    const response = await axios.get(
      'https://reqres.in/api/users?page=1',
      {
        headers: {
          'x-api-key': 'reqres_08f1febd21a948fda1ced362c1650588'
        }
      }
    )
    users.value = response.data.data
    console.log('Usuarios obtenidos:', users.value)
  } catch (error) {
    console.error('Error al obtener los usuarios:', error)
  }
}
```
Las peticiones HTTP pueden fallar por:
- Error 403 (clave incorrecta)
- Error 404 (endpoint inexistente)
- Error 500 (servidor)
- Problemas de red
- Timeout

Si no se usa try...catch, el error rompe la ejecución y puede generar errores no controlados en la aplicación.
Con catch:
- Se captura el error.
- Se evita que la aplicación colapse.
- Se puede mostrar un mensaje al usuario.
- Se puede registrar en consola para debugging.

### Clonar el repositorio

  ```bash
   git clone https://github.com/RamirezJM/api-practica.git
   cd api-practica
  ```

### Instalar dependencias

```bash
npm install
```

### Levantar el servidor

```bash
npm run dev
```

