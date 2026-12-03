# Ventoy Theme — Freedarwuin

Tema visual personalizado para [Ventoy](https://www.ventoy.net/) con pantalla de arranque en español, fondo propio, iconos de sistemas operativos y configuración de menú compatible con resoluciones gráficas modernas.

![Vista previa del tema](ventoy/themes/freedarwuin/preview.png)

## Características

- Fondo personalizado y barra de progreso.
- Menú gráfico con elementos, selección e iconos personalizados.
- Fuentes PF2 incluidas para evitar depender de fuentes externas en el tema.
- Resolución gráfica configurada en `1920x1080`.
- Modo de visualización GUI y temporizador de menú de 10 segundos.
- Alias personalizados para distribuciones ISO y carpetas de Windows/Linux.
- Iconos asociados a categorías de Windows, Linux, recuperación y herramientas.

## Contenido del repositorio

```text
ventoy/
├── ventoy.json                         # Configuración principal de Ventoy
└── themes/
    └── freedarwuin/
        ├── theme.txt                   # Definición visual del tema
        ├── background.png              # Fondo del escritorio
        ├── preview.png                 # Vista previa
        ├── boot_menu2_c.png            # Fondo normal del menú
        ├── highlight_c.png             # Fondo normal del elemento seleccionado
        ├── highlight_w.png             # Variante blanca de selección
        ├── progress_highlight_c.png    # Barra de progreso
        ├── *.pf2                       # Fuentes utilizadas por el tema
        └── icons/                      # Iconos de menú y sistemas operativos
```

## Instalación

1. Instala Ventoy en tu unidad USB.
2. Clona o descarga este repositorio.
3. Copia la carpeta `ventoy` completa a la raíz de la unidad USB, junto al directorio que Ventoy ya haya creado.
4. Conecta el USB y reinicia desde él.

La estructura final debe ser similar a esta:

```text
USB:/
├── ventoy/
│   ├── ventoy.json
│   └── themes/
│       └── freedarwuin/
└── ... ISO ...
```

> Reemplaza el directorio `ventoy/themes/freedarwuin` si ya existe una instalación de otra versión en tu unidad.

## Configuración incluida

El archivo [`ventoy/ventoy.json`](ventoy/ventoy.json) define:

- Tema activo: `ventoy/themes/freedarwuin/theme.txt`.
- Resolución gráfica: `1920x1080`.
- Interfaz: `GUI`.
- Modo de menú predeterminado: `1`.
- Búsqueda desde la raíz: `/`.
- Tiempo de espera del menú: `10` segundos.
- Alias para varias imágenes ISO y directorios.
- Iconos predeterminados según el sistema o categoría.

El archivo [`theme.txt`](ventoy/themes/freedarwuin/theme.txt) controla la posición del menú, los colores, las fuentes, el fondo, la barra de progreso y las etiquetas visibles.

## Herramienta para pruebas

Para comprobar una imagen ISO antes de usarla desde una unidad USB puedes utilizar MobaLiveCD (`MobaLiveCD_v2.1.exe`). Es una herramienta para ejecutar y probar imágenes Live CD o Live USB mediante emulación, sin necesidad de grabarlas físicamente en cada prueba.

MobaLiveCD puede servir para:

- Comprobar que una distribución o sistema Live inicia correctamente.
- Realizar pruebas rápidas en entornos virtuales de Windows.
- Detectar errores básicos antes de copiar la ISO a una unidad USB con Ventoy.

> `MobaLiveCD_v2.1.exe` no está incluido en este repositorio. Debes obtenerlo por separado y verificar su procedencia y compatibilidad antes de ejecutarlo.

## Personalización

### Cambiar la resolución

Edita el valor `gfxmode` en `ventoy/ventoy.json`:

```json
"gfxmode": "1920x1080"
```

Si utilizas otra resolución, ajusta también las posiciones y tamaños porcentuales de `theme.txt` y prueba con el fondo correspondiente.

### Cambiar el fondo

Coloca tu imagen como `background.png` dentro de `ventoy/themes/freedarwuin/`, o modifica en `theme.txt`:

```text
desktop-image: "background.png"
```

### Cambiar los textos o precios

Edita las secciones `+ label` de `ventoy/themes/freedarwuin/theme.txt`. La configuración actual incluye datos de contacto y precios en español.

### Cambiar los alias y iconos

- `menu_alias`: asigna nombres alternativos a directorios o imágenes ISO.
- `menu_class`: selecciona el icono correspondiente a cada directorio o clave.
- `icons/`: contiene las imágenes PNG disponibles para `menu_class`.

Ejemplo:

```json
{
  "dir": "/Linux",
  "alias": "Linux"
}
```

```json
{
  "dir": "/Linux",
  "class": "mint"
}
```

## Notas

- Este repositorio no contiene un instalador ni una aplicación: se instala copiando su configuración dentro de Ventoy.
- No se incluye ninguna imagen ISO.
- `ventoy.json` contiene rutas y nombres específicos de directorios personalizados; esos valores pueden necesitar ajustes según cómo estén organizadas las ISO en tu USB.
- El tema contiene datos personales y comerciales configurados en `theme.txt`, incluidos contacto y precios. Revísalos antes de distribuir una copia pública.
- No se incluye una licencia de distribución. Consulta los derechos de las fuentes, fondos e iconos antes de usar este tema comercialmente.

## Créditos

- Tema basado en una adaptación de Freedarwuin.
- Repositorio mantenido por `CRONO-VISOR`.
