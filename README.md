# Zambrana TPV

Punto de venta web para hostelería: mesas, comandas, carta y cobros en una aplicación instalable como PWA.

**[Abrir la aplicación](https://andreszambranalinares-stack.github.io/Zambrana-TPV/)**

## Funciones

- Vistas para administración, camareros y cocina/barra.
- Plano de mesas editable y gestión de comandas.
- Carta con ingredientes, alérgenos y notas de preparación.
- Datos locales y funcionamiento sin conexión mediante un service worker.
- Configuración opcional de sincronización en la nube.

## Ejecutar en local

```sh
git clone https://github.com/andreszambranalinares-stack/Zambrana-TPV.git
cd Zambrana-TPV
```

Sirve la carpeta con un servidor HTTP estático y abre `index.html`. No necesita compilación. La instalación como PWA requiere HTTPS o localhost.

El parámetro `?demo=1` carga datos de demostración y reinicia el estado local de la aplicación; úsalo en un perfil de navegador de prueba.

## Datos y sincronización

La persistencia local utiliza `localStorage`. `BroadcastChannel` comunica pestañas del mismo origen y navegador; para compartir datos entre dispositivos se necesita configurar el servicio de nube descrito en [la documentación](docs/).

## Estructura

| Ruta | Contenido |
| --- | --- |
| `index.html` | Aplicación. |
| `landing.html` | Presentación del producto. |
| `js/` | Estado, almacenamiento, vistas y lógica del TPV. |
| `css/` | Estilos. |
| `docs/` | Configuración y documentación técnica. |
| `tests/` | Pruebas automatizadas. |

## Pruebas

Con Node.js instalado:

```sh
npm test
```

**HTML · CSS · JavaScript · PWA**
