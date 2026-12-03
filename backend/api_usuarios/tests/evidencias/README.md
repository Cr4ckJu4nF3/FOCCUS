# Evidencia: pruebas de acceso con y sin token

## Ejecución en Postman (extensión de VS Code)

Colección existente "FOCCUS - Pruebas API local", pruebas sin sesión: `/users` con JWT malformado,
`/projects`, `/roles` y `/guiones` sin token. Resultado: **5 de 5 pasaron**, todas con 401.

![Runner de Postman: 5 pruebas pasadas](./postman_extension_resultado.jpg)

## Ejecución con Newman de la colección nueva

Colección: [`FOCCUS_API_local.postman_collection.json`](../FOCCUS_API_local.postman_collection.json)

![Resultado de la carpeta "2. Acceso con y sin token"](./postman_acceso_token.png)

| Caso | Resultado esperado |
|------|--------------------|
| `GET /guiones` sin token | 401 |
| `GET /guiones` con token malformado | 401 |
| `GET /guiones` con token válido + `X-Project-Id` | 200 |
| `GET /guiones` con token válido y sin proyecto | 400 |
| `GET /guiones` con token válido en un proyecto ajeno | 403 |
| `GET /users` sin token | 401 |
| `GET /roles` con token válido | 200 |

## Cómo se obtiene el token

1. Carpeta **1. Obtener token**: ejecutar 1.1 (login) y 1.2 (envía el código 2FA al correo).
2. Poner el código recibido en la variable `codigo_2fa` y ejecutar 1.3. El `access_token` se guarda solo.
3. Verificar que `id_project` sea un proyecto del usuario y ejecutar la carpeta **2**.

Las peticiones heredan `Authorization: Bearer {{access_token}}` desde la colección. Las rutas por
proyecto además exigen el header `X-Project-Id` (sin él responden 400, no 401).

## Cómo se generó esta captura

La captura es de la ejecución con Newman (el runner de línea de comandos de Postman) de la carpeta 2,
con un token de 30 minutos firmado localmente, ya que el código 2FA llega por correo:

```powershell
npx newman run FOCCUS_API_local.postman_collection.json --folder "2. Acceso con y sin token" --env-var "access_token=<jwt>"
```
