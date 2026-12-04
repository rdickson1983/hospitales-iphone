# Hospitales · app para iPhone

Versión sola de la sección **Hospitales** de CONSULTA MÉDICA, para usar en el iPhone como app de pantalla de inicio. Funciona sin conexión.

- Los datos de pacientes se guardan **solo en el iPhone**. Este repositorio contiene únicamente el código: nunca subas aquí archivos `.json` de respaldo (el `.gitignore` los bloquea).
- **Exportar** genera un `.json` con el mismo formato que la app general (`app: "registro-quirurgico"`, lista `hospital`). En CONSULTA MÉDICA: Respaldo → Importar. Une por identificador; importar dos veces no duplica.

## Publicar en GitHub Pages
1. Sube estos archivos a la raíz del repositorio (rama `main`).
2. En GitHub: Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)` → Save.
3. Espera 1–2 minutos y abre `https://<usuario>.github.io/<repositorio>/` en Safari del iPhone.

## Instalar en el iPhone
Safari → botón Compartir → **Agregar a pantalla de inicio**. Ábrela siempre desde ese icono (los datos de la app instalada son distintos de los de Safari).

## Actualizar
Al cambiar cualquier archivo, sube `VERSION` en `sw.js` (p. ej. `hospitales-v2`). El iPhone toma la nueva versión al abrir la app con conexión.
