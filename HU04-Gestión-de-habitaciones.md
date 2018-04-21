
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


































































