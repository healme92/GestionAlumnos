# Documentación de API y Componentes - GestionAlumnos

## Visión general
Aplicación ASP.NET Web Forms (.NET Framework 4.7.2) para gestionar alumnos y notas. Usa rutas amigables (Microsoft.AspNet.FriendlyUrls) y bundles para scripts.

- Namespace: `GestionAlumnos`
- Páginas principales: `Default.aspx`, `Inicio.aspx`, `GuardarAlumno.aspx`, `GuardarNotas.aspx`, `ActualizarAlumno.aspx`, `ConsultaAlumno.aspx`, `About.aspx`, `Contact.aspx`
- Master Pages: `Site.Master`, `Site.Mobile.Master`
- Control de usuario: `ViewSwitcher.ascx`
- Conexión: `DefaultConnection` en `Web.config`

## Rutas y navegación
Friendly URLs está habilitado con redirección permanente. Las páginas pueden resolverse como `/About`, `/Contact` y la raíz `/`.

- Inicio: `/` (o `/Default`)
- Página de menu simple: `/Inicio`
- Estudiantes:
  - Registrar: `/GuardarAlumno`
  - Actualizar/Eliminar: `/ActualizarAlumno`
- Notas:
  - Guardar: `/GuardarNotas`
- Consultas:
  - Consultar alumno y métricas: `/ConsultaAlumno`
- Informativas:
  - Acerca de: `/About`
  - Contacto: `/Contact`

## Páginas y eventos públicos

### Default.aspx (`GestionAlumnos._Default`)
- `Page_Load(object sender, EventArgs e)`: carga inicial.

### Inicio.aspx (`GestionAlumnos.Inicio`)
- `Page_Load(...)`: sin lógica. Botones de navegación `btnEstudiantes`, `btnNotas`, `btnConsultas` (sin handlers en code-behind).

### GuardarAlumno.aspx (`GestionAlumnos.GuardarAlumno`)
- `Page_Load(...)`: llama `CargarListaAlumnos()` y oculta `lbMensaje`.
- `btnGuardar_Click(object sender, EventArgs e)`: valida campos, invoca SP `sp_InsertarAlumno` y recarga el grid `gvAlumnos`.
- Controles relevantes: `txtNombre`, `txtApellido`, `txtCorreo`, `txtCedula`, `txtFechaNacimiento`, `txtDirecion`, `gvAlumnos`, `lbMensaje`.

### GuardarNotas.aspx (`GestionAlumnos.GuardarNotas`)
- `Page_Load(...)`: `!IsPostBack` -> `CargarAlumnos()`.
- `CargarAlumnos()`: `SELECT AlumnoID, Nombre + ' ' + Apellido` para poblar `ddlAlumnos`.
- `btnGuardarNota_Click(...)`: valida, ejecuta SP `sp_GuardarNota`.
- Controles relevantes: `ddlAlumnos`, `txtPeriodo`, `txtNota`.

### ActualizarAlumno.aspx (`GestionAlumnos.ActualizarAlumno`)
- `Page_Load(...)`: `!IsPostBack` -> `CargarAlumnos()`.
- `CargarAlumnos()`: llena `ddlAlumnos`.
- `ddlAlumnos_SelectedIndexChanged(...)`: carga datos del alumno con `SELECT * FROM Alumnos WHERE AlumnoID=@AlumnoID` a los textbox.
- `btnActualizar_Click(...)`: valida e invoca SP `sp_ActualizarAlumno`.
- `btnEliminar_Click(...)`: invoca SP `sp_EliminarEstudiante` y actualiza lista.
- Controles relevantes: `ddlAlumnos`, `txtNombre`, `txtApellido`, `txtCedula`, `txtCorreo`, `txtDirecion`, `txtFechaNacimiento`, `lbMensaje`.

### ConsultaAlumno.aspx (`GestionAlumnos.ConsultaAlumno`)
- `Page_Load(...)`: `!IsPostBack` -> `CargarAlumnos()`.
- `btnConsultar_Click(...)`: ejecuta SP `sp_ConsultarAlumno` y `sp_CalcularNotas` y muestra en `gvNotas` y labels `lblTotal`, `lblPromedio`, `lblNotaMasAlta`.
- Controles relevantes: `ddlAlumnos`, `gvNotas`, `lblTotal`, `lblPromedio`, `lblNotaMasAlta`.

### About.aspx (`GestionAlumnos.About`), Contact.aspx (`GestionAlumnos.Contact`)
- `Page_Load(...)`: páginas informativas sin lógica adicional.

## Control de usuario: ViewSwitcher.ascx
- Propiedades calculadas en `Page_Load`: `CurrentView`, `AlternateView`, `SwitchUrl` usando `WebFormsFriendlyUrlResolver`.
- Permite alternar vista Mobile/Desktop.

## Configuración y Bundles
- `RouteConfig.RegisterRoutes`: habilita FriendlyUrls con `AutoRedirectMode = Permanent`.
- `BundleConfig.RegisterBundles`: agrega bundles `~/bundles/WebFormsJs`, `~/bundles/MsAjaxJs`, `~/bundles/modernizr`.
- `Site.Master` incluye los bundles y navegación básica.

## Base de datos y procedimientos almacenados
- Cadena de conexión `DefaultConnection` (SQL Server). Los SP utilizados:
  - `sp_InsertarAlumno(nombre, apellido, correo, cedula, fechaNacimiento, direccion)`
  - `sp_ActualizarAlumno(alumnoID, nombre, apellido, correo, cedula, fechaNacimiento, direccion)`
  - `sp_EliminarEstudiante(alumnoID)`
  - `sp_ConsultarAlumno(alumnoID)` -> llena `gvNotas`
  - `sp_CalcularNotas(alumnoID)` -> devuelve `TotalNotas`, `Promedio`, `NotaMasAlta`

## Ejemplos de uso

### Registrar alumno
1) Abrir `/GuardarAlumno`.
2) Completar campos requeridos y pulsar "Guardar".
3) En éxito, se muestra alerta y el grid `gvAlumnos` se actualiza.

### Guardar nota
1) Abrir `/GuardarNotas`.
2) Seleccionar alumno en `ddlAlumnos`.
3) Ingresar `Periodo` (1-3) y `Nota` (decimal).
4) Pulsar "Guardar Nota".

### Actualizar datos de alumno
1) Abrir `/ActualizarAlumno`.
2) Seleccionar un alumno -> se cargan sus datos.
3) Editar campos y pulsar "Actualizar".
4) Para eliminar, pulsar "Eliminar".

### Consultar notas y métricas
1) Abrir `/ConsultaAlumno`.
2) Seleccionar alumno y pulsar "Consultar".
3) Ver grilla de notas y etiquetas con métricas.

## Errores y validaciones
- Validación de campos vacíos en alta/actualización. Muestra `#msgError` o `#msgAlert` mediante `ClientScript.RegisterStartupScript`.
- Manejo de excepciones básico con mensajes en `lbMensaje` o `Response.Write`.

## Cómo compilar y ejecutar
- Requisitos: Visual Studio 2019/2022 con .NET Framework 4.7.2, SQL Server (localdb/SQLEXPRESS) con BD `GestionAlumnos` y SP indicados.
- Abrir `GestionAlumnos.sln`.
- Asegurar `Web.config` `DefaultConnection` apunta a su instancia.
- Ejecutar el proyecto (IIS Express o IIS local).
- Navegar a `/` o `/Inicio`.

## Notas
- Las rutas del menú usan enlaces relativos y FriendlyUrls: `~/About`, `~/Contact`.
- Los IDs de controles son claves para eventos en code-behind.
