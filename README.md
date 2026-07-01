# LookUp

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)

**Interfaz Web HTML5 para consultar las UPs que ofrecen servicio al CatSalut**

LookUp es una aplicacion web ligera disenada para consultar y filtrar informacion sobre Unidades de Prestacion (UPs) que ofrecen servicios al CatSalut (Servicio Catalan de Salud). La aplicacion permite buscar y explorar datos de proveedores de servicios medicos en Cataluna de manera interactiva.

## 📋 Tabla de Contenidos

- [Caracteristicas](#-caracteristicas)
- [Estructura del Proyecto](#-estructura-del-proyecto)
- [Tecnologias](#-tecnologias)
- [Instalacion](#-instalacion)
- [Configuracion](#-configuracion)
- [Uso](#-uso)
- [Estructura de Datos](#-estructura-de-datos)
- [Despliegue con Docker](#-despliegue-con-docker)
- [Licencia](#-licencia)
- [Autor](#-autor)

---

## 🎯 Caracteristicas

- **Busqueda interactiva**: Filtra UPs por diferentes criterios (codigo EP, UP, tipo, subtipo)
- **Tabla responsiva**: Visualizacion adaptable a diferentes tamanos de pantalla
- **Idioma catalan**: Interfaz completamente en catalan
- **Carga dinamica**: Los datos se cargan de forma asincrona para mejor rendimiento
- **Filtros por columna**: Selecciona valores especificos para cada columna
- **Paginacion**: Navegacion facil a traves de grandes conjuntos de datos
- **Exportacion**: Posibilidad de exportar datos (funcionalidad configurada pero actualmente deshabilitada)

---

## 📁 Estructura del Proyecto

```
LookUp_v1/
├── README.md                      # Documentacion del proyecto
├── LICENSE                        # Licencia GNU GPL v3
├── .gitignore                    # Archivos ignorados por Git
├── data/
│   ├── json/                      # Archivos JSON de datos
│   │   ├── cataleg_up.json        # Catalogo principal de UPs (773KB)
│   │   └── Catalan.json           # Traducciones al catalan para DataTables
│   ├── tmp/                       # Archivos temporales
│   └── txt/                       # Archivos de texto fuente (opcional)
├── server/
│   └── txt2Json.py                # Script Python para convertir txt a JSON
├── web/
│   ├── index.html                 # Pagina principal de la aplicacion
│   ├── config/
│   │   └── config.json           # Configuracion de la aplicacion
│   ├── css/
│   │   ├── lookUp_generic.css     # Estilos genericos
│   │   └── lookUp_styles.css      # Estilos especificos de la aplicacion
│   ├── img/
│   │   └── loading.gif            # Imagen de carga
│   └── js/
│       ├── LookUp_AppStatus.js    # Gestion del estado de la aplicacion
│       ├── LookUp_globalVars.js   # Variables globales
│       ├── LookUp_UPDataManager.js # Gestion de datos de UPs
│       ├── LookUp_EventHandler.js  # Manejadores de eventos
│       └── LookUp_init.js         # Inicializacion de la aplicacion
└── Docker/
    ├── Dockerfile                 # Configuracion del contenedor Docker
    ├── docker-compose.yml         # Configuracion de Docker Compose
    ├── nginx.conf                 # Configuracion de Nginx
    ├── Lookup_buildDocker.sh      # Script para construir la imagen
    └── Lookup_runDocker.sh        # Script para ejecutar el contenedor
```

---

## 🛠 Tecnologias

| Tecnologia | Version | Uso |
|------------|---------|-----|
| **HTML5** | - | Estructura de la interfaz |
| **CSS3** | - | Estilos y diseno responsivo |
| **JavaScript (ES5)** | - | Logica de la aplicacion |
| **jQuery** | 3.1.1 | Manipulacion DOM y AJAX |
| **DataTables** | 1.10.13 | Tablas interactivas y filtros |
| **DataTables Responsive** | 2.1.1 | Soporte responsivo |
| **Python** | 2.x/3.x | Conversion de datos (txt2Json.py) |
| **Docker** | - | Containerizacion |
| **Nginx** | latest | Servidor web |

---

## 📥 Instalacion

### Requisitos previos

- Navegador web moderno (Chrome, Firefox, Safari, Edge)
- Servidor web para alojar los archivos (opcional para desarrollo local)
- Python 2.x o 3.x (solo necesario para procesar datos fuente)
- Node.js (opcional, para desarrollo)

### Instalacion local

1. **Clonar el repositorio**:
   ```bash
   git clone https://github.com/gabrielreus/LookUp_v1.git
   cd LookUp_v1
   ```

2. **Iniciar un servidor web local** (opciones):
   - Usando Python 3:
     ```bash
     python3 -m http.server 8000
     ```
   - Usando Python 2:
     ```bash
     python -m SimpleHTTPServer 8000
     ```
   - Usando Node.js:
     ```bash
     npx http-server -p 8000
     ```

3. **Acceder a la aplicacion**:
   Abra su navegador y visite: `http://localhost:8000/web/index.html`

---

## ⚙ Configuracion

La aplicacion se configura a traves del archivo `web/config/config.json`:

```json
{
    "display_lengths": [[10, 25, 50, -1], [10, 25, 50, "All"]],
    "cataleg_file": "./data/json/cataleg_up.json",
    "table_lang_url": "./data/json/Catalan.json",
    "columnas_ocultas": [
        {
            "targets": [4],
            "visible": false,
            "searchable": false
        },
        {
            "targets": [6],
            "visible": false,
            "searchable": false
        }
    ],
    "lit_campos_cabecera": [
        "codi EP", "descripcio EP", "codi UP", "descripcio UP",
        "codi tipus UP", "descripcio tipus UP", "codi subtipus UP", "descripcio subtipus UP"
    ]
}
```

### Parametros configurables

| Parametro | Descripcion | Valor por defecto |
|-----------|-------------|------------------|
| `display_lengths` | Opciones de paginacion | [10, 25, 50, "All"] |
| `cataleg_file` | Ruta al archivo JSON de datos | `./data/json/cataleg_up.json` |
| `table_lang_url` | URL del archivo de idioma | `./data/json/Catalan.json` |
| `columnas_ocultas` | Columnas ocultas por defecto | Columnas 4 y 6 |

---

## 🚀 Uso

### Interfaz de Usuario

1. **Pantalla de carga**: Muestra un indicador de carga mientras se procesan los datos
2. **Tabla de datos**: Una vez cargados los datos, muestra:
   - Cabecera con los nombres de las columnas
   - Cuerpo con los datos de las UPs
   - Pie con filtros por columna
3. **Busqueda global**: Campo de busqueda en la parte superior para filtrar todos los registros
4. **Filtros por columna**: Selectores en el pie de cada columna para filtrar por valores especificos
5. **Paginacion**: Controles de paginacion en la parte inferior

### Campos de Datos

| Columna | Descripcion | Ejemplo |
|---------|-------------|---------|
| codi EP | Codigo del Establecimiento de Prestacion | `0047` |
| descripcio EP | Descripcion del Establecimiento | `Assoc. Centre Higiene Mental Les Corts` |
| codi UP | Codigo de la Unidad de Prestacion | `08019` |
| descripcio UP | Descripcion de la UP | `CAS Les Corts` |
| codi tipus UP | Codigo del tipo de UP | `3038` |
| descripcio tipus UP | Descripcion del tipo | `ASSISTENCIA EXTRAHOSPITALARIA - DROGODEPENDENCIES` |
| codi subtipus UP | Codigo del subtipo | `38` |
| descripcio subtipus UP | Descripcion del subtipo | `DROGODEPENDENCIES` |

---

## 📊 Estructura de Datos

### Archivo `cataleg_up.json`

Contiene un array de objetos JSON con la siguiente estructura:

```json
{
    "codi_EP": "0047",
    "descripcio_EP": "Assoc. Centre Higiene Mental Les Corts",
    "codi_UP": "08019",
    "descripcio_UP": "CAS Les Corts",
    "codi_tipus_UP": "3038",
    "descripcio_tipus_UP": "ASSISTENCIA EXTRAHOSPITALARIA - DROGODEPENDENCIES",
    "codi_subtipus_UP": "38",
    "descripcio_subtipus_UP": "DROGODEPENDENCIES"
}
```

### Script de Conversion (txt2Json.py)

El script `server/txt2Json.py` permite convertir archivos de texto (formato CSV con separador `;`) a JSON:

```bash
python server/txt2Json.py -i cataleg_up
```

El script espera archivos en `data/txt/` con formato:
```
codi_EP;descripcio_EP;codi_UP;descripcio_UP;codi_tipus_UP;descripcio_tipus_UP;codi_subtipus_UP;descripcio_subtipus_UP
```

---

## 🐳 Despliegue con Docker

### Construir la imagen

1. Navegar al directorio Docker:
   ```bash
   cd Docker
   ```

2. Ejecutar el script de construccion:
   ```bash
   ./Lookup_buildDocker.sh
   ```
   O manualmente:
   ```bash
   docker build -f Dockerfile -t gabriel/lookup:1.0 .
   ```

### Ejecutar el contenedor

**Opcion 1: Usando Docker Compose**
```bash
cd Docker
docker-compose up -d
```

**Opcion 2: Usando el script**
```bash
./Lookup_runDocker.sh
```

**Opcion 3: Manual**
```bash
docker run --rm -d --name Mylookup -p 8080:80 gabriel/lookup:1.0
```

**Acceder a la aplicacion**:
- Abra su navegador y visite: `http://localhost:8080/Lookup/`

### Configuracion de Docker

- **Puerto**: 8080 (mapeado a 80 en el contenedor)
- **Imagen**: `gabriel/lookup:1.0`
- **Servidor web**: Nginx
- **Volumenes**: Los archivos de `web/` y `data/json/` se montan en el contenedor

---

## 📄 Archivos de Configuracion Docker

### docker-compose.yml
```yaml
version: "1.0"
services:
  web:
    image: nginx:latest
    volumes:
    - ../web/:/usr/share/nginx/html/LookUp/
    - ../data/json:/usr/share/nginx/html/LookUp/data/json
    ports: 
    - "80:80"
```

### nginx.conf
```nginx
daemon off;

events {
    worker_connections 1024;
}

http {
    server {
        listen 80;
        location / {
            root /www/data;
        }
    }
}
```

---

## 📜 Licencia

Este proyecto esta licenciado bajo la **GNU General Public License v3.0** (GPLv3).

- Puede copiar, distribuir y modificar el software
- Debe mantener la misma licencia en las versiones modificadas
- Debe incluir una copia de la licencia en todas las distribuciones

Para mas informacion, consulte el archivo [LICENSE](LICENSE) o visite [https://www.gnu.org/licenses/gpl-3.0](https://www.gnu.org/licenses/gpl-3.0).

---

## 👤 Autor

**Gabriel Reus**

- Email: grr[at]gabrielreus[dot]es
- GitHub: [@gabrielreus](https://github.com/gabrielreus)
- Ubicacion: Barcelona, Espana

> Made with love in Barcelona by grr[at]gabrielreus[dot]es with some AI help.

---

## 🔧 Arquitectura de la Aplicacion

### Flujo de Datos

```
1. index.html se carga en el navegador
   ↓
2. LookUp_init.js carga config.json
   ↓
3. Se crea LookUp_UPDataManager con la ruta de cataleg_up.json
   ↓
4. Se dispara EVENT_APP_LOADED
   ↓
5. LookUp_UPDataManager.getData() carga cataleg_up.json via AJAX
   ↓
6. Se dispara EVENT_DATA_LOADED
   ↓
7. LookUp_UPDataManager.transformData() procesa los datos
   ↓
8. Se llena la tabla HTML con los datos
   ↓
9. DataTables inicializa la tabla con:
   - Idioma catalan (Catalan.json)
   - Columnas ocultas configuradas
   - Filtros por columna
   - Paginacion
   ↓
10. Se dispara EVENT_SHOW_DIV_TABLE
    ↓
11. Se muestra la tabla y se oculta el loading
```

### Componentes JavaScript

| Archivo | Responsabilidad |
|--------|----------------|
| `LookUp_globalVars.js` | Variables globales de la aplicacion |
| `LookUp_EventHandler.js` | Definicion de eventos y funciones de visualizacion |
| `LookUp_AppStatus.js` | Gestion del estado de la aplicacion |
| `LookUp_UPDataManager.js` | Carga y transformacion de datos de UPs |
| `LookUp_init.js` | Inicializacion y configuracion de eventos |

### Eventos Personalizados

| Evento | Descripcion | Disparado por |
|--------|-------------|---------------|
| `APP_LOADED` | Aplicacion cargada y lista | LookUp_init.js |
| `DATA_LOADED` | Datos de UPs cargados | LookUp_AppStatus.js |
| `SHOW_LOADING` | Mostrar pantalla de carga | LookUp_EventHandler.js |
| `SHOW_TABLES` | Mostrar tabla de datos | LookUp_UPDataManager.js |

---

## 🎨 Interfaz de Usuario

### Elementos principales

- **Cabecera**: "LookUP" (estilo grafico con fondo claro y bordes redondeados)
- **Pantalla de carga**: Imagen animada mientras se procesan los datos
- **Tabla de datos**: Tabla responsiva con DataTables
  - Ordenacion por columna
  - Busqueda global
  - Filtros individuales por columna
  - Paginacion
- **Pie de pagina**: Creditos y informacion del autor

### Estilos

- **Colores**: 
  - Fondo de cabecera: `#f0f0f0` (gris claro)
  - Fondo de pie: `#e0e0e0` (gris medio)
  - Texto: `#333` (gris oscuro)
- **Tipografia**: Tamano adaptable, cabera en `xx-large`, tabla en `smaller`
- **Diseno responsivo**: Se adapta a diferentes tamanos de pantalla

---

## 📈 Estadisticas del Proyecto

- **Lineas de codigo**: ~450 (JavaScript + CSS + HTML)
- **Tamano de datos**: ~773KB (archivo JSON principal)
- **Numero de UPs**: Miles de registros (seguna el catalogo)
- **Idiomas soportados**: Catalan (principal), facil de extender

---

## 🔒 Notas de Seguridad

- La aplicacion es de solo lectura (no hay escritura de datos)
- Los archivos JSON se sirven estaticamente
- No hay autenticacion requerida (acceso publico)
- Se recomienda usar HTTPS en produccion

---

## 🚀 Roadmap

- [x] Version inicial con busqueda basica
- [x] Filtros por columna
- [x] Soporte para Docker
- [x] Internacionalizacion (Catalan)
- [ ] Exportacion de datos (CSV, Excel, PDF)
- [ ] Busqueda avanzada con multiples criterios
- [ ] Visualizacion de datos en mapas
- [ ] API REST para acceso programatico

---

## 🤝 Contribucion

Las contribuciones son bienvenidas. Por favor, siga estos pasos:

1. Haga fork del repositorio
2. Cree una rama para su funcionalidad (`git checkout -b feature/nueva-funcionalidad`)
3. Commit sus cambios (`git commit -m 'Anade nueva funcionalidad'`)
4. Push a la rama (`git push origin feature/nueva-funcionalidad`)
5. Abra un Pull Request

---

## 📞 Soporte

Para reportar problemas o solicitar ayuda:

- Abra un issue en el repositorio de GitHub
- Contacte al autor por email: grr[at]gabrielreus[dot]es

---

*Documentacion generada el 01 de julio de 2026*
