# Guaman Poma Soporte

Cliente de soporte remoto del Centro Guaman Poma de Ayala. Es una versión modificada de
[RustDesk](https://github.com/rustdesk/rustdesk) 1.5.5 y no es una versión oficial de RustDesk.

- Licencia: AGPL-3.0, igual que el original (ver `LICENCE`). Copyright original de Purslane Tech Pte. Ltd.
- Modificado en diciembre de 2026: nombre, iconos, logo, identificador de Android, servidor
  predeterminado y flujo de compilación `.github/workflows/gpa-build.yml`.
- Servidor, clave y nombre: constantes `GPA_*` en `src/common.rs`.

## Compilar
En GitHub: **Actions → Guaman Poma Soporte → Run workflow**. Los instaladores quedan como
artefactos al final de la ejecución.

Para firmar el APK, define los secretos `ANDROID_SIGNING_KEY`, `ANDROID_ALIAS`,
`ANDROID_KEY_STORE_PASSWORD` y `ANDROID_KEY_PASSWORD`. Sin ellos se firma con una clave de pruebas
distinta en cada compilación, y Android no permitirá actualizar sobre la versión instalada.
