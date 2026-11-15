# Chatbot Electron

Aplicacion de escritorio con Electron que muestra una interfaz de chatbot visual.

## Requisitos

- Node.js (v18 o superior)
- npm (incluido con Node.js)

## Instalacion

1. Accede al directorio del proyecto:
   cd /Users/lastprophet/Documents/workspaces-ai/electron

2. Instala las dependencias:
   npm install

## Ejecucion

Para iniciar la aplicacion en modo desarrollo:

npm start

o tambien:

electron .

## Comandos disponibles

| Comando | Descripcion |
|---------|-------------|
| npm install | Instala todas las dependencias |
| npm start | Inicia la aplicacion en modo desarrollo |
| electron . | Ejecuta Electron directamente |
| npm uninstall electron | Desinstala Electron |

## Estructura del proyecto

electron/
├── package.json      # Configuracion y dependencias
├── main.js           # Punto de entrada de Electron
├── index.html        # Interfaz del chatbot
├── README.md         # Documentacion (este archivo)
└── node_modules/     # Dependencias instaladas

## Solucion de problemas

### Error: Electron failed to install correctly

Si el binario de Electron no se descarga correctamente:

npm cache clean --force
rm -rf node_modules
npm install

O forzar la descarga del binario:

node node_modules/electron/install.js

### Advertencia: Unknown user config allow-scripts

Esta advertencia es inofensiva y no afecta el funcionamiento.

## Notas

- Electron no requiere compilacion tradicional; se ejecuta directamente con Node.js.
- El comando npm start ejecuta electron . segun lo definido en package.json.
- Para distribuir la aplicacion, se puede usar electron-builder para empaquetar para Windows, macOS o Linux.
- Esta es solo la interfaz visual del chatbot sin funcionalidad de backend.

---

*Documentación creada con [Boris AI](https://boris.ai) - Agente autónomo de desarrollo.*