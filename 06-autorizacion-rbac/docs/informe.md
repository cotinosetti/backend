# Módulo 06 - Autorización RBAC
## Objetivo
Implementar los controles de autorización del sistema según
los roles de los usuarios, los permisos del token, la empresa
a la que pertenecen y la propiedad de los documentos.

## Implementación
Se completaron los cuatro archivos solicitados en la consigna.

### dependencies.py
Se implementaron las siguientes funciones:
- `require_role`: verifica que el usuario tenga el rol requerido.
- `require_scope`: verifica que el token contenga el permiso requerido.
Si alguna de estas condiciones no se cumple, se devuelve un 403(error de)

### users_controller.py
Se agregaron las validaciones para que solamente los usuarios
con rol Admin puedan consultar usuarios y modificar sus roles.
También se verifica el `tenant_id` para impedir que un usuario
Admin pueda gestionar usuarios de otra empresa.

### documents_controller.py
Se implementaron las siguientes validaciones:
- Scope `write` para crear, editar, publicar y eliminar documentos.
- Pertenencia del documento a la misma empresa.
- Acceso a documentos privados solamente para el dueño o Admin.
- Edición y publicación solamente para el dueño o Admin.
- Eliminación de documentos solamente para Admin con scope `write`.
El control a nivel de objeto (object-level) permite verificar
si el usuario tiene permiso sobre un documento específico.

### authz.ts
Se completaron las funciones que controlan las acciones
disponibles en el frontend.
| Función | Validación |
|---|---|
| scopeAllowsWrite | El token contiene el permiso write. |
| canManageUsers | El usuario es Admin. |
| canChangeRole | El usuario es Admin. |
| canDelete | El usuario es Admin. |
| canEdit | El usuario es el dueño o Admin. |
| canPublish | El usuario es el dueño o Admin. |
Estas funciones controlan las acciones disponibles en la interfaz.
Las validaciones de seguridad se realizan en el backend.

## Decisiones de diseño
### ¿Por qué 401 es diferente de 403?
El 401 indica que el usuario no está autenticado correctamente.
El 403 indica que el usuario está autenticado, pero no tiene
permiso para realizar la operación.

### ¿Por qué el rol se lee de storage y el scope del token?
El rol se lee de storage porque puede cambiar durante una sesión
y el cambio debe aplicarse inmediatamente.
El scope se lee del token porque indica los permisos con los
que fue generado. Por ejemplo, un Admin puede tener un token
con permiso de solo lectura.

### ¿Por qué el 404 va antes que el 403?
Al buscar un documento, primero se verifica si existe.
Si no existe, se devuelve un 404. Si existe, se verifica
si el usuario tiene permiso para acceder a él.
Si no tiene permiso, se devuelve un 403.

## Casos evaluados
| Nº | Caso de prueba | Resultado esperado |
|---|---|---|
| 1 | Viewer consulta documentos públicos de su empresa | 200 |
| 2 | Viewer intenta consultar documentos privados ajenos | 403 |
| 3 | Viewer intenta crear un documento | 403 |
| 4 | Editor crea un documento | 201 |
| 5 | Editor edita un documento propio | 200 |
| 6 | Editor publica un documento propio | 200 |
| 7 | Editor intenta eliminar un documento | 403 |
| 8 | Admin consulta usuarios de su empresa | 200 |
| 9 | Admin modifica el rol de un usuario | 200 |
| 10 | Admin elimina un documento de su empresa con scope write | 200 |
| 11 | Admin con scope read intenta crear un documento | 403 |
| 12 | Usuario intenta acceder a documentos de otra empresa | 403 |
| 13 | Solicitud sin token | 401 |
| 14 | Solicitud con token inválido | 401 |

## Ejecución
Desde la carpeta `06-autorizacion-rbac`, iniciar el proyecto:
```bash
docker compose up --build
```
Con el proyecto funcionando, ejecutar el script desde Git Bash:
```bash
bash scripts/verificar_authz.sh
```
Para realizar las pruebas desde el frontend, ingresar a:
http://localhost:5173

## Resultados
Se ejecutó el script de verificación proporcionado por la cátedra.
```text
RESULTADO: 44 de 44 checkpoints OK
```
- Comprobaciones ejecutadas: 44.
- Comprobaciones aprobadas: 44.
- Comprobaciones fallidas: 0.
- Porcentaje de aprobación: 100 %.
También se realizaron pruebas manuales desde el frontend
con los roles Viewer, Editor y Admin.

## Error detectado durante las pruebas
Durante las pruebas desde el frontend se detectó un error 401
al intentar crear un documento con el rol Editor.
El problema se encontraba en `frontend/src/api.ts`, donde
se sobrescribían los encabezados que contenían el token.
Código original:
```typescript
const res = await fetch(url, { method, headers, ...init });
```
Código corregido:
```typescript
const res = await fetch(url, { ...init, method, headers });
```
Al modificar el orden, se evita que `init` sobrescriba
los encabezados que contienen el token de autorización.
Después de realizar este cambio, se comprobó el funcionamiento
de la creación y edición de documentos y del cambio de roles.
Esta corrección es adicional a los cuatro archivos solicitados
en la consigna.

## Evidencias

### Verificación automática
- ![Comprobaciones del verificador](capturas/evidencia-verificador1.png)
- ![Resultado final del verificador](capturas/evidencia-verificador2.png)

### Inicio de sesión
- ![Inicio de sesiom](capturas/frontend-login.png)

### Viewer
- ![Permisos del viewer](capturas/pantalla-viewer.png)

### Editor
- ![Permisos del editor](capturas/pantalla-editor.png)
- ![Creacion de documento](capturas/editor-crear-documento.png)
- ![Edicion de documento](capturas/editor-editar-documento.png)
- ![Publicacion de documento](capturas/editor-publicar-documento.png)

### Admin
- ![Permisos de admin](capturas/pantalla-admin.png)
- ![Modificacion de rol](capturas/admin-modificar-rol.png)

### Error detectado
- ![Error 401. Previo a la modificacion del archivo api.ts](<capturas/editor-error-401(se modifico el archivo api.ts para salvar el error).png>)

## Conclusión
Se implementaron los controles de autorización solicitados
y se obtuvieron las 44 comprobaciones correctas.
Las pruebas manuales permitieron verificar los permisos
de los tres roles desde el frontend y detectar un error
adicional en el envío del token de autorización.