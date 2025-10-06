# 🤝 Guía de Contribución

¡Gracias por tu interés en contribuir a Wodify! Este documento proporciona directrices para contribuir al proyecto.

## 📋 Tabla de Contenidos

- [Código de Conducta](#código-de-conducta)
- [¿Cómo Puedo Contribuir?](#cómo-puedo-contribuir)
- [Proceso de Desarrollo](#proceso-de-desarrollo)
- [Guías de Estilo](#guías-de-estilo)
- [Reportar Bugs](#reportar-bugs)
- [Sugerir Mejoras](#sugerir-mejoras)
- [Pull Requests](#pull-requests)

## 📜 Código de Conducta

Este proyecto se adhiere a un código de conducta. Al participar, se espera que mantengas un ambiente respetuoso y profesional.

### Nuestros Compromisos

- **Respetar** a todos los contribuyentes
- **Ser abiertos** a diferentes puntos de vista
- **Aceptar críticas constructivas** con gracia
- **Enfocarnos** en lo que es mejor para la comunidad

## 🚀 ¿Cómo Puedo Contribuir?

### 1. Reportar Bugs

Los bugs se rastrean como [GitHub Issues](https://github.com/FeloSP8/WodifyApp/issues). Antes de crear un issue:

- **Busca** si ya existe un issue similar
- **Verifica** que no esté ya solucionado en la rama `master`
- **Incluye** toda la información necesaria (ver plantilla abajo)

#### Plantilla para Reportar Bugs

```markdown
**Descripción del Bug**
Una descripción clara y concisa del bug.

**Pasos para Reproducir**
1. Ir a '...'
2. Click en '....'
3. Ver error

**Comportamiento Esperado**
Lo que esperabas que pasara.

**Capturas de Pantalla**
Si aplica, añade capturas de pantalla.

**Entorno:**
 - Dispositivo: [ej. Samsung Galaxy S21]
 - OS: [ej. Android 13]
 - Versión de la App: [ej. 4.1.0]

**Logs**
```
Incluye logs relevantes de Logcat
```

**Información Adicional**
Cualquier otro contexto sobre el problema.
```

### 2. Sugerir Mejoras

Las sugerencias de mejoras también se rastrean como GitHub Issues. Antes de crear una sugerencia:

- **Verifica** que la funcionalidad no exista ya
- **Explica** el caso de uso claramente
- **Describe** la solución propuesta

#### Plantilla para Sugerencias

```markdown
**¿Tu sugerencia está relacionada con un problema?**
Ej. "Es frustrante cuando..."

**Describe la solución que te gustaría**
Una descripción clara de lo que quieres que pase.

**Describe alternativas que has considerado**
Otras soluciones o funcionalidades que has considerado.

**Contexto Adicional**
Cualquier otro contexto o capturas sobre la sugerencia.
```

### 3. Contribuir con Código

#### Áreas donde Puedes Ayudar

- 🐛 **Corrección de bugs**
- ✨ **Nuevas funcionalidades**
- 📝 **Mejoras en documentación**
- 🎨 **Mejoras en UI/UX**
- 🧪 **Tests unitarios/integración**
- 🌐 **Internacionalización**

## 🔧 Proceso de Desarrollo

### 1. Fork del Repositorio

```bash
# Click en "Fork" en GitHub, luego:
git clone https://github.com/TU_USUARIO/WodifyApp.git
cd WodifyApp
```

### 2. Configurar el Proyecto

```bash
# Añadir el repositorio original como upstream
git remote add upstream https://github.com/FeloSP8/WodifyApp.git

# Verificar remotes
git remote -v
```

### 3. Crear una Rama

```bash
# Actualizar master
git checkout master
git pull upstream master

# Crear nueva rama
git checkout -b tipo/descripcion-breve

# Ejemplos:
git checkout -b feat/historial-wods
git checkout -b fix/crash-en-envio
git checkout -b docs/mejorar-readme
```

#### Convención de Nombres de Ramas

- `feat/` - Nueva funcionalidad
- `fix/` - Corrección de bug
- `docs/` - Cambios en documentación
- `style/` - Cambios de formateo
- `refactor/` - Refactorización
- `test/` - Añadir tests
- `chore/` - Tareas de mantenimiento

### 4. Hacer Cambios

```bash
# Hacer tus cambios
# ...

# Añadir archivos modificados
git add .

# Commit con mensaje descriptivo
git commit -m "feat: Añadir historial de WODs"
```

### 5. Mantener tu Rama Actualizada

```bash
# Obtener cambios del repositorio original
git fetch upstream

# Rebase con master
git rebase upstream/master

# Si hay conflictos, resuélvelos y:
git rebase --continue
```

### 6. Push a tu Fork

```bash
git push origin tu-rama

# Si hiciste rebase:
git push --force-with-lease origin tu-rama
```

### 7. Crear Pull Request

1. Ve a tu fork en GitHub
2. Click en "Compare & pull request"
3. Rellena la plantilla del PR
4. Espera la revisión

## 📝 Guías de Estilo

### Commits

Seguimos [Conventional Commits](https://www.conventionalcommits.org/):

```
tipo(alcance opcional): descripción breve

[cuerpo opcional]

[pie opcional]
```

#### Tipos de Commits

- `feat`: Nueva funcionalidad
- `fix`: Corrección de bug
- `docs`: Cambios en documentación
- `style`: Formateo, punto y coma, etc (no cambios de código)
- `refactor`: Refactorización (ni fix ni feat)
- `perf`: Mejora de performance
- `test`: Añadir o corregir tests
- `build`: Cambios en build system o dependencias
- `ci`: Cambios en CI
- `chore`: Otras tareas (actualizar .gitignore, etc)

#### Ejemplos de Buenos Commits

```bash
feat: Añadir pantalla de historial de WODs

fix: Corregir crash al enviar correo sin conexión

docs: Actualizar guía de configuración con más ejemplos

refactor: Extraer lógica de formateo a función separada

style: Aplicar formato Kotlin a MainActivity

test: Añadir tests para parseo de fechas de N8

chore: Actualizar dependencia de Compose a 2024.02.00
```

### Código Kotlin

#### Convenciones Generales

```kotlin
// ✅ CORRECTO

// Nombres de clases: PascalCase
class WodRepository { }

// Nombres de funciones y variables: camelCase
fun fetchWods() { }
val todayDate = Date()

// Constantes: UPPER_SNAKE_CASE
const val MAX_RETRIES = 3

// Parámetros privados con guion bajo
class User(private val _name: String) {
    val name: String get() = _name
}
```

#### Composables

```kotlin
// ✅ CORRECTO
@Composable
fun WodCard(
    wod: Wod,
    modifier: Modifier = Modifier,
    onWodClick: (Wod) -> Unit = {}
) {
    Card(modifier = modifier) {
        // contenido
    }
}

// ❌ INCORRECTO
@Composable
fun wodCard(wod: Wod) { // lowercase
    // ...
}
```

#### Documentación

```kotlin
/**
 * Obtiene los WODs de la semana actual desde ambos gimnasios.
 *
 * @param includeWeekends Si true, incluye sábado y domingo
 * @return Lista de WODs ordenados por fecha, o null si falla
 * @throws NetworkException Si no hay conexión a internet
 */
suspend fun fetchWeeklyWods(
    includeWeekends: Boolean = false
): List<Wod>? {
    // implementación
}
```

### Código Python

#### Convenciones Generales

```python
# ✅ CORRECTO

# Nombres de funciones y variables: snake_case
def fetch_wods():
    pass

current_date = datetime.now()

# Nombres de clases: PascalCase
class WodScraper:
    pass

# Constantes: UPPER_SNAKE_CASE
MAX_RETRIES = 3
API_URL = "https://api.example.com"
```

#### Docstrings

```python
def enviar_correo_unificado(wods_n8, wods_crossfitdb, lunes_fmt, viernes_fmt):
    """
    Envía un correo con los WODs de ambos gimnasios en formato HTML.
    
    Args:
        wods_n8 (list): Lista de WODs de Box N8
        wods_crossfitdb (list): Lista de WODs de CrossFit DB
        lunes_fmt (str): Fecha del lunes en formato DD/MM/YYYY
        viernes_fmt (str): Fecha del viernes en formato DD/MM/YYYY
    
    Returns:
        str: Mensaje de éxito o error
        
    Raises:
        smtplib.SMTPException: Si falla el envío del correo
    """
    # implementación
```

#### Type Hints

```python
from typing import List, Optional, Dict

def obtener_wod_para_fecha(
    fecha: datetime, 
    session_token: str,
    exportar_html: bool = False
) -> Optional[Dict[str, Any]]:
    """Obtiene WOD para una fecha específica."""
    # implementación
```

### Formateo

#### Kotlin

- Usa el formateador de Android Studio (Ctrl+Alt+L / Cmd+Option+L)
- Máximo 120 caracteres por línea
- Indentación: 4 espacios

#### Python

- Sigue PEP 8
- Usa `black` para formateo automático:
  ```bash
  pip install black
  black app/src/main/python/
  ```
- Máximo 100 caracteres por línea
- Indentación: 4 espacios

## 🐛 Reportar Bugs

### Antes de Reportar

1. **Actualiza** a la última versión
2. **Busca** en issues existentes
3. **Reproduce** el bug de forma consistente
4. **Recopila** logs de Logcat

### Información Necesaria

- **Descripción clara** del problema
- **Pasos exactos** para reproducir
- **Comportamiento esperado vs actual**
- **Entorno**: Dispositivo, OS, versión de app
- **Logs** de Logcat
- **Capturas de pantalla** si es aplicable

## 💡 Sugerir Mejoras

### Qué Incluir

1. **Problema que resuelve** o necesidad que cubre
2. **Descripción detallada** de la funcionalidad
3. **Casos de uso** específicos
4. **Mockups o bocetos** si es UI
5. **Alternativas consideradas**

### Prioritización

Las sugerencias se priorizan según:
- 🔴 **Alta**: Afecta a todos los usuarios o funcionalidad crítica
- 🟡 **Media**: Mejora significativa pero no crítica
- 🟢 **Baja**: Nice to have, mejora menor

## 🔀 Pull Requests

### Antes de Enviar

- [ ] El código compila sin errores
- [ ] Se ejecuta sin crashes
- [ ] Sigue las guías de estilo
- [ ] Está documentado apropiadamente
- [ ] Se han añadido tests si aplica
- [ ] La rama está actualizada con `master`
- [ ] El commit sigue Conventional Commits

### Plantilla de PR

```markdown
## Descripción
Resumen breve de los cambios.

## Tipo de Cambio
- [ ] Bug fix (cambio no-breaking que corrige un issue)
- [ ] Nueva funcionalidad (cambio no-breaking que añade funcionalidad)
- [ ] Breaking change (fix o feature que causaría que funcionalidad existente no funcione como se esperaba)
- [ ] Documentación

## ¿Cómo se Ha Probado?
Describe las pruebas que ejecutaste.

## Checklist
- [ ] Mi código sigue las guías de estilo del proyecto
- [ ] He realizado una auto-revisión de mi código
- [ ] He comentado mi código, especialmente en áreas difíciles
- [ ] He hecho cambios correspondientes en la documentación
- [ ] Mis cambios no generan nuevos warnings
- [ ] He añadido tests que prueban que mi fix es efectivo o que mi feature funciona

## Screenshots (si aplica)
Añade screenshots de cambios UI.

## Issues Relacionados
Closes #123
Fixes #456
```

### Proceso de Revisión

1. **Revisión automática**: CI checks (si están configurados)
2. **Revisión de código**: Un mantenedor revisará tu PR
3. **Cambios solicitados**: Si se solicitan cambios, actualiza tu PR
4. **Aprobación**: Una vez aprobado, se hará merge

### Después del Merge

- Tu PR será fusionado a `master`
- Se incluirá en la próxima release
- Serás añadido a la lista de contribuyentes

## 🏆 Reconocimiento

Todos los contribuyentes serán:
- ✨ Añadidos a la sección de créditos
- 📝 Mencionados en las release notes
- 🙏 Agradecidos públicamente

## ❓ Preguntas

Si tienes preguntas sobre cómo contribuir:

1. **Revisa** esta guía completa
2. **Busca** en issues existentes
3. **Abre** un nuevo issue con la etiqueta `question`
4. **Contacta** al mantenedor principal

---

## 📚 Recursos Adicionales

- [GitHub Flow](https://guides.github.com/introduction/flow/)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [Kotlin Coding Conventions](https://kotlinlang.org/docs/coding-conventions.html)
- [PEP 8 - Style Guide for Python](https://www.python.org/dev/peps/pep-0008/)
- [How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/)

---

**¡Gracias por contribuir a Wodify!** 🎉

Cada contribución, sin importar cuán pequeña sea, hace que este proyecto sea mejor para toda la comunidad de CrossFit.

