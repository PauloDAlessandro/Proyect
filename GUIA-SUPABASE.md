# Guía para conectar la base de datos (sin saber backend)

Ya está **todo el código hecho**. Solo faltan 6 pasos en la página de Supabase.
No necesitas instalar servidores ni escribir código nuevo.

> 🔒 **Regla de oro:** nunca me envíes tus claves ni las subas a GitHub.
> La clave `service_role` **no se usa en esta app**. Solo la `anon`.

---

## Paso 1 — Crear el proyecto

1. Entra a **https://supabase.com** y haz *Sign In* (puedes con GitHub).
2. Clic en **New project**.
3. Rellena:
   - **Name:** `clinica-san-jorge`
   - **Database Password:** inventa una y guárdala (es solo para el panel, la app no la usa).
   - **Region:** elige la más cercana (por ejemplo *South America (São Paulo)*).
4. Clic en **Create new project**. Espera 1–2 minutos.

---

## Paso 2 — Crear las tablas (copiar y pegar)

1. En el menú izquierdo, clic en **SQL Editor**.
2. Clic en **+ New query**.
3. Abre el archivo `supabase/schema.sql` de este proyecto, selecciona **todo** y cópialo.
4. Pégalo en la caja de Supabase y clic en **Run**.
5. Debe aparecer un mensaje verde de éxito. Si sale error, vuelve a ejecutarlo: el script es seguro de repetir.

Esto crea: `perfiles`, `pacientes`, `historias`, `adjuntos`, `citas`, el bucket privado de archivos y las reglas de permisos.

---

## Paso 3 — Verificar el login por correo

1. Menú izquierdo → **Authentication** → **Providers** → **Email**.
2. Asegúrate de que esté ** habilitado**.
3. Para probar rápido puedes desactivar **Confirm email**. Si lo dejas activo, te llegará un correo de confirmación antes de entrar.

---

## Paso 4 — Copiar las dos claves

1. Menú izquierdo → **Project Settings** (abajo) → **API**.
2. Copia **Project URL**. Ejemplo: `https://abcdefgh.supabase.co`
3. Copia la clave **`anon public`**. En paneles nuevos aparece como `sb_publishable_...`; en otros como `eyJ...`. Ambas son públicas y válidas.
   - ❌ No copies `service_role`.
   - ❌ No copies lacontraseña de la base de datos.

---

## Paso 5 — Pegar las claves en tu computadora

1. En la carpeta del proyecto, haz una copia de `.env.example` y llámala **`.env.local`**.
2. Ábrelo y rellena:

```
NEXT_PUBLIC_SUPABASE_URL=https://abcdefgh.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGci...
```

3. Guarda y **reinicia** el servidor:

```bash
npm run dev
```

> `.env.local` ya está ignorado por Git, así que no se subirá accidentalmente.

> Si otro proyecto ocupa el puerto 3000, Next.js abrirá en `http://localhost:3001`.
> Fíjate siempre en la línea **Local:** que muestra la terminal al arrancar.

---

## Paso 6 — Entrar y probar

1. Abre **http://localhost:3000/login**.
2. Clic en **Registrarme**, pon tu correo, contraseña (mínimo 6 caracteres) y nombre.
3. Ingresa con esa misma cuenta.
4. Entra a **http://localhost:3000/historias**.
   - Arriba a la derecha debe decir **"En línea"** con un icono de nube.
   - Si dice **"Modo local"**, vuelve al Paso 5 y reinicia `npm run dev`.

### Prueba rápida (con datos falsos)

1. Clic en **+ Nueva historia**.
2. Escribe `Paciente Prueba`, llena un signo vital (por ejemplo `140/90`) y clic en **Guardar**.
3. **Recarga la página (F5)**. El paciente debe seguir ahí.
4. Adjunta un PDF o imagen pequeña y ábrelo.
5. Ve a Supabase → **Table Editor** → `historias` y `adjuntos`: ahí están tus filas.
6. En el portal (`/`), envía una solicitud de cita y revisa la tabla `citas`.

---

## Cambiar roles (opcional)

Todas las cuentas nuevas se crean con rol `recepcion` y ya pueden usar el sistema.
Para cambiar una:

Supabase → **Table Editor** → `perfiles` → edita la columna `rol` a `medico`, `enfermeria` o `admin`.

Más adelante puedes ajustar las políticas en **Authentication → Policies** para que, por ejemplo, solo `medico` y `enfermeria` vean historias.

---

## Publicarlo en internet (cuando quieras)

1. Sube el proyecto a GitHub **sin el `.env.local`**.
2. En Vercel → **Add New → Project** → importa el repositorio.
3. En **Environment Variables** agrega las mismas dos variables del Paso 5.
4. Deploy. Supabase ya da HTTPS, que es obligatorio para datos clínicos.

---

## Si algo falla

| Síntoma | Causa probable | Solución |
|---|---|---|
| Dice "Modo local" | Falta `.env.local` o no reiniciaste | Repite paso 5 y reinicia |
| "No se pudieron cargar las historias" | No corriste el SQL o falló RLS | Repite paso 2 y mira el error en SQL Editor |
| "Invalid login credentials" | Correo sin confirmar | Confirma el correo o desactiva *Confirm email* |
| Error al adjuntar | Falta el bucket | Repite el paso 2 (crea `adjuntos-historia`) |
| "No se pudo registrar la solicitud" o `permission denied for table citas` | Faltan permisos de tabla (GRANT) | Ejecuta `supabase/permisos.sql` en **SQL Editor → Run** |
| La cita no aparece en la tabla | Falta la política RLS de inserción | Repite el paso 2 (crea `citas_insert_publico`) |

---

## Nota de seguridad

El código ya usa **RLS** (solo personal logueado ve historias) y un **bucket privado** con URLs firmadas de 60 segundos para los archivos. Aun así, antes de cargar expedientes reales revisa: copias de seguridad en Supabase, usuarios con contraseñas fuertes y registro de accesos.
