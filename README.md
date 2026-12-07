# FrontEnd1_Login

Cliente web minimalista en **HTML5**, **CSS3** y **JavaScript (ES Modules)** para probar autenticación basada en **JWT** consumiendo la API de `BackEndApiUsuario`.

---

## Funcionalidades

- Inicio de sesión contra el endpoint `POST /api/token/`.
- Almacenamiento del `access_token` en `localStorage`.
- Consulta automática del perfil autenticado (`GET /api/perfil/`) enviando el encabezado `Authorization: Bearer <token>`.
- Cierre de sesión eliminando el token guardado.

---

## Estructura del proyecto

```text
FrontEnd1_Login/
├── index.html   # Interfaz de login y vista protegida de perfil
├── api.js       # Cliente fetch con manejo de JWT y errores 401
├── auth.js      # Funciones login(), obtenerPerfil() y logout()
└── main.js      # Lógica de eventos del DOM y verificación de sesión
```

> El cliente apunta por defecto a `http://127.0.0.1:8000/api` (definido en `api.js`).

---

## Cómo ejecutarlo en local

> **Importante:** Al usar `<script type="module">`, los navegadores bloquean la carga de módulos si abres `index.html` directamente con doble clic (`file://`). Debes servirlo mediante un servidor HTTP local.

1. Asegúrate de tener corriendo el backend (`BackEndApiUsuario`) en `http://127.0.0.1:8000`.
2. Clona el repositorio y entra a la carpeta:
   ```bash
   git clone https://github.com/CesarP-Prado/FrontEnd1_Login.git
   cd FrontEnd1_Login
   ```
3. Levanta un servidor estático local (por ejemplo, con Python o con la extensión **Live Server** de VS Code):
   ```bash
   python -m http.server 5500
   ```
4. Abre tu navegador en:
   ```text
   http://127.0.0.1:5500
   ```
5. Inicia sesión con un usuario registrado en el backend (por ejemplo `cesar` / `cesar123` si usaste `create_user_temp.py`).
