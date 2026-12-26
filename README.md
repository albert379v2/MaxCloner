# Clonadora en contenedor virtual (en desarrollo)

Fork propio de MaxCloner para correr varias copias independientes de la misma
app Android en un solo teléfono, sin root y sin tocar el perfil de trabajo.
El objetivo inicial es correr apps split (por ejemplo Etsy) en 2 o más
espacios aislados, sin que la app quede instalada en el espacio real.

> Estado: Fase 0. Todavía no es un producto terminado ni está probado con
> cuentas reales. No lo uses con banca ni pagos.

## Base y licencia

Este repo es un fork de
[MaxCloner](https://github.com/ashiquesheriefofficial-max/MaxCloner), que a
su vez es un fork de
[NewBlackbox](https://github.com/ALEX5402/NewBlackbox), derivado del motor
de virtualización BlackBox. Todo el trabajo duro de virtualización pertenece
a esos proyectos.

Licencia Apache 2.0: ver [LICENSE](LICENSE). Las modificaciones de cada
fork están registradas en [NOTICE](NOTICE), como pide la sección 4(b) de la
licencia.

## Qué cambió en este fork (Fase 0)

- Se eliminó por completo el mecanismo de envío de logs del dispositivo a
  terceros (clase de subida, API del núcleo, disparadores en crashes, punto
  de entrada en ajustes y gancho de configuración), en vez de dejarlo solo
  desactivado.
- Se quitaron los enlaces de comunidad/financiamiento del upstream en el
  menú de la app y se borró `.github/FUNDING.yml`, que apuntaba a cuentas
  del autor upstream.
- `allowBackup=false`: los datos del contenedor, incluidas las sesiones de
  los clones, no entran en copias de seguridad.
- CI nuevo (`.github/workflows/ci.yml`): en cada pull request y en cada
  push a la rama base compila el APK debug en GitHub Actions y lo deja como
  artefacto descargable, con un chequeo que falla si reaparece el envío de
  logs a terceros.

## Compilación

Solo en GitHub Actions: JDK 21, Android SDK 35, NDK 29.0.13846066,
`./gradlew assembleDebug`. El artefacto incluye el APK arm64-v8a (el que usa
casi cualquier teléfono moderno) y el universal.

## Límites conocidos

- El anfitrión puede observar lo que hacen los clones: no pongas banca,
  pagos ni tu correo principal. Las cuentas que metas van bajo tu riesgo.
- `targetSdk 28` a propósito (el motor necesita APIs ocultas): no es
  publicable en Google Play, se instala por sideload.
- Desinstalar la clonadora borra los clones y sus datos.
- Los clones no se actualizan solos desde Play Store.
- Clonar una app ya instalada todavía depende de la app real; la
  importación de paquetes `.apks` con copia completa es el siguiente paso
  planeado (portada de Blacks BlackBox), en un PR separado.
