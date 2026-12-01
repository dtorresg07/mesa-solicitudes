# Mesa de solicitudes · GeoVictoria — Guía

## Estado al 1 de diciembre de 2026

- **Dirección publicada:** https://dtorresg07.github.io/mesa-solicitudes/ (repositorio `dtorresg07/mesa-solicitudes`, GitHub Pages).
- **Aplicación en Zoho API Console:** "Mesa de solicitudes GeoVictoria" (Client-based). Client ID `1000.GVWKW50XUZQM24NCDVBHAWWVJE4UWT`, redirect `https://dtorresg07.github.io/mesa-solicitudes/`, JavaScript Domain `https://dtorresg07.github.io`. Creada con el usuario dtorresg@geovictoria.com.
- **Probado con cuenta real:** el inicio de sesión automático con Zoho funciona, la mesa reconoce a la persona, encuentra empresas y contactos reales del CRM, y el calendario de Bookings se muestra dentro de la mesa (versión `portal-embed`) con los datos precargados.
- **Pendiente:** crear el módulo "Mesa de Solicitudes" en Zoho CRM (Paso 1). Sin él, la mesa no guarda solicitudes. Pendiente también la redirección de Bookings al confirmar una cita (Paso 5).

Los Pasos 2 y 3 ya están hechos; se conservan abajo como referencia.


**Qué es:** un solo archivo, `Mesa_de_solicitudes_Zoho.html`. Cualquier persona lo abre desde un enlace web, inicia sesión con **su propio usuario de Zoho CRM** y crea solicitudes. Todo queda guardado en Zoho CRM: solicitudes, seguimientos y adjuntos.

**Quién lo hace:** un administrador de Zoho CRM (pasos 1 y 2) y cualquier persona con cuenta de GitHub (paso 3).
**Tiempo:** unos 20 minutos.
**Costo:** ninguno.

---

## Paso 1 · Crear el módulo en Zoho CRM (administrador de Zoho)

1. **Configuración → Personalización → Módulos y campos → Crear nuevo módulo.**
   - Nombre del módulo: **Mesa de Solicitudes**.
   - Nombre API: **`Mesa_Solicitudes`** (revísalo en "Nombre de API" del módulo).
2. Deja el campo nombre que trae por defecto.
3. Agrega un campo **Área de texto multilínea**, tipo **Grande (32.000 caracteres)**, llamado **Datos**. Su nombre API debe ser **`Datos`**.
4. Guarda el diseño.
5. **Permisos:** en **Configuración → Usuarios y control → Seguridad → Perfiles**, a cada perfil del equipo (KAM, CSS) dale sobre el módulo **Mesa de Solicitudes**: Ver, Crear y Editar.
6. **Visibilidad de los registros:** en **Compartir datos**, deja el módulo **Mesa de Solicitudes** como **Público: lectura/escritura**, para que todos vean todas las solicitudes.

> En el módulo verás registros con nombres como `T|AC-261130-ABC` (solicitudes), `N|…` (seguimientos) y uno llamado `CONFIG` (ajustes de la mesa). No los edites a mano.

---

## Paso 2 · Registrar la página en la consola de API de Zoho (administrador de Zoho)

Necesitas la dirección web final del Paso 3. Puedes hacer primero el Paso 3 y volver aquí.

1. Entra a **https://api-console.zoho.com** con una cuenta administradora de Zoho de GeoVictoria.
2. **Add Client → Client-based Applications.**
   - Client Name: `Mesa de solicitudes GeoVictoria`
   - Homepage URL: la dirección del Paso 3, por ejemplo `https://geovictoria-cs.github.io/mesa/`
   - Authorized Redirect URIs: **la dirección exacta del archivo**, por ejemplo `https://geovictoria-cs.github.io/mesa/` (con la barra final, tal cual se abre en el navegador)
   - JavaScript Domain: `https://geovictoria-cs.github.io`
3. Copia el **Client ID**.
4. Abre `Mesa_de_solicitudes_Zoho.html` con el Bloc de notas (o cualquier editor de texto). Busca `clientId: ""` y pega el Client ID entre las comillas:
   ```js
   zoho: {
     clientId: "1000.XXXXXXXXXXXXXXXXXXXX",
     accountsUrl: "https://accounts.zoho.com",
     apiDomain: "https://www.zohoapis.com",
     ...
   ```
5. Si su Zoho está en otro centro de datos (la dirección de Zoho termina en `.eu`, `.in`…), cambia `accountsUrl` y `apiDomain` por los de ese centro de datos.
6. En el mismo archivo, en `administradores`, deja los correos de quienes pueden cambiar estados, plan de acción, fechas y Ajustes.

Permisos que pide la página a cada persona: `ZohoCRM.modules.ALL` y `ZohoCRM.users.READ`. Cada quien solo puede hacer lo que su perfil de Zoho ya le permite.

---

## Paso 3 · Publicarla gratis en GitHub Pages

1. Crea una cuenta en **https://github.com** (o usa la de la empresa).
2. **New repository**, nombre `mesa`, **Public**, y créalo.
3. **Add file → Upload files:** sube `Mesa_de_solicitudes_Zoho.html` **renombrado a `index.html`**. Pulsa **Commit changes**.
4. **Settings → Pages → Source: Deploy from a branch → Branch: `main` / `(root)` → Save.**
5. En 1 o 2 minutos aparece la dirección, por ejemplo `https://geovictoria-cs.github.io/mesa/`. Esa es la que va en el Paso 2.
6. Cada vez que cambies el archivo, súbelo de nuevo con el mismo nombre `index.html`.

> El archivo no contiene contraseñas ni datos de clientes: los datos viven en Zoho y cada persona entra con su propio usuario. Por eso se puede publicar en un repositorio público.

**Alternativas** si prefieren no usar GitHub: cualquier sitio web de GeoVictoria que sirva archivos por `https` (por ejemplo `mesa.geovictoria.com`). Solo hay que actualizar las direcciones del Paso 2.

---

## Paso 4 · Verificar

- [ ] Al abrir la dirección aparece "Conecta tu Zoho CRM" y desaparece la franja "Modo demostración".
- [ ] "Conectar" abre la ventana de Zoho; al aceptar, ambos pasos quedan en verde con tu nombre y correo.
- [ ] En "Nueva solicitud", al escribir 2 letras aparecen empresas reales de Zoho y luego sus contactos.
- [ ] Al crear una solicitud con un adjunto, en Zoho aparece un registro `T|<código>` en **Mesa de Solicitudes**, con el archivo en su lista de adjuntos.
- [ ] Otra persona, con su propio usuario, ve la solicitud en menos de 20 segundos.
- [ ] Quien aparece en `administradores` ve la pestaña **Ajustes**.

## Problemas frecuentes

| Síntoma | Solución |
|---|---|
| Zoho dice "Invalid Redirect Uri" | El URI del Paso 2 debe ser idéntico a la dirección del navegador (atención a la barra final). |
| La ventana de Zoho no abre | Permitir ventanas emergentes para la dirección. Si siguen bloqueadas, la página va a Zoho y vuelve sola. |
| "No se pudo leer la Mesa de Solicitudes en Zoho" | Revisa que el nombre API del módulo sea `Mesa_Solicitudes` y el del campo `Datos` (o cámbialos en `modulo` y `campoDatos` del archivo). |
| "Tu usuario de Zoho no tiene permiso…" | Paso 1.5: dar permisos al perfil de esa persona. |
| No aparecen empresas | Centro de datos distinto: Paso 2.5. |
| Error de conexión en todas las consultas | Revisa que el "JavaScript Domain" del Paso 2 coincida con el dominio de la página. |
| Pide conectar Zoho cada hora | Es normal: Zoho da sesiones de 1 hora a este tipo de página. Se reconecta con un clic. |

---

## Paso 5 · Agendamiento con Zoho Bookings (calendario dentro de la solicitud)

**Probado el 1 de diciembre con tu cuenta de Bookings:**
- Los 3 tipos de cita (Acompañamiento de 15 min, 30 min y 1 hora) tienen los campos **Correo de KAM**, **Razon social**, **Nombre de contacto** y **Número de contacto**.
- "Términos y condiciones" y "Código de verificación" están **apagados**, así que la reserva instantánea funciona.
- **Los datos solo se precargan con el enlace directo de cada tipo de cita.** La página general "CSS Colombia" (`.../4631613000007542942`) los pierde al pasar al calendario. Por eso la mesa pide la duración y usa estos enlaces:
  - 15 min: `https://geovictoria.zohobookings.com/4631613000007569006`
  - 30 min: `https://geovictoria.zohobookings.com/4631613000007564375`
  - 1 hora: `https://geovictoria.zohobookings.com/4631613000007542978`
- El teléfono se envía sin el `+57`, porque Bookings ya trae Colombia seleccionado.

**Para que la fecha y la hora se guarden solas en la mesa (pendiente):** hay que redirigir a la mesa al confirmar la cita y "pasar los detalles de la reserva". Esa opción no está en el formulario ni en las reglas de programación de los tipos de cita; puede estar en **Páginas de reservas** o en la configuración general de Bookings. Mientras no se configure, la persona agenda en el calendario y pulsa **"Ya la agendé"**: la sesión queda registrada, pero sin la hora exacta.

**Si cambian los tipos de cita** (nuevas duraciones o nuevos campos), actualiza `bookings.duraciones` y `bookings.campos` en el archivo.

> Dentro de la mesa se usa la versión para incrustar de Bookings (`https://geovictoria.zohobookings.com/portal-embed#/<id>?...`), porque la página normal de Bookings no se deja mostrar dentro de otra página. El botón **"Abrir calendario en otra pestaña"** usa el enlace normal con los mismos datos.
