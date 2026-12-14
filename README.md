# HostingLess para Claude

Consulta y edita las webs que elijas en HostingLess. Puedes revisar páginas, preparar cambios en borrador, recuperar versiones y publicar desde una conexión autorizada.

## Usar en Claude

Descarga [el ZIP de HostingLess](https://github.com/HostingLess/claude-plugin/releases/latest/download/hostingless-claude.zip). En [Plugins](https://claude.ai/plugins), elige **Añadir → Subir plugin** y selecciona el archivo. Conecta tu cuenta de HostingLess y elige las webs y los permisos.

## Usar en Claude Code

```sh
claude plugin marketplace add HostingLess/claude-plugin
claude plugin install hostingless@hostingless-plugins
```

Inicia una sesión nueva y abre `/mcp` para autorizar HostingLess. Prueba con «Muéstrame mis webs de HostingLess sin cambiar nada».

La [guía del plugin](hostingless/README.md) explica qué datos se consultan, cuánto tarda la activación y cómo retirar el acceso.
