# 📝 Guía de Configuración - Archivo .env

Este documento explica cómo configurar el archivo `.env` necesario para que Wodify funcione correctamente.

## 📍 Ubicación del Archivo

El archivo `.env` debe estar ubicado en:
```
app/src/main/python/.env
```

## 📋 Plantilla Completa

Crea un archivo llamado `.env` con el siguiente contenido:

```env
# ============================================
# CONFIGURACIÓN DE CORREO ELECTRÓNICO
# ============================================
EMAIL_REMITENTE=tu_email@gmail.com
EMAIL_CONTRASENA=xxxx xxxx xxxx xxxx
EMAIL_DESTINATARIO=destinatario@email.com
EMAIL_SERVIDOR_SMTP=smtp.gmail.com
EMAIL_PUERTO_SMTP=587
EMAIL_ASUNTO=WODs de la semana

# ============================================
# CONFIGURACIÓN DE CROSSFIT DB (NUBAPP)
# ============================================
CFDB_USERNAME=tu_usuario_crossfitdb
CFDB_PASSWORD=tu_contraseña
CFDB_ID_USER=123456
CFDB_ID_APPLICATION=12345

# ============================================
# CONFIGURACIÓN DE BOX N8 (AIMHARDER)
# ============================================
AIMHARDER_MAIL=tu_email@email.com
AIMHARDER_PW=tu_contraseña_aimharder
```

## 🔐 Cómo Obtener las Credenciales

### 1. Configuración de Gmail

#### Paso 1: Habilitar Verificación en 2 Pasos
1. Ve a [myaccount.google.com](https://myaccount.google.com)
2. En el menú lateral, selecciona **"Seguridad"**
3. Busca **"Verificación en 2 pasos"**
4. Si no está activada, actívala siguiendo las instrucciones

#### Paso 2: Generar Contraseña de Aplicación
1. En la misma sección de Seguridad, busca **"Contraseñas de aplicaciones"**
2. Selecciona aplicación: **"Correo"**
3. Selecciona dispositivo: **"Otro (nombre personalizado)"**
4. Pon un nombre como "Wodify App"
5. Google generará una contraseña de 16 caracteres
6. **Copia esta contraseña** y úsala en `EMAIL_CONTRASENA`

> **Importante**: Usa la contraseña de aplicación, **NO** tu contraseña normal de Gmail

#### Ejemplo:
```env
EMAIL_REMITENTE=mi.email@gmail.com
EMAIL_CONTRASENA=abcd efgh ijkl mnop
EMAIL_DESTINATARIO=mi.email@gmail.com
```

### 2. Configuración de CrossFit DB

#### Credenciales Básicas
- `CFDB_USERNAME`: Tu usuario de la app CrossFit DB
- `CFDB_PASSWORD`: Tu contraseña de la app CrossFit DB

#### IDs Técnicos

Los IDs son más difíciles de obtener. Aquí las opciones:

##### Opción A: Usando HTTP Toolkit (Android con Root o Emulador)
1. Instala [HTTP Toolkit](https://httptoolkit.tech/)
2. Conecta tu dispositivo Android
3. Abre la app CrossFit DB e inicia sesión
4. Captura las peticiones HTTP
5. Busca peticiones a `sport.nubapp.com/api/`
6. En los parámetros de las peticiones, encontrarás:
   - `id_user`: Tu ID de usuario
   - `id_application`: ID de tu box

##### Opción B: Usando ADB y Logcat
1. Conecta tu dispositivo Android
2. Habilita **Depuración USB** en el dispositivo
3. Ejecuta:
   ```bash
   adb logcat | grep -i "nubapp\|id_user\|id_application"
   ```
4. Abre la app CrossFit DB e inicia sesión
5. Busca en los logs los valores de los IDs

##### Opción C: Contactar al Administrador
Si las opciones anteriores son muy técnicas:
1. Contacta al administrador de tu box CrossFit DB
2. Solicita tu `id_user` y el `id_application` del box
3. Muchos administradores tienen acceso a esta información

#### Ejemplo:
```env
CFDB_USERNAME=juanperez
CFDB_PASSWORD=mipassword123
CFDB_ID_USER=789012
CFDB_ID_APPLICATION=54321
```

### 3. Configuración de Box N8 (AimHarder)

Esta es la más sencilla:

1. Ve a [boxn8.aimharder.com](https://boxn8.aimharder.com)
2. Inicia sesión con tus credenciales
3. Usa **el mismo email y contraseña** en el archivo `.env`

#### Ejemplo:
```env
AIMHARDER_MAIL=juan.perez@email.com
AIMHARDER_PW=mipasswordN8
```

## ✅ Verificación de la Configuración

### Checklist

- [ ] El archivo se llama exactamente `.env` (con el punto inicial)
- [ ] Está ubicado en `app/src/main/python/.env`
- [ ] No tiene extensión (no es `.env.txt`)
- [ ] Todas las líneas tienen formato `CLAVE=valor` (sin espacios alrededor del `=`)
- [ ] No hay líneas en blanco al final del archivo
- [ ] Las contraseñas no tienen comillas
- [ ] Los IDs son números sin comillas

### Prueba la Configuración

1. Abre el proyecto en Android Studio
2. Ejecuta la app en un dispositivo o emulador
3. Pulsa el botón **"Obtener WODs"**
4. Observa los logs en Logcat:
   - Busca `WodifyConfig` para verificar que el `.env` se cargó
   - Busca `WodScraper` para ver el progreso general
   - Busca errores específicos si algo falla

### Errores Comunes

#### ❌ "No se encuentra el archivo .env"
**Solución**: Verifica la ubicación exacta del archivo

#### ❌ "Fallo al cargar .env"
**Solución**: Revisa que el formato sea correcto (CLAVE=valor, sin espacios)

#### ❌ "Error de autenticación Gmail"
**Solución**: 
- Usa contraseña de aplicación, no la contraseña normal
- Verifica que la verificación en 2 pasos está activa

#### ❌ "Error de autenticación CrossFit DB"
**Solución**:
- Verifica usuario y contraseña
- Asegúrate de que los IDs son correctos
- Prueba loguearte en la app oficial

## 🔒 Seguridad

### Buenas Prácticas

✅ **SÍ:**
- Usa contraseñas de aplicación para Gmail
- Mantén el archivo `.env` en local (no lo subas a GitHub)
- Cambia las contraseñas regularmente
- Usa un email específico para la app si es posible

❌ **NO:**
- No compartas tu archivo `.env` con nadie
- No lo subas a repositorios públicos
- No uses tu contraseña principal de Gmail
- No guardes el archivo en la nube sin encriptar

### ¿Qué pasa si accidentalmente subo mi .env?

1. **Cambio inmediato de contraseñas**:
   - Cambia la contraseña de Gmail
   - Revoca la contraseña de aplicación
   - Cambia las contraseñas de CrossFit DB y AimHarder

2. **Elimina el archivo del historial de Git**:
   ```bash
   git filter-branch --force --index-filter \
   "git rm --cached --ignore-unmatch app/src/main/python/.env" \
   --prune-empty --tag-name-filter cat -- --all
   
   git push --force --all
   ```

3. **Verifica que está en .gitignore**:
   ```bash
   echo "app/src/main/python/.env" >> .gitignore
   git add .gitignore
   git commit -m "Asegurar que .env está ignorado"
   ```

## 📞 Soporte

Si tienes problemas con la configuración:

1. **Revisa la sección de [Troubleshooting](README.md#troubleshooting)** en el README principal
2. **Abre un issue** en [GitHub Issues](https://github.com/FeloSP8/WodifyApp/issues)
3. **NUNCA** incluyas tus credenciales reales en los issues

---

**Última actualización**: Enero 2025

