# Occidente

## Prevención de fallos en GitHub Actions

- Antes del push, confirma el remoto ccaceres029/Occidente y revisa los disparadores, el entorno y los comandos vigentes en .github/workflows/deploy-lightsail.yml. Revisa también los demás flujos afectados. Ajusta las comprobaciones al cambio y a los scripts actuales.
- Usa la versión de pnpm indicada en deploy-lightsail.yml. Ejecuta pnpm install --frozen-lockfile y pnpm build. Revisa destino y exclusiones de sincronización antes de publicar en Lightsail.
- Si falla una comprobación, identifica la causa en el trabajo y el intento correspondientes. Conserva las pruebas y verifica el resultado del SHA publicado.
