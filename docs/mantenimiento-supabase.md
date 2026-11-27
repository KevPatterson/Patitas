# Mantenimiento Diario de Supabase

## Objetivo
Mantener activo el proyecto de Supabase para evitar que sea pausado por inactividad. Los proyectos gratuitos de Supabase se pausan automáticamente después de 7 días sin actividad.

## Configuración

### 1. Configurar Secrets en GitHub
El workflow necesita acceso a las variables de Supabase. Configura los siguientes secrets en el repositorio de GitHub:

1. Ve a tu repositorio en GitHub
2. Haz clic en **Settings** → **Secrets and variables** → **Actions**
3. Haz clic en **New repository secret**
4. Agrega estos dos secrets:

```
Nombre: VITE_SUPABASE_URL
Valor: (tu URL de Supabase, ej: https://abc123.supabase.co)
```

```
Nombre: VITE_SUPABASE_ANON_KEY
Valor: (tu clave anónima de Supabase)
```

### 2. Verificar valores
Los valores correctos se pueden encontrar en:
1. Dashboard de Supabase → Project Settings → API
2. O en el archivo `.env.example` del proyecto:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`

### 3. Probar el workflow
Una vez configurados los secrets:
1. Ve a la pestaña **Actions** en GitHub
2. Encuentra el workflow "Mantenimiento Diario Supabase"
3. Haz clic en **Run workflow** → **Run workflow**

## Cómo funciona

### Frecuencia
- Se ejecuta **diariamente a las 03:00 UTC**
- Se puede ejecutar manualmente cuando sea necesario

### Qué hace
1. Obtiene las credenciales de Supabase (de secrets o de .env.example)
2. Hace una petición HTTP a la API REST de Supabase
3. Consulta la tabla `profiles` (o verifica que la API responda)
4. Registra el resultado

### Lógica de fallback
- Primero intenta usar los **secrets de GitHub**
- Si no existen, lee del archivo `.env.example`
- Si ninguna opción funciona, el workflow falla con instrucciones

## Monitoreo
- Revisa la pestaña **Actions** periódicamente
- Los logs muestran si Supabase responde correctamente
- Códigos HTTP esperados: 200, 201, 204 o 404 (API existe)

## Solución de problemas

### Error: "No se pueden obtener las variables de Supabase"
- Verifica que los secrets están configurados correctamente
- Los nombres deben ser exactamente: `VITE_SUPABASE_URL` y `VITE_SUPABASE_ANON_KEY`
- Los valores deben coincidir con los de tu proyecto de Supabase

### Error: "Supabase no responde correctamente"
- Verifica que tu proyecto de Supabase esté activo
- Revisa que la URL sea correcta
- Verifica que la clave anónica sea válida

### El workflow se ejecuta pero Supabase sigue pausándose
- Asegúrate de que el cron esté configurado correctamente (diario)
- Verifica los logs del workflow para ver si hay errores
- Considera aumentar la frecuencia si es necesario (modificar el cron)

## Modificación del cron
Para cambiar la frecuencia, edita el archivo `.github/workflows/daily-maintenance.yml`:

```yaml
schedule:
  - cron: '0 3 * * *'  # Diario a las 03:00 UTC
```

Opciones comunes:
- `'0 */6 * * *'` - Cada 6 horas
- `'0 */12 * * *'` - Cada 12 horas
- `'0 0,12 * * *'` - 2 veces al día (00:00 y 12:00 UTC)

## Consideraciones de seguridad
- Las credenciales se almacenan como secrets de GitHub (encriptadas)
- Solo se usan para peticiones de lectura a la API
- No se exponen en los logs (se muestran parcialmente con `***`)
- La clave anónima es segura para usar públicamente (RLS protege los datos)

## Recursos
- [Documentación de Supabase - Proyectos pausados](https://supabase.com/docs/guides/platform/free-plan#paused-projects)
- [GitHub Actions - Secrets](https://docs.github.com/en/actions/security-guides/using-secrets-in-github-actions)
- [GitHub Actions - Schedule events](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows#schedule)