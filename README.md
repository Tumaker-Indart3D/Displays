# Pantallas INDART3D

Repositorio de distribución pública para las pantallas personalizadas de INDART3D. El actualizador consulta `catalog.json` por modelo y versión exacta declarados en `compatible_versions.json`.

```text
catalog.json
PanelDue/
  3.5.1/
    PanelDue-5i/PanelDueFirmware.bin
    PanelDue-7i/PanelDueFirmware.bin
    PanelDue_V3_5/PanelDueFirmware.bin
  3.5.2/
    PanelDue-5i/PanelDueFirmware.bin
    PanelDue-7i/PanelDueFirmware.bin
    PanelDue_V3_5/PanelDueFirmware.bin
DuetScreen/
  status.json
```

Los seis binarios PanelDue proceden de `A:\02 Configuracion Duet\02_Firmwares\PanelDue`, indicado por el propietario para esta publicación. Los binarios 5i y 7i de cada versión tienen la misma huella, pero conservan entradas de modelo separadas. V3_5 tiene un binario diferente. No sustituirlo por el integrado 5i/7i.

Los catálogos contienen modelo, versión, método de instalación, tamaño y SHA-256. Los binarios pequeños se mantienen en rutas estables del repositorio para que DWC pueda descargarlos mediante raw.githubusercontent.com con CORS, sin consultar GitHub REST API. No usar Git LFS para estos archivos.

GitHub Releases sirve también como historial humano y para paquetes grandes. Etiquetas propuestas: `paneldue-3.5.2` para PanelDue y `v1.0.0.1` para DuetScreen, preservando la política de cuatro números de la pantalla. La versión interna del catálogo sigue siendo `3.5.2` o `v1.0.0.1` respectivamente. Si se modifica un binario de una versión ya publicada, crear una versión nueva; nunca reemplazar sus bytes.

DuetScreen aún no tiene un paquete aprobado en este catálogo. Su desarrollo existente apunta a `Aitor01990/DuetScreen-macros`. Publicar archivos aquí no cambia el canal de las pantallas ya instaladas. Para migrarlo hay que adaptar y compilar su configuración `update_repository`, conservar el filtro de versiones de cuatro números y validar una actualización física. Sus fuentes y compilación pueden continuar en el repositorio de desarrollo; este es el destino de distribución.

Para DuetScreen se publicará `DuetScreen.tar.gz` validado como actualización de aplicación y, separadamente, `sdcard.img` como instalación de sistema completo. El plugin descarga/verifica el primero y explica la instalación desde la pantalla; no trata una pantalla Linux como PanelDue.

No se ejecuta una publicación ni se aprueba una versión por crear una carpeta. Solo entradas con `approved: true` son instalables. Conservar licencias y referencias a las fuentes correspondientes al publicar firmware personalizado.
