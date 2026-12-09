# Zambrana TPV

Punto de venta web para hostelería: mesas, comandas, carta y cobros, instalable como PWA.

Aplicación: https://andreszambranalinares-stack.github.io/Zambrana-TPV/

## Funciones

- Vistas para administración, camareros y cocina o barra.
- Plano de mesas editable y gestión de comandas.
- Carta con ingredientes, alérgenos y notas de preparación.
- Datos locales y funcionamiento sin conexión mediante un service worker.
- Sincronización en la nube opcional.

## Ejecutar en local

```sh
git clone https://github.com/andreszambranalinares-stack/Zambrana-TPV.git
cd Zambrana-TPV
```

Sirve la carpeta con un servidor HTTP estático y abre `index.html`. No necesita compilación. Para instalarla como PWA hace falta HTTPS o `localhost`.

El parámetro `?demo=1` carga datos de demostración y reinicia el estado local, así que conviene usarlo en un perfil de navegador de pruebas.

## Datos y sincronización

La persistencia local usa `localStorage`, y `BroadcastChannel` comunica las pestañas del mismo origen y navegador. Para compartir datos entre dispositivos hay que configurar el servicio de nube descrito en [docs](docs/).

## Estructura

| Ruta | Contenido |
| --- | --- |
| `index.html` | Aplicación. |
| `landing.html` | Página de presentación del producto. |
| `js/` | Estado, almacenamiento, vistas y lógica del TPV. |
| `css/` | Estilos. |
| `docs/` | Configuración y documentación técnica. |
| `tests/` | Pruebas automatizadas. |

## Pruebas

Con Node.js instalado:

```sh
npm test
```

## Tecnologías

HTML, CSS, JavaScript y PWA.
