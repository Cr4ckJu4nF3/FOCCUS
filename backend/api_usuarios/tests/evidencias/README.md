# Evidencia: acceso a rutas protegidas con y sin token (Postman)

Capturas tomadas en Postman (extensión de VS Code) contra el backend local `http://127.0.0.1:8000`,
con la colección "FOCCUS - Pruebas API local". El token sale del flujo real: login, código 2FA enviado
al correo y verificación (carpeta 3 de la colección).

## Sin token: no debe dar acceso (401)

| Ruta | Resultado | Captura |
|------|-----------|---------|
| `GET /users` | 401 "No autenticado. Falta el token de acceso." | [01](./01_users_sin_token.png) |
| `GET /projects` | 401 | [02](./02_projects_sin_token.png) |
| `GET /roles` | 401 | [03](./03_roles_sin_token.png) |
| `GET /guiones` | 401 | [04](./04_guiones_sin_token.png) |

## Con token: sí da acceso (200)

| Ruta | Resultado | Captura |
|------|-----------|---------|
| `GET /roles` | 200 | [05](./05_roles_con_token.png) |
| `GET /users/{id}/projects` | 200, proyectos del usuario | [06](./06_users_projects_con_token.png) |
| `GET /projects` (admin) | 200 | [07](./07_projects_admin_con_token.png) |
| `GET /guiones` con `Authorization: Bearer` + `X-Project-Id: proj0004` | 200, lista de guiones | [09](./09_guiones_con_token_200.png) |

## Caso que confundió en la presentación

Las rutas de un proyecto (como `/guiones`) piden **dos** cosas: el token **y** el proyecto activo
(`X-Project-Id` o `?id_project=`). Con token válido pero sin proyecto, la respuesta es **400
"Falta indicar el proyecto activo"**. No es un fallo del token: el 401 ya no aparece.
Ver [08](./08_guiones_token_sin_proyecto.png). Si el proyecto no pertenece al usuario, responde 403.

## Otras evidencias

- Runner de Postman con las 5 pruebas de "Seguridad sin sesión": [postman_extension_resultado.jpg](./postman_extension_resultado.jpg).
- Ejecución con Newman de [`FOCCUS_API_local.postman_collection.json`](../FOCCUS_API_local.postman_collection.json)
  (colección nueva con el flujo de token y los casos 401/200/400/403): [postman_acceso_token.png](./postman_acceso_token.png).

## Cómo obtener el token en Postman

1. Carpeta **3. Flujo con sesión real**: ejecutar 3.1 (login) y 3.2 (envía el código 2FA al correo).
2. Poner el código recibido en el body de 3.3 y ejecutarla: el `access_token` se guarda solo.
3. Las peticiones protegidas usan `Authorization: Bearer {{access_token}}`.
