## Caso de uso: Visualizar la información de un torneo

![championship](https://user-images.githubusercontent.com/42524283/235271322-95f2ec09-8bbf-401a-9037-432e30e6a38b.svg)

### Frontend
**Dashboard**: Es la pantalla encargada de pedir la información del torneo al ChampionshipService del frontend, y, enviar esa información al componente Tournament.

**Tournament**: Es el componente encargado de renderizar la información del torneo.

**Match**: Es el componente encargado de renderizar la información individual de un partido.

**ChampionshipService**: Es el servicio encargado de comunicarse con el backend y solicitar la información del torneo.

### Backend
**ChampionshipController**: Es el encargado de exponer el endpoint para consultar la información del torneo. Además delega la petición al ChampionshipService del backend.

**ChampionshipService**: Es el servicio encargado de consultar a la base de datos para obtener la información del torneo por medio de TypeORM.

**TypeORM**: Es la ORM utilizada para comunicarse con la base de datos.

**MySQL**: Es el servidor de base de datos que persiste la información del torneo.