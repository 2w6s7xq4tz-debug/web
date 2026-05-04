# Lumina Movie CMS - Panel de Administración

Panel de administración completo para gestionar contenido multimedia (películas, series y anime) con sincronización en la nube usando Firebase.

## 🚀 Características Principales

### Dashboard
- **Estadísticas en tiempo real**: Muestra el total de películas, series, categorías y contenido general
- **Publicaciones recientes**: Listado de los últimos 5 contenidos publicados
- **Interfaz intuitiva**: Tarjetas visuales con iconos para cada métrica

### Publicar Contenido
- **Formulario completo** con campos para:
  - Título (obligatorio)
  - Tipo (Películas, Series, Anime)
  - Poster y Backdrop (URLs)
  - Video y Descarga (URLs)
  - Año, Rating, Descripción
  - Géneros (lista separada por comas)
  - Estado (En Vivo / Próximamente)

### Integración TMDB
- **Búsqueda por nombre**: Busca películas y series en la base de datos de TMDB
- **Búsqueda por código**: Ingresa el código TMDB directamente
- **Autocompletado**: Los resultados se cargan automáticamente en el formulario
- **Preview**: Visualiza los datos antes de publicar

### Gestión de Temporadas (Series/Anime)
- **Agregar/eliminar temporadas**: Maneja múltiples temporadas
- **Gestión de episodios**: Agrega episodios con número, título y duración
- **Interfaz intuitiva**: Botones para agregar y eliminar elementos

### Catálogo
- **Listado completo**: Ve todo tu contenido publicado
- **Búsqueda avanzada**: Filtra por título o tipo
- **Acciones rápidas**: Edita o elimina contenido
- **Información detallada**: Muestra poster, tipo, año, rating y estado

### Firebase Configuration
- **Credenciales seguras**: Ingresa tus credenciales de Firebase
- **Sincronización en la nube**: Conecta tu proyecto Firebase
- **Almacenamiento local**: Funciona sin Firebase (fallback automático)
- **Indicador de estado**: Visualiza si Firebase está activo o desconectado

### Import/Export
- **Exportar catálogo**: Descarga tu contenido en JSON
- **Importar catálogo**: Carga datos desde un archivo JSON
- **Respaldo seguro**: Mantén copias de seguridad de tu contenido

## 📋 Requisitos

### Para usar TMDB
1. Crea una cuenta en [The Movie Database (TMDB)](https://www.themoviedb.org/)
2. Obtén tu API Key desde [Configuración de API](https://www.themoviedb.org/settings/api)
3. Ingresa la API Key en la sección de Configuración del panel

### Para usar Firebase
1. Crea un proyecto en [Firebase Console](https://console.firebase.google.com/)
2. Habilita Firestore Database
3. Obtén tus credenciales desde Configuración del Proyecto
4. Ingresa las credenciales en la sección de Configuración Firebase

## 🎯 Cómo Usar

### 1. Publicar Contenido
1. Ve a la pestaña **"Publicar Contenido"**
2. Completa el formulario con los datos del contenido
3. Opcionalmente, busca en TMDB para autocompletar datos
4. Si es una serie o anime, agrega temporadas y episodios
5. Haz clic en **"Publicar Contenido"**

### 2. Buscar en TMDB
1. En la sección "Buscar en TMDB", elige el modo:
   - **Búsqueda**: Por nombre de película/serie
   - **Por Código**: Ingresa el código TMDB directamente
2. Ingresa tu API Key en la configuración si es la primera vez
3. Haz clic en **"Buscar"**
4. Selecciona un resultado para autocompletar el formulario

### 3. Gestionar Catálogo
1. Ve a la pestaña **"Catálogo"**
2. Usa la barra de búsqueda para filtrar contenido
3. Haz clic en **"Editar"** para modificar un elemento
4. Haz clic en **"Eliminar"** para borrar un elemento

### 4. Configurar Firebase
1. Ve a la pestaña **"Firebase"**
2. Ingresa tus credenciales de Firebase
3. Haz clic en **"Guardar y Conectar Firebase"**
4. Verifica que el indicador en el sidebar muestre "Firebase Activo"

### 5. Importar/Exportar
1. En la sección "Importar/Exportar Catálogo":
   - **Exportar**: Descarga tu catálogo actual
   - **Importar**: Carga un archivo JSON previamente exportado
   - **Limpiar Todo**: Elimina todo el contenido (¡cuidado!)

## 🔒 Almacenamiento de Datos

### Local Storage
- Todos los datos se guardan automáticamente en el navegador
- No requiere conexión a Firebase
- Funciona como fallback si Firebase no está disponible

### Firebase/Firestore
- Sincronización en tiempo real con la nube
- Datos centralizados en el proyecto "lumina-movie"
- Acceso desde múltiples dispositivos

## 🎨 Interfaz

- **Tema oscuro**: Interfaz profesional y moderna
- **Sidebar de navegación**: Acceso rápido a todas las secciones
- **Indicador de estado**: Visualiza la conexión a Firebase
- **Notificaciones toast**: Confirmación de acciones

## 📱 Características Técnicas

- **React 19**: Framework moderno y rápido
- **Tailwind CSS**: Estilos personalizados
- **Local Storage**: Persistencia de datos
- **Firebase SDK**: Sincronización en la nube
- **TMDB API**: Integración con base de datos de películas

## 🐛 Solución de Problemas

### Firebase no conecta
- Verifica que las credenciales sean correctas
- Asegúrate de habilitar Firestore en tu proyecto Firebase
- Revisa la consola del navegador para mensajes de error

### TMDB no encuentra resultados
- Verifica que tu API Key sea válida
- Asegúrate de escribir correctamente el nombre de la película/serie
- Intenta con el código TMDB si el nombre no funciona

### Los datos no se guardan
- Verifica que el navegador permita Local Storage
- Comprueba que haya espacio disponible
- Intenta limpiar el caché del navegador

## 📞 Soporte

Para más información sobre:
- **TMDB**: [Documentación de TMDB](https://developer.themoviedb.org/docs)
- **Firebase**: [Documentación de Firebase](https://firebase.google.com/docs)

## 📝 Notas Importantes

- El proyecto se llama **"lumina-movie"** en Firebase
- Los datos se guardan en la colección **"catalog"** de Firestore
- La API Key de TMDB se almacena localmente en el navegador
- Se recomienda hacer backups regularmente exportando el catálogo

---

**Versión**: 1.0  
**Última actualización**: Mayo 2026
