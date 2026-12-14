# HostingLess para Claude

Gestiona las webs que elijas en HostingLess desde una conversación. Puedes revisar páginas, editar contenidos y recuperar versiones. Publicar es una acción independiente que afecta a todo el borrador.

## Conexión

1. Añade el plugin a Claude desde su ficha. Si tienes el ZIP, abre [Plugins](https://claude.ai/plugins) y elige **Añadir → Subir plugin**.
2. Conecta HostingLess en **Conectores** o, en Claude Code, desde `/mcp`. El plugin usa `https://mcp.hostingless.net/mcp`. Si te pide elegir el cliente OAuth, selecciona el registro automático (DCR).
3. Inicia sesión en HostingLess, elige la organización y marca solo las webs y los permisos necesarios. Vuelve a Claude en cuanto confirmes. Si la conexión está en espera, consulta la hora de activación en [Conexiones](https://panel.hostingless.net/connect?app=claude). La espera predeterminada es de 24 horas. Repetir la autorización puede reiniciarla.

Empieza con «Muéstrame mis webs de HostingLess sin cambiar nada». En Cowork y Claude Code también puedes escribir `/hostingless:web` seguido de tu petición.

## Ejemplos

- «Revisa el SEO de la portada de mi cafetería y propón tres mejoras».
- «En el blog de la cafetería, corrige la ortografía de la entrada sobre café de filtro y guárdala como borrador».
- «Publica el borrador de la cafetería y dime cuándo esté disponible».

## Acceso a tus datos

Necesitas una cuenta y una web con contenido en HostingLess. El plugin usa el servidor remoto de HostingLess por HTTPS. Envía los identificadores de las webs autorizadas y los argumentos de cada operación, como el texto que quieres cambiar. Claude recibe los contenidos consultados, el historial solicitado y los resultados de las operaciones. Cada cambio aceptado queda guardado en el historial de la web. El paquete contiene instrucciones y configuración, sin programas locales ni credenciales.

Puedes elegir solo lectura. Editar permite guardar borradores y modificar entradas existentes. El código personalizado y la publicación requieren permisos adicionales. Con un retorno local, HostingLess limita la conexión a lectura y edición. Si falta un permiso, puedes continuar desde el panel. Para crear una web nueva o una entrada nueva, empieza en el panel.

Puedes revocar el acceso en [Conexiones](https://panel.hostingless.net/connect?app=claude). Consulta la [política de privacidad](https://hostingless.net/es/legal/privacidad) o [contacta con soporte](https://hostingless.net/es/contacto).

## Instalación local en Claude Code

Añade el catálogo de HostingLess e instala el plugin. Después, abre una sesión nueva.

```sh
claude plugin marketplace add HostingLess/claude-plugin
claude plugin install hostingless@hostingless-plugins
```
