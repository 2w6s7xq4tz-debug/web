# Lumina Movie CMS - Project TODO

## Core Features

### Navigation & Layout
- [x] Sidebar con navegación principal
- [x] Cuatro pestañas principales: Dashboard, Publicar Contenido, Catálogo, Configuración Firebase
- [x] Indicador visual de estado de conexión Firebase en sidebar

### Dashboard
- [x] Estadísticas: total de películas
- [x] Estadísticas: total de series
- [x] Estadísticas: total de categorías
- [x] Estadísticas: total de contenido
- [x] Listado de publicaciones recientes (últimas 5)
- [x] Tarjetas visuales con iconos para cada estadística

### Publicar Contenido (Formulario)
- [x] Campo: Título (obligatorio)
- [x] Campo: Tipo (Películas / Series / Anime)
- [x] Campo: Poster (URL)
- [x] Campo: Backdrop (URL)
- [x] Campo: Video (URL, solo para películas)
- [x] Campo: Descarga (URL)
- [x] Campo: Año
- [x] Campo: Rating (calificación)
- [x] Campo: Descripción
- [x] Campo: Géneros (lista separada por comas)
- [x] Campo: Estado (En Vivo / Próximamente)
- [x] Botón: Publicar contenido
- [x] Botón: Resetear formulario

### TMDB Integration
- [x] Búsqueda por nombre de película/serie
- [x] Búsqueda por código TMDB
- [x] Modo de búsqueda: Películas / Series
- [x] Resultados visuales con poster, título y año
- [x] Selección de resultado para autocompletar formulario
- [x] Preview del contenido seleccionado
- [x] Indicador de carga durante búsqueda

### Gestión de Temporadas (Series/Anime)
- [x] Agregar temporada
- [x] Eliminar temporada
- [x] Agregar episodios a temporada
- [x] Eliminar episodios
- [x] Campos de episodio: número, título, descripción, duración
- [x] Interfaz visual para gestionar temporadas y episodios

### Catálogo
- [x] Listado completo de contenido publicado
- [x] Búsqueda por título o tipo
- [x] Mostrar: Poster, Título, Tipo, Año, Rating, Estado, ID
- [x] Botón: Editar contenido
- [x] Botón: Eliminar contenido
- [x] Mensaje vacío cuando no hay contenido
- [x] Orden inverso (más reciente primero)

### Firebase Configuration
- [x] Formulario para ingresar credenciales Firebase
- [x] Campos: API Key, Auth Domain, Project ID, Storage Bucket, Messaging Sender ID, App ID
- [x] Botón: Guardar y conectar Firebase
- [x] Botón: Desconectar Firebase
- [x] Botón: Copiar configuración para sitio web
- [x] Validación de campos obligatorios

### Firebase Sync & Cloud
- [x] Inicializar Firebase SDK
- [x] Conectar a Firestore
- [x] Sincronización en tiempo real con onSnapshot
- [x] Guardar catálogo en colección 'catalog' de Firestore
- [x] Cargar datos desde Firestore al iniciar
- [x] Actualizar UI cuando hay cambios en Firestore
- [x] Manejo de errores de conexión

### Local Storage & Fallback
- [x] Almacenamiento local como fallback
- [x] Sincronización bidireccional: local ↔ Firestore
- [x] Persistencia de datos cuando Firebase no está disponible
- [x] Indicador visual: "Firebase Activo" / "Solo local" / "Conectando..."
- [x] Punto verde/rojo en sidebar mostrando estado

### Import/Export
- [x] Exportar catálogo como JSON
- [x] Importar catálogo desde JSON
- [x] Confirmación antes de sobrescribir catálogo
- [x] Validación de formato JSON

### UI/UX
- [x] Notificaciones toast para acciones (éxito/error)
- [x] Confirmación antes de eliminar contenido
- [x] Estados de carga (spinners)
- [x] Diseño responsivo
- [x] Tema oscuro profesional
- [x] Iconos claros y consistentes

### API Integration
- [x] API Key para TMDB (almacenable en configuración)
- [x] Endpoints TMDB: búsqueda, detalles, configuración
- [x] Manejo de errores de API

## Technical Implementation

### Database Schema
- [ ] Tabla: Contenido (películas, series, anime)
- [ ] Campos: id, title, type, poster, backdrop, video, download, year, rating, desc, genres, status, seasons, publishedAt

### Firestore Collections
- [ ] Colección: 'catalog' en proyecto 'lumina-movie'
- [ ] Documentos con estructura de contenido

### Local Storage Keys
- [ ] SK (Storage Key) para catálogo
- [ ] FB_CFG_KEY para configuración Firebase
- [ ] lumina_update para timestamp de última actualización

## Testing & Deployment
- [x] Pruebas de sincronización Firebase
- [x] Pruebas de fallback a local storage
- [x] Pruebas de TMDB integration
- [x] Pruebas de import/export
- [x] Verificación de UI/UX
- [x] Checkpoint final antes de entrega

## Notes
- Proyecto: lumina-movie
- Colección Firestore: catalog
- Diseño: Panel de administración oscuro y profesional
- Prioridad: Funcionalidad sobre estética, pero mantener interfaz clara
