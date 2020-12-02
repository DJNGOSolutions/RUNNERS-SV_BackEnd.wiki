La API cuenta con diferentes rutas combinado con diferentes métodos HTTP, los cuales serán en listados a continuación. El endpoint para poder consumir de esta API es el siguiente: https://runners-sv.herokuapp.com/

## Las rutas que se pueden consultar con un método **POST** son las siguientes:
- Registrar usuario: https://runners-sv.herokuapp.com/api/auth/signup
> - __Body Request__:
> > -  firstName (String)
> > -  lastName (String)
> > -  username (String)
> > -  email (String - formato email)
> > -  password (String - 8 caracteres mínimo, incluir mayúsculas, minúsculas, numeros y caracteres especial, i.e A5434543a!)
> > -  photo (String - opcional)
> - __Status Code Responses__:
> > -  201: Usuario creado
> > -  400: Petición mal realizada
> > -  406: Usuario ya existente
> > -  409: Ocurrió un error mientras se guardaba
- Iniciar sesión de usuario: https://runners-sv.herokuapp.com/api/auth/signin
> - __Body Request__:
> > -  identifer (String)
> > -  password (String)
> - __Status Code Responses__:
> - __Status Code Responses__:
> > -  200: Sesión iniciada con éxito
> > -  400: Petición mal realizada
> > -  401: Contraseña incorrecta
> > -  404: Usuario no encotrado

- Crear un grupo de runners: https://runners-sv.herokuapp.com/api/groups/create
> - __Body Request__:
> > -  name (String)
> > -  description (String)
> > -  accessCode (String)
> - __Authorization__:
> > -  token (Bearer)
> - __Status Code Responses__:
> > -  201: Grupo creado
> > -  400: Petición mal realizada

- Crear una nueva ruta para un grupo: https://runners-sv.herokuapp.com/api/routes/create
> - __Body Request__:
> > -  name (String)
> > -  startingPoint (String)
> > -  finishingPoint (String)
> > -  groupId (String)
> - __Authorization__:
> > -  token (Bearer)
> - __Status Code Responses__:
> > -  201: Router creada
> > -  400: Petición mal realizada
> > -  409: Petición mal realizada

## Las rutas que se pueden consultar con un método **GET** son las siguientes:
- Encontrar todos los grupos: https://runners-sv.herokuapp.com/api/groups
> - __Authorization__:
> > -  token (Bearer)
> - __Status Code Responses__:
> > -  200: Se encontraron grupos
> > -  404: No se encontraron grupos

- Encontrar todos los grupos de un usuario: https://runners-sv.herokuapp.com/api/users/groups
> - __Authorization__:
> > -  token (Bearer)
> - __Status Code Responses__:
> > -  200: Se encontraron los usuarios de un grupo
> > -  404: No se encontraron usuario para el grupo indicado
- Encontrar todas las rutas de un grupo: https://runners-sv.herokuapp.com/api/groups/routes/:idDelGrupo
> - __Authorization__:
> > -  token (Bearer)
> - __Status Code Responses__:
> > -  200: Se encontraron rutas para el grupo
> > -  404: No se encontraron rutas para el grupo

## Las rutas que se pueden consultar con un método **PATCH** son las siguientes:
- Agregar a un usuario a un grupo: https://runners-sv.herokuapp.com/api/users/member
> - __Body Request__:
> > -  name (String)
> > -  startingPoint (String)
> > -  finishingPoint (String)
> > -  groupId (String)
> - __Authorization__:
> > -  token (Bearer)
> - __Status Code Responses__:
> > -  200: Se encontraron grupos
> > -  400: Peitición mal realizada
> > -  403: Código de grupo incorrecto