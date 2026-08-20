# GOCA Maquinaria

Plataforma operativa para administrar maquinaria pesada desde el campo hasta dirección. Combina una **PWA móvil especializada por rol** con un **centro de control administrativo** para jornadas, horómetros, combustible, mantenimiento, obras y analítica.

> Producto interno en uso diario dentro de Grupo GOCA. Este repositorio público es un caso de estudio; el código fuente, la infraestructura y los datos permanecen privados. Las imágenes usan datos ficticios preparados exclusivamente para el portafolio.

![Centro de control de GOCA Maquinaria](docs/portfolio/goca-maquinaria-operacion.jpg)

## El problema que resuelve

La operación de maquinaria genera información desde varios frentes: operadores que registran jornadas, despachadores que controlan combustible, mecánicos que atienden fallas y dirección que necesita indicadores confiables. GOCA Maquinaria conecta esos flujos en un solo sistema y conserva la trazabilidad entre cada registro.

```mermaid
flowchart LR
    QR["QR de maquinaria"] --> OP["Operador · jornada y horómetro"]
    OP --> CTRL["Control operativo"]
    DES["Despachador · compras y cargas"] --> CTRL
    MEC["Mecánico · fallas y servicios"] --> CTRL
    EVA["Evaluador · desempeño"] --> CTRL
    CTRL --> REP["Reportes y copiloto de datos"]
    CTRL --> AUD["Auditoría y trazabilidad"]
```

## Capacidades principales

- **Jornadas y horómetros:** inicio y cierre mediante QR, evidencia fotográfica, validaciones y consulta de historial.
- **Operación sin conexión:** captura local y sincronización posterior para trabajar en zonas con señal intermitente.
- **Combustible:** compras, despachos, cargas, evidencias y conciliación de litros por máquina, obra y periodo.
- **Mantenimiento:** reportes de fallas, diagnósticos, servicios preventivos y correctivos, cambios de medidor y seguimiento de pendientes.
- **Control por obra:** asignación de personal y maquinaria con alcance de información limitado a las obras autorizadas.
- **Roles especializados:** experiencias distintas para operador, mecánico, despachador, evaluador, administración y dirección.
- **Documentos y evidencias:** almacenamiento de adjuntos en MinIO con acceso controlado y URLs temporales.
- **Reportes ejecutivos:** indicadores, explorador de métricas, tablas pivote, anomalías, exportación y narrativa asistida por IA.
- **Auditoría:** registro de cambios sensibles y permisos por recurso, acción y alcance.

## Dos experiencias, una sola operación

### Campo: PWA móvil

La interfaz móvil prioriza tareas rápidas, botones grandes y continuidad sin conexión. Cada rol recibe únicamente las acciones necesarias para su trabajo.

<p align="center">
  <img src="docs/portfolio/goca-maquinaria-operador.jpg" width="390" alt="Inicio de jornada para operador" />
</p>

### Oficina: centro de control

El dashboard consolida información operativa, catálogos, permisos, mantenimiento y reportes sin obligar a dirección a reconstruir datos desde hojas separadas.

![Roles y flujo operativo](docs/portfolio/goca-maquinaria-roles.jpg)

## Arquitectura

```mermaid
flowchart TB
    subgraph Cliente["Cliente"]
      PWA["React + Vite · PWA por roles"]
      ADMIN["Dashboard administrativo"]
      QUEUE["Cola local y sincronización offline"]
    end

    subgraph API["Backend Node.js"]
      EXPRESS["Express · API y autenticación"]
      RBAC["RBAC por recurso, acción y obra"]
      METRICS["Motor único de métricas"]
      AI["OCR y copiloto de reportes"]
    end

    subgraph Datos["Infraestructura privada"]
      PG[("PostgreSQL + Drizzle")]
      MINIO[("MinIO · evidencias")]
      NAS["Docker en NAS Synology"]
    end

    PWA --> EXPRESS
    ADMIN --> EXPRESS
    QUEUE --> EXPRESS
    EXPRESS --> RBAC
    EXPRESS --> PG
    EXPRESS --> MINIO
    METRICS --> PG
    AI --> METRICS
    EXPRESS --> NAS
```

## Decisiones de ingeniería relevantes

- **PostgreSQL como fuente única de verdad.** Se retiró la sincronización operativa con Airtable para evitar estados divergentes.
- **Entorno local aislado.** El desarrollo usa un espejo de pruebas; protecciones acumulativas bloquean conexiones accidentales contra producción.
- **IA sin acceso a SQL libre.** El copiloto propone consultas sobre un catálogo controlado, el motor calcula las cifras y el modelo únicamente construye la narrativa.
- **Offline con intención.** Solo los flujos que realmente lo necesitan —jornadas y combustible— mantienen colas locales y resolución de conflictos.
- **Permisos más allá del nombre del rol.** El acceso se define por recurso, acción, campos visibles y obras permitidas.
- **Migraciones idempotentes.** Los cambios de datos delicados siguen un flujo `dry-run` / `--apply` con confirmación explícita.

## Seguridad y privacidad

- JWT y PIN cifrado con bcrypt.
- `helmet`, CSP, HSTS, protección contra framing y límites de solicitudes.
- Validación de entrada y acceso a datos mediante Drizzle ORM.
- Credenciales fuera del repositorio; en desarrollo se recuperan desde Keychain de macOS.
- Evidencias privadas en MinIO mediante enlaces firmados y temporales.
- CI separado del despliegue; producción solo se actualiza mediante un flujo explícito y verificable.

## Calidad y operación

El código privado incluye CI, TypeScript estricto, pruebas de seguridad para la base de datos, pruebas del flujo de adjuntos, build de producción y automatización de despliegue al NAS. El backend también expone un endpoint de salud para verificar la aplicación después de cada actualización.

## Stack

`React 18` · `TypeScript` · `Vite` · `Tailwind CSS` · `Node.js` · `Express` · `PostgreSQL` · `Drizzle ORM` · `MinIO` · `OpenAI` · `Docker` · `Cloudflare Tunnel`

## Autoría y estado

Diseñado, desarrollado y operado de extremo a extremo por **Emiliano Tripp** para Grupo GOCA: levantamiento de procesos, producto, UX, arquitectura, backend, frontend, datos, infraestructura y soporte a usuarios.

**Estado:** producción interna · evolución activa · código fuente privado.
