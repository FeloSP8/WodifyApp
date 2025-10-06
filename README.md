# 🏋️ Wodify - WOD Scraper App

<div align="center">

![Version](https://img.shields.io/badge/version-4.1.0-blue.svg)
![Platform](https://img.shields.io/badge/platform-Android-green.svg)
![Kotlin](https://img.shields.io/badge/kotlin-1.9.0-purple.svg)
![Python](https://img.shields.io/badge/python-3.10-yellow.svg)

**Aplicación Android para obtener automáticamente los WODs (Workouts of the Day) de CrossFit DB y Box N8, y enviarlos por correo electrónico con formato HTML elegante.**

[Características](#características) • [Instalación](#instalación) • [Configuración](#configuración) • [Uso](#uso) • [Arquitectura](#arquitectura) • [Contribuir](#contribuir)

</div>

---

## 📋 Tabla de Contenidos

- [Características](#características)
- [Capturas de Pantalla](#capturas-de-pantalla)
- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [Configuración](#configuración)
- [Uso](#uso)
- [Arquitectura del Proyecto](#arquitectura-del-proyecto)
- [Cómo Funciona](#cómo-funciona)
- [Tecnologías Utilizadas](#tecnologías-utilizadas)
- [Estructura de Archivos](#estructura-de-archivos)
- [Troubleshooting](#troubleshooting)
- [Roadmap](#roadmap)
- [Contribuir](#contribuir)
- [Licencia](#licencia)
- [Contacto](#contacto)

---

## ✨ Características

### Funcionalidades Principales

- **🔄 Scraping Automático**: Obtiene WODs de dos fuentes:
  - **CrossFit DB**: Mediante API de Nubapp
  - **Box N8**: Mediante API de AimHarder
  
- **📧 Envío por Correo**: 
  - Formato HTML profesional con estilos modernos
  - Agrupación por día de la semana
  - Logos de los gimnasios integrados
  - Formateo automático de ejercicios (CamelCase)
  
- **🎨 Interfaz Moderna**:
  - Diseño Material Design 3 con Jetpack Compose
  - Tema personalizado con colores del branding
  - Animaciones y estados de carga
  - Soporte para edge-to-edge (notch)
  
- **📅 Rango Semanal Inteligente**:
  - Automáticamente detecta la semana actual
  - Si es domingo, obtiene la semana siguiente
  - Incluye solo días laborables (L-V) por defecto

### Ventajas

- ✅ Sin necesidad de entrar manualmente a las apps de cada gimnasio
- ✅ Formato unificado para ambos gimnasios
- ✅ Visualización elegante y profesional
- ✅ Ahorro de tiempo para planificar entrenamientos
- ✅ Posibilidad de compartir fácilmente con compañeros

---

## 📱 Capturas de Pantalla

```
┌─────────────────────┐
│   WODIFY            │
│   v4.1.0            │
│                     │
│  Obtén los WODs     │
│  de la semana       │
│                     │
│  ┌───────────────┐  │
│  │ CrossFitDB    │  │
│  │      N8       │  │
│  └───────────────┘  │
│                     │
│  [Obtener WODs]     │
│                     │
│  Estado: ✅         │
│  Correo enviado     │
└─────────────────────┘
```

---

## 🔧 Requisitos

### Para Desarrollo

- **Android Studio**: Hedgehog o superior
- **JDK**: 11 o superior
- **Gradle**: 8.0+
- **Android SDK**:
  - Min SDK: 24 (Android 7.0)
  - Target SDK: 35 (Android 15)
  - Compile SDK: 35

### Para Ejecución

- **Dispositivo Android**: 7.0 (Nougat) o superior
- **Conexión a Internet**: Requerida para scraping y envío de correos
- **Credenciales**:
  - Cuenta de CrossFit DB (usuario y contraseña)
  - Cuenta de AimHarder/Box N8 (email y contraseña)
  - Cuenta de Gmail u otro SMTP (para envío de correos)

---

## 📥 Instalación

### Opción 1: Descargando el APK (Recomendado)

1. Ve a la sección [Releases](https://github.com/FeloSP8/WodifyApp/releases) del repositorio
2. Descarga el archivo `wodify.apk` más reciente
3. En tu dispositivo Android:
   - Habilita "Instalar aplicaciones de origen desconocido"
   - Abre el archivo APK descargado
   - Sigue las instrucciones de instalación

### Opción 2: Compilando desde el Código Fuente

1. **Clona el repositorio**:
   ```bash
   git clone https://github.com/FeloSP8/WodifyApp.git
   cd WodifyApp
   ```

2. **Abre el proyecto en Android Studio**:
   ```bash
   # Desde la terminal
   studio .
   
   # O manualmente:
   # Android Studio > File > Open > Selecciona la carpeta del proyecto
   ```

3. **Configura las credenciales** (ver sección [Configuración](#configuración))

4. **Compila y ejecuta**:
   - Conecta tu dispositivo Android o inicia un emulador
   - Click en Run (▶️) o `Shift + F10`

5. **Genera el APK de release** (opcional):
   ```bash
   ./gradlew assembleRelease
   # El APK estará en: app/release/wodify.apk
   ```

---

## ⚙️ Configuración

### 1. Crear el archivo de configuración

El proyecto incluye credenciales sensibles que **NO** están en el repositorio por seguridad. Debes crear el archivo de configuración:

1. Navega a: `app/src/main/python/`

2. Crea un archivo llamado `.env` con el siguiente contenido:

```env
# ============================================
# CONFIGURACIÓN DE CORREO ELECTRÓNICO
# ============================================
EMAIL_REMITENTE=tu_email@gmail.com
EMAIL_CONTRASENA=tu_contraseña_de_aplicacion
EMAIL_DESTINATARIO=destinatario@email.com
EMAIL_SERVIDOR_SMTP=smtp.gmail.com
EMAIL_PUERTO_SMTP=587
EMAIL_ASUNTO=WODs de la semana

# ============================================
# CONFIGURACIÓN DE CROSSFIT DB
# ============================================
CFDB_USERNAME=tu_usuario_crossfitdb
CFDB_PASSWORD=tu_contraseña
CFDB_ID_USER=tu_id_usuario
CFDB_ID_APPLICATION=tu_id_aplicacion

# ============================================
# CONFIGURACIÓN DE BOX N8 (AIMHARDER)
# ============================================
AIMHARDER_MAIL=tu_email_aimharder@email.com
AIMHARDER_PW=tu_contraseña_aimharder
```

### 2. Obtener las credenciales necesarias

#### 📧 Para Gmail (recomendado para envío de correos)

1. Ve a [myaccount.google.com](https://myaccount.google.com)
2. Seguridad > Verificación en 2 pasos (actívala si no lo está)
3. Contraseñas de aplicaciones
4. Genera una contraseña para "Correo" o "Otra aplicación"
5. Usa esa contraseña de 16 caracteres en `EMAIL_CONTRASENA`

#### 🏋️ Para CrossFit DB

1. **Usuario y Contraseña**: Usa tus credenciales de la app CrossFit DB
2. **ID de Usuario**: Necesitarás interceptar una petición de la app:
   - Método 1 (Android con root): Usar apps como HTTP Toolkit
   - Método 2: Contactar al administrador de tu box
   - Método 3: Inspeccionar el tráfico de red durante el login
3. **ID de Aplicación**: Similar al ID de usuario

> **Nota**: Si no tienes acceso a estos IDs, contacta con el desarrollador o administrador de tu box.

#### 🥊 Para Box N8 (AimHarder)

- Usa las mismas credenciales que usas para entrar en [boxn8.aimharder.com](https://boxn8.aimharder.com)

### 3. Verificar la configuración

Para asegurarte de que todo está correctamente configurado:

1. Abre el proyecto en Android Studio
2. Verifica que no hay errores de compilación
3. Ejecuta la app en un dispositivo de prueba
4. Haz clic en "Obtener WODs"
5. Revisa los logs en Logcat para detectar posibles errores

---

## 🚀 Uso

### Uso Básico

1. **Abre la aplicación** Wodify en tu dispositivo Android

2. **Pulsa el botón "Obtener WODs"**
   - La app se conectará automáticamente a ambos gimnasios
   - Obtendrá los WODs de la semana actual (o siguiente si es domingo)
   - Los formateará en un correo HTML elegante
   - Enviará el correo a la dirección configurada

3. **Revisa el estado**
   - ✅ "Correo enviado correctamente" = Todo OK
   - ❌ "Error: ..." = Verifica la configuración o conexión

### Casos de Uso

#### Para Atletas Individuales
- Obtén tus WODs cada lunes para planificar la semana
- Revisa los entrenamientos antes de ir al box
- Compara los WODs de ambos gimnasios

#### Para Coaches
- Envía los WODs semanales a grupos de atletas
- Comparte la programación con otros entrenadores
- Mantén un historial de entrenamientos

#### Para Boxes
- Distribuye la programación semanal a todos los miembros
- Mantén informados a los atletas sobre los entrenamientos
- Genera material promocional para redes sociales

---

## 🏗️ Arquitectura del Proyecto

### Estructura General

```
Wodify/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/wodify/
│   │   │   │   ├── MainActivity.kt          # Actividad principal
│   │   │   │   └── ui/theme/                # Tema y estilos
│   │   │   ├── python/                      # Scripts Python
│   │   │   │   ├── .env                     # Configuración (NO en repo)
│   │   │   │   ├── config.py                # Carga de variables de entorno
│   │   │   │   ├── wod_scraper.py          # Orquestador principal
│   │   │   │   ├── crossfitdb.py           # Scraper para CrossFit DB
│   │   │   │   └── n8.py                    # Scraper para Box N8
│   │   │   ├── res/                         # Recursos (imágenes, strings)
│   │   │   └── AndroidManifest.xml
│   │   └── test/                            # Tests unitarios
│   ├── build.gradle.kts                     # Configuración de Gradle
│   └── proguard-rules.pro
├── gradle/
├── .gitignore
├── build.gradle.kts
├── settings.gradle.kts
└── README.md                                # Este archivo
```

### Stack Tecnológico

#### Frontend (Kotlin)

- **Jetpack Compose**: UI declarativa moderna
- **Material Design 3**: Componentes y estilos
- **Coroutines**: Manejo de operaciones asíncronas
- **Google Fonts**: Tipografía personalizada (Bebas Neue)

#### Backend (Python integrado con Chaquopy)

- **Chaquopy**: Puente Kotlin ↔ Python
- **Requests**: HTTP client para APIs
- **BeautifulSoup4**: Parseo de HTML
- **python-dotenv**: Manejo de variables de entorno
- **smtplib**: Envío de correos

### Flujo de Datos

```
┌─────────────────┐
│   MainActivity  │
│    (Compose)    │
└────────┬────────┘
         │
         ├─ Button Click
         │
         ▼
┌─────────────────┐
│  wod_scraper.py │ ──────┐
│  (Orchestrator) │       │
└────────┬────────┘       │
         │                │
    ┌────┴────┐           │
    │         │           │
    ▼         ▼           │
┌──────┐  ┌──────┐       │
│ n8.py│  │cfdb  │       │
│      │  │.py   │       │
└──┬───┘  └───┬──┘       │
   │          │          │
   │   WODs   │          │
   └────┬─────┘          │
        │                │
        ▼                │
  ┌──────────┐           │
  │  Email   │◄──────────┘
  │ Formatter│
  └────┬─────┘
       │
       ▼
  ┌─────────┐
  │  SMTP   │
  │ Server  │
  └─────────┘
```

---

## 🔍 Cómo Funciona

### Proceso Detallado

#### 1. Inicialización (`MainActivity.onCreate`)

```kotlin
// Configuración del entorno Python
if (!Python.isStarted()) {
    Python.start(AndroidPlatform(this))
}
```

#### 2. Obtención de WODs (`wod_scraper.py`)

**a) Scraping de Box N8** (`n8.py`):
- Autenticación en AimHarder
- Petición GET a la API de actividades
- Parseo de fechas en formato "DD MMM"
- Filtrado por rango semanal
- Limpieza de HTML y formateo

**b) Scraping de CrossFit DB** (`crossfitdb.py`):
- Autenticación con credenciales en Nubapp
- Obtención de token de sesión
- Petición de calendario de actividades
- Extracción de IDs de programas
- Obtención de descripciones de WODs
- Formateo y limpieza

#### 3. Formateo HTML

```python
def formatear_wod_para_correo(contenido):
    # Detecta categorías: STRENGTH, METCON, SKILL
    # Aplica estilos CSS inline
    # Retorna HTML formateado
```

Estilos aplicados:
- **Categorías principales**: Fondo gris claro, borde azul
- **Ejercicios**: CamelCase, identación
- **Secciones (A), B), etc)**: Fondo coloreado

#### 4. Envío de Correo

```python
# Crear mensaje MIME
mensaje = MIMEMultipart()
mensaje["From"] = EMAIL_CONFIG["remitente"]
mensaje["To"] = EMAIL_CONFIG["destinatario"]
mensaje["Subject"] = f"WODs de la Semana..."

# Adjuntar HTML
mensaje.attach(MIMEText(html_final, "html"))

# Enviar vía SMTP
with smtplib.SMTP(...) as servidor:
    servidor.starttls()
    servidor.login(...)
    servidor.send_message(mensaje)
```

---

## 🛠️ Tecnologías Utilizadas

### Android/Kotlin

| Tecnología | Versión | Propósito |
|-----------|---------|-----------|
| Kotlin | 1.9.0 | Lenguaje principal |
| Jetpack Compose | 2024.02.00 | UI Framework |
| Material3 | Latest | Componentes UI |
| Coroutines | Latest | Programación asíncrona |
| Chaquopy | Latest | Integración Python |

### Python

| Librería | Versión | Propósito |
|----------|---------|-----------|
| requests | Latest | Cliente HTTP |
| beautifulsoup4 | Latest | Parseo HTML |
| lxml | Latest | Parser XML/HTML rápido |
| python-dotenv | Latest | Variables de entorno |
| pandas | Latest | Manipulación de datos |
| numpy | Latest | Operaciones numéricas |

### Infraestructura

- **Gradle**: 8.0+ (Build automation)
- **Git**: Control de versiones
- **GitHub**: Repositorio y CI/CD

---

## 📂 Estructura de Archivos

### Archivos Kotlin Principales

#### `MainActivity.kt`
Actividad principal que contiene:
- Inicialización de Python
- UI con Jetpack Compose
- Composables: `WodScraperScreen`, `LoadingState`, `ResultCard`
- Manejo de estados y corutinas

#### `ui/theme/Theme.kt`
Configuración del tema Material Design 3:
- Colores primarios y secundarios
- Modo claro/oscuro
- Tipografía

### Archivos Python Principales

#### `wod_scraper.py`
**Orquestador principal** que:
- Coordina los scrapers de ambos gimnasios
- Determina el rango de fechas
- Formatea los WODs para el correo
- Envía el correo con los WODs

Funciones clave:
- `main()`: Punto de entrada
- `enviar_correo_unificado()`: Generación y envío de HTML
- `formatear_ejercicio()`: Aplica CamelCase a ejercicios

#### `crossfitdb.py`
**Scraper para CrossFit DB** que:
- Se autentica en Nubapp
- Obtiene actividades del calendario
- Extrae descripciones de WODs
- Formatea el contenido

Funciones clave:
- `main()`: Ejecución principal
- `obtener_wod_para_fecha()`: Obtiene WOD de una fecha específica
- `formatear_wod_para_correo()`: Genera HTML del WOD

#### `n8.py`
**Scraper para Box N8** que:
- Se autentica en AimHarder
- Obtiene actividades via API
- Parsea fechas y filtra por rango
- Identifica tipos de WOD (normal, SABAPARTNER, FUNDAY)

Funciones clave:
- `main()`: Ejecución principal
- `login_aimharder()`: Autenticación
- `parsear_fecha_api()`: Convierte fechas de la API
- `formatear_wod_para_correo()`: Genera HTML

#### `config.py`
**Configuración centralizada**:
- Carga variables del archivo `.env`
- Exporta diccionarios `EMAIL_CONFIG` y `CROSSFITDB_CONFIG`
- Manejo de rutas en Android vs entorno local

---

## 🐛 Troubleshooting

### Problemas Comunes

#### ❌ "Error de autenticación en CrossFit DB"

**Causa**: Credenciales incorrectas o IDs inválidos

**Solución**:
1. Verifica que `CFDB_USERNAME` y `CFDB_PASSWORD` sean correctos
2. Asegúrate de que `CFDB_ID_USER` y `CFDB_ID_APPLICATION` están actualizados
3. Prueba loguearte manualmente en la app de CrossFit DB

#### ❌ "No se encontró archivo .env"

**Causa**: El archivo de configuración no existe o está en el lugar incorrecto

**Solución**:
1. Crea el archivo en `app/src/main/python/.env`
2. Asegúrate de que el archivo se llama exactamente `.env` (con el punto inicial)
3. Verifica que tiene los permisos correctos de lectura

#### ❌ "Error al enviar correo"

**Causa**: Configuración SMTP incorrecta o contraseña de aplicación inválida

**Solución**:
1. Si usas Gmail, asegúrate de usar una **contraseña de aplicación**, no tu contraseña normal
2. Verifica que la verificación en 2 pasos está activa
3. Comprueba que `EMAIL_SERVIDOR_SMTP` y `EMAIL_PUERTO_SMTP` son correctos
4. Prueba con otro proveedor SMTP si persiste el error

#### ❌ "No se encontraron WODs"

**Causa**: Fechas fuera de rango o estructura de API cambiada

**Solución**:
1. Verifica que estás buscando en el rango correcto (lunes a viernes/sábado de la semana actual)
2. Revisa los logs en Logcat para ver si hay errores de parseo
3. Comprueba que los gimnasios tienen WODs publicados para esas fechas

#### ❌ "App crashes al pulsar el botón"

**Causa**: Python no inicializado correctamente o error en script

**Solución**:
1. Limpia y reconstruye el proyecto: `Build > Clean Project` > `Build > Rebuild Project`
2. Verifica que todas las dependencias de Chaquopy están instaladas
3. Revisa Logcat para ver el error específico de Python

### Logs y Debugging

Para ver los logs detallados:

1. Abre Android Studio
2. Ve a `View > Tool Windows > Logcat`
3. Filtra por:
   - `WodScraper` para logs del orquestador
   - `WodN8` para logs de Box N8
   - `WodCFDB` para logs de CrossFit DB
   - `WodifyConfig` para logs de configuración

---

## 🗺️ Roadmap

### Versión 5.0 (Planificada)

#### Funcionalidades Nuevas

- [ ] **Base de datos local (Room)**
  - Guardar historial de WODs
  - Búsqueda por fecha, gimnasio o ejercicio
  - Sincronización offline

- [ ] **Notificaciones**
  - Alertas cuando hay nuevos WODs
  - Recordatorios para entrenar
  - WorkManager para tareas en background

- [ ] **Pantallas adicionales**
  - Historial de WODs
  - Configuración de la app
  - Estadísticas de ejercicios

- [ ] **Mejoras UI/UX**
  - Navegación por tabs
  - Animaciones mejoradas
  - Modo oscuro completo
  - Widgets de pantalla principal

- [ ] **Compartir**
  - Compartir WODs en redes sociales
  - Exportar a PDF
  - Compartir con otros atletas

- [ ] **Personalización**
  - Seleccionar qué gimnasios incluir
  - Configurar rango de días (incluir/excluir fines de semana)
  - Personalizar formato del correo

#### Mejoras Técnicas

- [ ] Arquitectura MVVM completa
- [ ] Inyección de dependencias con Hilt
- [ ] Tests unitarios y de integración
- [ ] CI/CD con GitHub Actions
- [ ] Versionado semántico automático

### Ideas Futuras

- Integración con más gimnasios
- Seguimiento de PRs y métricas
- Comunidad de atletas
- Sugerencias de WODs personalizadas

---

## 🤝 Contribuir

¡Las contribuciones son bienvenidas! Este proyecto está abierto a mejoras y nuevas funcionalidades.

### Cómo Contribuir

1. **Fork el proyecto**
   ```bash
   # Haz click en el botón "Fork" en GitHub
   ```

2. **Clona tu fork**
   ```bash
   git clone https://github.com/TU_USUARIO/WodifyApp.git
   cd WodifyApp
   ```

3. **Crea una rama para tu feature**
   ```bash
   git checkout -b feature/mi-nueva-funcionalidad
   ```

4. **Haz tus cambios y commitea**
   ```bash
   git add .
   git commit -m "feat: Añadir funcionalidad X"
   ```

5. **Push a tu fork**
   ```bash
   git push origin feature/mi-nueva-funcionalidad
   ```

6. **Abre un Pull Request**
   - Ve a tu fork en GitHub
   - Click en "Compare & pull request"
   - Describe tus cambios detalladamente

### Guías de Estilo

#### Commits

Seguimos [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: Nueva funcionalidad
fix: Corrección de bug
docs: Cambios en documentación
style: Formateo, comas, etc
refactor: Refactorización de código
test: Añadir tests
chore: Tareas de mantenimiento
```

#### Código Kotlin

- Sigue las [Kotlin Coding Conventions](https://kotlinlang.org/docs/coding-conventions.html)
- Usa nombres descriptivos
- Documenta funciones públicas
- Máximo 120 caracteres por línea

#### Código Python

- Sigue [PEP 8](https://www.python.org/dev/peps/pep-0008/)
- Usa docstrings para funciones
- Type hints cuando sea posible
- Máximo 100 caracteres por línea

---

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo [LICENSE](LICENSE) para más detalles.

```
MIT License

Copyright (c) 2025 Felipe

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 📞 Contacto

**Desarrollador**: Felipe

**Repositorio**: [https://github.com/FeloSP8/WodifyApp](https://github.com/FeloSP8/WodifyApp)

**Issues**: [https://github.com/FeloSP8/WodifyApp/issues](https://github.com/FeloSP8/WodifyApp/issues)

---

## 🙏 Agradecimientos

- **CrossFit DB** por su plataforma de gestión
- **Box N8** por su API accesible
- **Chaquopy** por hacer posible Python en Android
- **Jetpack Compose** por revolucionar el desarrollo de UI en Android
- **La comunidad de CrossFit** por su apoyo y feedback

---

## 📚 Recursos Adicionales

### Documentación Relacionada

- [Jetpack Compose](https://developer.android.com/jetpack/compose)
- [Chaquopy Documentation](https://chaquo.com/chaquopy/doc/current/)
- [Material Design 3](https://m3.material.io/)
- [Python Requests](https://docs.python-requests.org/)
- [Beautiful Soup](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)

### Proyectos Relacionados

- [Versión básica (legacy-email-only)](https://github.com/FeloSP8/WodifyApp/tree/legacy-email-only)

---

<div align="center">

**Si este proyecto te ha sido útil, considera darle una ⭐ en GitHub**

Hecho con ❤️ y 💪 por atletas, para atletas

</div>

