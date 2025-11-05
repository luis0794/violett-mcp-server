# Violett MCP Server

Servidor MCP (Model Context Protocol) completo basado en el ejemplo de `simpleStreamableHttp.ts` del [typescript-sdk oficial](https://github.com/modelcontextprotocol/typescript-sdk).

## Características

Este servidor MCP incluye:

### 🔧 Herramientas (Tools)
- **fetch_url**: Realiza peticiones HTTP GET para obtener contenido de URLs
- **post_data**: Envía datos mediante peticiones HTTP POST

### 💡 Prompts
- **summarize_url**: Genera un resumen del contenido de una URL
- **analyze_api**: Analiza la estructura de respuesta de una API

### 📊 Recursos (Resources)
- **stream://example**: Recurso de ejemplo con streaming de datos
- **http(s)://...**: Soporte para recursos HTTP dinámicos

## 🐳 Docker Deployment (Recomendado)

### Inicio Rápido con Docker

```bash
# Clonar el repositorio
git clone https://github.com/luis0794/violett-mcp-server.git
cd violett-mcp-server

# Ejecutar en modo producción
docker-compose up -d

# Ver logs
docker-compose logs -f
```

El servidor estará disponible en `http://localhost:3000`

### Desarrollo con Docker

```bash
# Ejecutar en modo desarrollo (con hot reload)
docker-compose --profile dev up violett-mcp-server-dev

# Servidor de desarrollo disponible en http://localhost:3001
```

### Comandos Docker Útiles

```bash
# Construir la imagen
docker-compose build

# Parar los servicios
docker-compose down

# Parar y limpiar volúmenes
docker-compose down -v

# Ver estado de los contenedores
docker-compose ps

# Ejecutar comandos dentro del contenedor
docker-compose exec violett-mcp-server sh
```

### Build Manual de Docker

```bash
# Construir imagen de producción
docker build -t violett-mcp-server:latest --target production .

# Ejecutar contenedor
docker run -d -p 3000:3000 --name mcp-server violett-mcp-server:latest

# Construir imagen de desarrollo
docker build -t violett-mcp-server:dev --target development .
```

## 📦 Instalación Local

### Requisitos
- Node.js 18+ 
- npm o yarn

### Instalación

```bash
npm install
```

### Compilación

```bash
npm run build
```

### Uso

#### Modo desarrollo (TypeScript directo)
```bash
npm run dev
# o específicamente para MCP:
npm run mcp
```

#### Modo producción (JavaScript compilado)
```bash
npm start
```

## Integración con Clientes MCP

Para usar este servidor desde un cliente MCP, puedes usar la configuración incluida en `mcp-config.json`:

```json
{
  "mcpServers": {
    "violett-mcp-server": {
      "command": "npx",
      "args": ["-y", "ts-node", "src/examples/single-node-server.ts"],
      "cwd": ".",
      "env": {}
    }
  }
}
```

### Configuración con Docker

Si usas Docker, puedes configurar el cliente MCP para conectarse al contenedor:

```json
{
  "mcpServers": {
    "violett-mcp-server-docker": {
      "command": "docker",
      "args": ["exec", "violett-mcp-server-prod", "npm", "start"],
      "env": {}
    }
  }
}
```

## Ejemplo de uso

Una vez conectado, el servidor proporciona herramientas para:

1. **Obtener contenido web**:
   - Usar la herramienta `fetch_url` con parámetro `url`
   
2. **Enviar datos a APIs**:
   - Usar la herramienta `post_data` con parámetros `url` y `data`

3. **Generar prompts inteligentes**:
   - `summarize_url`: Para resumir contenido de una URL
   - `analyze_api`: Para analizar respuestas de API

## 🏗️ Estructura del proyecto

```
violett-mcp-server/
├── src/
│   └── examples/
│       └── single-node-server.ts    # Servidor MCP principal
├── dist/                            # JavaScript compilado
├── mcp-config.json                  # Configuración para clientes MCP
├── Dockerfile                       # Configuración Docker multi-stage
├── docker-compose.yml               # Orquestación de contenedores
├── .dockerignore                    # Archivos excluidos del build
├── package.json
└── README.md
```

## 🚀 Deployment en Producción

### Variables de Entorno

```bash
# Puerto del servidor (default: 3000)
PORT=3000

# Entorno de ejecución
NODE_ENV=production
```

### Docker Compose en Producción

```yaml
# docker-compose.prod.yml
version: '3.8'
services:
  violett-mcp-server:
    image: violett-mcp-server:latest
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
    restart: unless-stopped
    deploy:
      resources:
        limits:
          memory: 512M
        reservations:
          memory: 256M
```

### Health Checks

El contenedor incluye health checks automáticos:
- Intervalo: 30 segundos
- Timeout: 3 segundos
- Reintentos: 3
- Período de inicio: 5 segundos

## 🔧 Desarrollo basado en el SDK oficial

Este servidor está basado en el ejemplo `simpleStreamableHttp.ts` del [Model Context Protocol TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk/blob/main/src/examples/server/simpleStreamableHttp.ts).

Para más información sobre MCP, consulta la [documentación oficial](https://github.com/modelcontextprotocol/typescript-sdk?tab=readme-ov-file#quick-start).

## 📝 Licencia

ISC License

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor, abre un issue o envía un pull request.

---

**¿Prefieres Docker?** 🐳 Usa `docker-compose up -d` para comenzar inmediatamente.

**¿Desarrollo local?** 💻 Usa `npm run dev` después de `npm install`.