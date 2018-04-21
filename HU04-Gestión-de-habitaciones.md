
User Stories | Name| As a < type of user >, I want < some goal > so that < some reason > | issue | Task Id | Task
-- | -- | -- | -- | -- | --
HU04 | Gestión del habitaciones | Como administrador de la plataforma, quiero poder gestionar habitaciones y su disponibilidad, para poder alquilarlas | issue#0401 | T04.01 | Tarea 1- Pruebas previas a tarea
HU04 | Gestión del habitaciones | Como administrador de la plataforma, quiero poder gestionar habitaciones y su disponibilidad, para poder alquilarlas | issue#0402 | T04.02 | Tarea 2 -Definir los atributos necesarios para el CRUD de habitaciones
HU04 | Gestión del habitaciones | Como administrador de la plataforma, quiero poder gestionar habitaciones y su disponibilidad, para poder alquilarlas |[issue#0403](https://github.com/gmunumel/MIW_Scrum/issues/18) | T04.03 | Tarea 3 - Crear CRUD de habitaciones
HU04 | Gestión del habitaciones | Como administrador de la plataforma, quiero poder gestionar habitaciones y su disponibilidad, para poder alquilarlas | [issue#0404](https://github.com/gmunumel/MIW_Scrum/issues/19) | T04.04 | Tarea 4 - Configurar interfaz y links disponibles para el CRUD de habitaciones

Modify Entity Habitacion
```csharp
    public class Habitacion
    {
        public int HabitacionId { get; set; }
        public string Nombre { get; set; }
        public string Numero { get; set; }
        public string Planta { get; set; }
        public int Camas { get; set; }
        public bool EstaDisponible { get; set; }
        public string Descripcion { get; set; }
        public string Fotos { get; set; }
        public double Precio { get; set; }
        public int Categoria { get; set; }
        public string Notas { get; set; }
        [DisplayFormat(DataFormatString = "{0:dd/MM/yyyy}", ApplyFormatInEditMode = true)]
        [DataType(DataType.Date)]
        public DateTime FechaCreacion { get; set; }

        public virtual ICollection<Reserva> Reservaciones { get; set; }
    }

```


[Migración de Base de Datos](https://github.com/gmunumel/MIW_Scrum/commit/7be7820714f7398e5e967bf10d46e461af0ddbd6)

La licencia de cada paquete la concede su propietario. NuGet no se hace responsable de los paquetes de terceros ni concede ninguna licencia sobre ellos. Algunos paquetes pueden incluir dependencias que se rigen por licencias adicionales. Siga la URL de origen del paquete (fuente) para determinar cualquier dependencia.

Versión de host 4.5.0.4685 de la Consola del Administrador de paquetes

Escriba 'get-help NuGet' para ver todos los comandos de NuGet disponibles.

**PM> enable-migrations**
Se han encontrado varios tipos de contexto en el ensamblado 'RestRoomApp'.
Para habilitar las migraciones para 'RestRoomApp.Models.ApplicationDbContext', use Enable-Migrations -ContextTypeName RestRoomApp.Models.ApplicationDbContext.
Para habilitar las migraciones para 'RestRoomApp.DAL.RestRoomAppContext', use Enable-Migrations -ContextTypeName RestRoomApp.DAL.RestRoomAppContext.

**PM> Enable-Migrations -ContextTypeName RestRoomApp.Models.ApplicationDbContext**
Comprobando si el contexto indica una base de datos existente...
Se ha detectado una base de datos creada con un inicializador de base de datos. La migración con scaffold '201804210659384_InitialCreate' corresponde a la base de datos existente. Para usar una migración automática en su lugar, elimine la carpeta Migrations y especifique el parámetro -EnableAutomaticMigrations para ejecutar de nuevo Enable-Migrations.
Se ha habilitado Migraciones de Code First para el proyecto RestRoomApp.

**PM> add-migration Inicial**
Aplicando técnica scaffolding a la migración 'Inicial'.
El código del diseñador de este archivo de migración incluye una instantánea del modelo actual de Code First. Esta instantánea se usa para calcular los cambios que se producirán en el modelo al aplicar la técnica scaffolding a la siguiente migración. Si realiza otros cambios en el modelo y desea incluirlos en esta migración, deberá ejecutar de nuevo 'Add-Migration Inicial' para volver a aplicar la técnica scaffolding.

**PM> update-database**
Especifique la marca '-Verbose' para ver las instrucciones SQL que se están aplicando a la base de datos de destino.
Aplicando migraciones explícitas: [201804210744281_Inicial].
Aplicando migración explícita: 201804210744281_Inicial.
Ejecutando el método Seed.

**PM>** 

## [Create Home Page](https://github.com/gmunumel/MIW_Scrum/commit/95e8dec7f2d3eebe82499419c6bba27e84ea9b32)

![](https://github.com/gmunumel/MIW_Scrum/blob/develop/RestRoomApp/Images/frame1.PNG)
![](https://github.com/gmunumel/MIW_Scrum/blob/develop/RestRoomApp/Images/frame2.PNG)
![](https://github.com/gmunumel/MIW_Scrum/blob/develop/RestRoomApp/Images/frame3.PNG)
![](https://github.com/gmunumel/MIW_Scrum/blob/develop/RestRoomApp/Images/frame4.PNG)
![](https://github.com/gmunumel/MIW_Scrum/blob/develop/RestRoomApp/Images/frame5.PNG)
![](https://github.com/gmunumel/MIW_Scrum/blob/develop/RestRoomApp/Images/frame6.PNG)






























































