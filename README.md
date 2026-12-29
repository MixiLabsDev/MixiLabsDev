# Hola, soy Alexis Pérez

**Desarrollador Full-Stack .NET** en Ciudad de México. Trabajo con C#, SQL Server y Angular desde hace más de 5 años, sobre todo en backend: APIs, bases de datos e integraciones entre sistemas.

**[Prueba mis apps en el navegador](https://mixilabsdev.github.io)** | [LinkedIn](https://www.linkedin.com/in/alexispc193)

## Proyectos personales

Tres aplicaciones en desarrollo. Cada una tiene versión web instalable (PWA) y app para Android.

### Salud financiera
Para saber cuánto dinero tienes, cuánto debes y qué pagos vienen.
- Cuentas, tarjetas, compras a meses, fechas de corte y de pago.
- Comparación de lo registrado contra lo que dice el banco.
- Indicadores: dinero disponible, carga de deuda y meses de ahorro.

### Al día
Para llevar gastos compartidos sin perder la cuenta.
- Deudas entre personas: se aceptan, se abonan y se liquidan.
- Gastos fijos del hogar y lista del súper.

### Cuidado familiar
Para que una familia organice el cuidado de una persona.
- Tareas con horario, asignadas a un familiar o cuidador.
- Citas, peticiones y avisos al teléfono.
- **[Usar la demostración](https://mixilabsdev.github.io/family-care/)** | [Ver el código](https://github.com/MixiLabsDev/family-care)

## Cómo están hechas

```mermaid
flowchart LR
  WEB["Web (PWA)<br/>Angular 22"] --> SSO["Inicio de sesión único<br/>.NET 10"]
  APP["Android<br/>Flutter"] --> SSO
  WEB --> API["API de cada proyecto<br/>.NET 10"]
  APP --> API
  API --> BD[("SQL Server")]
```

- **Un solo inicio de sesión** para todas las aplicaciones, con OAuth 2.0 + PKCE en las apps móviles.
- **APIs por capas** en .NET 10, con procedimientos almacenados en SQL Server.
- **Salud financiera y Al día** comparten API, con más de 200 pruebas automáticas.

El código de [Cuidado familiar](https://github.com/MixiLabsDev/family-care) es público. El de las otras dos es privado y con gusto lo explico.

## Tecnologías

| Área | Herramientas |
|---|---|
| Backend | C#, .NET 8 y 10, .NET Framework, Web API REST, Entity Framework Core, Dapper |
| Base de datos | SQL Server, T-SQL, procedimientos almacenados |
| Frontend | Angular, TypeScript, RxJS, HTML, CSS |
| Móvil | Flutter |
| Integraciones | Webhooks, RabbitMQ, JWT, OAuth 2.0 |
| Herramientas | Git, Azure DevOps, Postman |
