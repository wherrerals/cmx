# CMX — Diseño técnico: Generación de etiquetas LED Studio

**Versión:** 0.1 — borrador para revisión
**Stack:** Django + MySQL + WeasyPrint + Bootstrap + JS + Django Templates
**Fuente de verdad de productos:** VTEX (`ledstudiocl`)

---

## 0. Resumen de decisiones tomadas

| Tema | Decisión |
|---|---|
| Punto de partida | Documento de diseño técnico **antes** de tocar código |
| VTEX | Credenciales reales disponibles, cliente existente en `MW/adapters/vtex/vtexclient.py` |
| Campos faltantes en VTEX (Clase, Frecuencia, T° Ambiente, País) | Defaults globales fijos en `settings`, sin override por producto |
| Mapeo Tipo Fuente Luminosa | FieldId **264** (`Formato`, ej. "Led Integrado") |
| Mapeo Uso | Texto fijo `"Interior"` para todos los productos |
| Granularidad etiqueta | 1 SKU = 1 proceso (sin generación masiva) |
| Tensión en etiqueta | Texto fijo `"200-240V~"` (no se lee de VTEX) |
| Potencia en etiqueta | VTEX FieldId 267 con prefijo `"MAX "` (ej. `"MAX 18W"`) |
| Tipos de etiqueta | **3**: Exterior, Interior, Shipping Mark |
| Diseños provistos | Exterior (página 2 del PDF), Shipping Mark (página 1) |
| Diseño faltante | Interior — se propone en este documento |
| Persistencia de PDFs | **No se almacenan**. Se reconstruye on-demand desde snapshot |

---

## 1. Modelo de datos + Integración VTEX

### 1.1 Modelos Django

Tres apps: `productos`, `etiquetas`, `usuarios` (este último puede ser `django.contrib.auth` directo).

#### `productos.Producto`

Catálogo local sincronizado con VTEX. Una fila **por SKU** (no por producto VTEX), porque la etiqueta es por SKU.

```python
class Producto(models.Model):
    # Identidad VTEX
    vtex_product_id = models.CharField(max_length=32, db_index=True)
    vtex_sku_id     = models.CharField(max_length=32, unique=True)
    sku             = models.CharField(max_length=64, unique=True, db_index=True)  # RefId

    # Datos visibles
    nombre          = models.CharField(max_length=255)         # ProductName / NameComplete
    imagen_url      = models.URLField(max_length=500, blank=True)
    marca           = models.CharField(max_length=64, default="LED STUDIO")

    # Specs técnicos (snapshot en sincronización)
    potencia_w      = models.CharField(max_length=16, blank=True)   # "180W" (FieldId 267)
    proteccion_ip   = models.CharField(max_length=16, blank=True)   # "IP20" (FieldId 273)
    tipo_fuente     = models.CharField(max_length=64, blank=True)   # "Led Integrado" (FieldId 264)

    # Estado de sincronización
    sincronizado_at = models.DateTimeField(auto_now=True)
    activo_vtex     = models.BooleanField(default=True)

    class Meta:
        indexes = [models.Index(fields=["sku"]), models.Index(fields=["vtex_product_id"])]
```

**Por qué guardar specs en este modelo si VTEX es la fuente de verdad:** evita un round-trip a VTEX en cada vista del catálogo. La sincronización los actualiza. El snapshot histórico se hace en `ProcesoEtiqueta` (siguiente modelo) en el momento exacto de generar.

#### `etiquetas.ProcesoEtiqueta`

Una fila por cada generación de etiqueta. Es el registro inmutable.

```python
class ProcesoEtiqueta(models.Model):
    TIPO_EXTERIOR = "EXT"
    TIPO_INTERIOR = "INT"
    TIPO_SHIPPING = "SHP"
    TIPOS = [
        (TIPO_EXTERIOR, "Etiqueta Exterior"),
        (TIPO_INTERIOR, "Etiqueta Interior"),
        (TIPO_SHIPPING, "Shipping Mark"),
    ]

    # Identidad
    creado_at       = models.DateTimeField(auto_now_add=True, db_index=True)
    creado_por      = models.ForeignKey(User, on_delete=models.PROTECT)
    tipo            = models.CharField(max_length=3, choices=TIPOS, db_index=True)

    # Referencia al producto (no se borra: PROTECT)
    producto        = models.ForeignKey(Producto, on_delete=models.PROTECT)

    # Inputs del flujo
    po              = models.CharField(max_length=64, db_index=True)
    fecha_fabricacion = models.DateField()

    # Snapshot inmutable (JSON con TODO lo necesario para reconstruir)
    snapshot        = models.JSONField()

    # QR (valor exacto que va embebido)
    qr_valor        = models.CharField(max_length=255)

    class Meta:
        indexes = [
            models.Index(fields=["po"]),
            models.Index(fields=["creado_at"]),
            models.Index(fields=["tipo", "creado_at"]),
        ]
```

**Estructura del campo `snapshot` (JSON)** — congela en el instante T:

```json
{
  "vtex_product_id": "3174",
  "vtex_sku_id": "3622",
  "sku": "C35400035",
  "nombre": "PLAFÓN LED STUDIO RETRAÍDO REDONDO 180W LUZ CÁLIDA Ø100x8CM",
  "imagen_url": "https://ledstudiocl.vteximg.com.br/.../C35400035-1-.jpg",
  "marca": "LED STUDIO",
  "potencia_w": "180W",
  "proteccion_ip": "IP20",
  "tipo_fuente": "Led Integrado",
  "tension_fija": "200-240V~",
  "frecuencia_fija": "50Hz",
  "clase_electrica_fija": "Clase II",
  "temp_ambiente_fija": "-15°C a 40°C",
  "pais_fabricacion_fija": "CHINA",
  "uso_fijo": "Interior",
  "po": "LSC-002807",
  "fecha_fabricacion_iso": "2026-06-15",
  "fecha_fabricacion_etiqueta_larga": "JUNIO 2026",
  "fecha_fabricacion_etiqueta_corta": "jun-26",
  "fecha_qr": "15062026"
}
```

**Decisión clave:** las constantes globales (Tensión, Frecuencia, Clase, Temp, País, Uso) se copian al snapshot **incluso si son constantes globales**. Esto protege contra el caso "mañana cambias la norma a 'Clase I' y necesitas regenerar una etiqueta vieja con su valor original".

**Por qué snapshot JSON y no campos separados:** flexibilidad. Cuando agreguen un nuevo campo a la etiqueta no se necesita migración. Las consultas/búsquedas se hacen por los campos indexados (SKU, PO, fecha, tipo); el snapshot es solo para regenerar el PDF.

#### Índices y búsquedas

Consulta histórica del spec → "Buscar por SKU, PO, fecha, ID proceso". Cubierto con:
- `producto.sku` ya indexado en `Producto`
- `ProcesoEtiqueta.po` indexado
- `ProcesoEtiqueta.creado_at` indexado
- ID proceso = PK

---

### 1.2 Integración VTEX

#### Cliente

Crear `cmx/integrations/vtex/client.py` **standalone** (no se importa el de MW por dos razones: MW es un proyecto distinto con base distinta de `BaseConnector`, y cmx solo necesita 3 endpoints — duplicar es menos costoso que acoplar). El cliente lee credenciales desde `settings` (que las lee de env vars o `.env`).

#### Endpoints a consumir

| Operación | Método | URL | Uso en cmx |
|---|---|---|---|
| **Resolver SKU code → SKU ID** | GET | `/api/catalog_system/pvt/sku/stockkeepingunitidbyrefid/{refId}` | Cuando admin busca por SKU code en el formulario |
| **Obtener SKU completo** | GET | `/api/catalog_system/pvt/sku/stockkeepingunitbyid/{skuId}` | Sincronización: trae specs + imagen + nombre |
| **Búsqueda paginada** | GET | `/api/catalog_system/pvt/products/GetProductAndSkuIds?categoryId=0&from={a}&to={b}` | Sincronización masiva (cron opcional) |

**Headers requeridos** (todos):
```
X-VTEX-API-AppKey: <APP_KEY>
X-VTEX-API-AppToken: <APP_TOKEN>
Accept: application/json
```

#### Mapeo specifications → campos del modelo

Del JSON `ProductSpecifications`/`SkuSpecifications` del endpoint 2:

| Campo modelo | Origen | Fallback si vacío |
|---|---|---|
| `potencia_w` | `ProductSpecifications` donde `FieldId == 267` → `FieldValues[0]` | `""` (la etiqueta mostrará "MAX -") |
| `proteccion_ip` | `FieldId == 273` → `FieldValues[0]` | `"IP20"` |
| `tipo_fuente` | `FieldId == 264` → `FieldValues[0]` | `"Led Integrado"` |
| `marca` | `BrandName` (top-level) | `"LED STUDIO"` |
| `nombre` | `ProductName` | requerido — error si falta |
| `imagen_url` | `ImageUrl` (top-level) | `""` (etiqueta sin imagen) |

#### Estrategia de sincronización

**On-demand al generar.** Cuando el admin elige un SKU en el formulario, antes de armar el snapshot:

1. Si `Producto.sincronizado_at > now - 24h` → usa los datos en BD.
2. Si está obsoleto o no existe → llamar VTEX `get_product_by_sku(sku_id)` y `upsert` en `Producto`.
3. Construir el snapshot desde el `Producto` recién sincronizado.

Esto evita un cron de sincronización masiva. Si más adelante se requiere catálogo navegable, se agrega un comando de management `python manage.py sync_vtex` que itera el endpoint paginado.

#### Constantes globales (en `settings`)

```python
ETIQUETA_TENSION         = "200-240V~"
ETIQUETA_FRECUENCIA      = "50Hz"
ETIQUETA_CLASE_ELECTRICA = "Clase II"
ETIQUETA_TEMP_AMBIENTE   = "-15°C a 40°C"
ETIQUETA_PAIS_FAB        = "CHINA"
ETIQUETA_USO             = "Interior"
ETIQUETA_POTENCIA_PREFIX = "MAX "
```

---

## 2. Arquitectura de plantillas PDF y QR

### 2.1 Stack de generación

```
ProcesoEtiqueta.snapshot  →  Template Django HTML+CSS  →  WeasyPrint  →  PDF (HttpResponse)
                                       ↑
                              QR generado on-the-fly
                              (qrcode → BytesIO → base64 data:)
```

- **Sin almacenamiento.** El PDF se construye en cada GET de `/proceso/<id>/pdf/` y se devuelve como `HttpResponse(content_type="application/pdf")`.
- **QR embebido como data URI:** `qrcode.make(qr_valor)` → PIL Image → BytesIO → `base64` → `<img src="data:image/png;base64,...">`. Esto evita archivos temporales y mantiene la regeneración determinista.
- **Imagen del producto:** se hace `requests.get(imagen_url)` con timeout corto, se codifica como data URI y se embebe. Si la URL falla (404, timeout), se muestra un placeholder gris.

### 2.2 Formato del QR

Spec: `SKU/FECHA/PO`. Ejemplo: `C35400035/02022024/LSC-002807`.

Fecha = `DDMMYYYY` (sin separadores), derivado de `fecha_fabricacion`. Se computa en el momento de generar y se guarda en `qr_valor` para auditoría.

### 2.3 Plantillas por tipo

#### A. `etiquetas/templates/etiquetas/exterior.html`

Replica fiel de la **página 2 del PDF** (cuadrado con borde, layout horizontal 2-columnas):

```
┌────────────────────────────────────────────────┐
│  Modelo: {SKU}, Marca: LED STUDIO   ┌──┐  ┌──┐ │
│  Tensión: 200-240V~, Frecuencia: 50Hz│QR│  │  │ │
│  Potencia: MAX {potencia_w}, Protec: │  │  │IM│ │
│      {proteccion_ip}                 └──┘  │AG│ │
│  Tipo de fuente luminosa: {tipo_fuente}    │EN│ │
│  Indicación de uso: Interior               │  │ │
│  Clase II, T° Ambiente: -15°C a 40°C       └──┘ │
│  PO: {po},  Fecha de fabricación: {JUNIO 2026}  │
│  Hecho en China                                 │
└────────────────────────────────────────────────┘
```

Tipografía: Arial / sans-serif. Modelo y Marca y PO y Fecha en **bold**.

**Layout impresión:** la página 2 del PDF muestra 4 etiquetas en grilla 2×2. La plantilla soportará un parámetro `?por_pagina=4` (default 4) que repite la misma etiqueta N veces en grilla CSS. Útil para imprimir hojas A4 listas para cortar.

**Tamaño físico individual:** pendiente confirmar en `_inputs/tamanos_etiquetas.txt`. Asumo provisionalmente **100×60 mm** (cabe 4 en A4 horizontal con márgenes).

#### B. `etiquetas/templates/etiquetas/interior.html` (PROPUESTA — pendiente aprobación visual)

Versión compacta, sin imagen ni grid. Va pegada al producto.

```
┌──────────────────────────────────┐
│  ┌──┐  Modelo: {SKU}             │
│  │QR│  Marca: LED STUDIO         │
│  └──┘  Tensión: 200-240V~  50Hz  │
│        Pot: MAX {W}  Prot: IP20  │
│        Clase II  -15°C/40°C      │
│        PO: {po}  Fab: {jun-26}   │
│        Hecho en China            │
└──────────────────────────────────┘
```

**Tamaño físico propuesto:** 50×30 mm (rollo de etiquetas térmicas estándar). Un PDF = una etiqueta (no grid).

#### C. `etiquetas/templates/etiquetas/shipping_mark.html`

Replica fiel de **página 1 del PDF**:

```
┌───────────────────────────────────────┐
│           [ LED STUDIO logo ]         │
│                                       │
│  CTN: ___  DE  ___                    │
│  CÓDIGO SKU:   {SKU en grande}        │
│  CANTIDAD:    ______  PCS    ┌─────┐  │
│  PESO (KG):   ______  KGS    │ QR  │  │
│  ORIGEN:      CHINA           │     │  │
│  FECHA:       {jun-26}       └─────┘  │
│  N° PEDIDO:   {PO}                    │
└───────────────────────────────────────┘
```

- Espacios en blanco (`___`) son texto literal subrayado para llenar a mano.
- Logo: archivo estático `static/img/logo_ledstudio.png` (extraído de la página 1 del PDF; pendiente recibir versión vectorial si existe).
- **Tamaño físico propuesto:** 150×100 mm (etiqueta grande para caja master).

### 2.4 Plantilla base compartida

`etiquetas/templates/etiquetas/_base.html` define:
- `@page { size: <tamaño>; margin: 0; }` parametrizable por tipo
- Reset CSS
- Font family
- Carga del filtro `qr_data_uri` (custom template tag que recibe el string del QR y devuelve `data:image/png;base64,...`)

### 2.5 Custom template tags

`etiquetas/templatetags/etiqueta_tags.py`:

```python
@register.filter
def qr_data_uri(valor):
    """Genera QR y devuelve data URI lista para <img src=...>"""

@register.filter
def fecha_larga(fecha):
    """date → 'JUNIO 2026' (en español, mes en mayúscula)"""

@register.filter
def fecha_corta(fecha):
    """date → 'jun-26'"""

@register.filter
def imagen_remota_data_uri(url):
    """URL → data URI. Cachea localmente por hash de URL en /tmp para evitar refetches en la misma request."""
```

---

## 3. Flujos UI + URLs Django

### 3.1 Mapa de URLs

```
/                                  → home (resumen / accesos rápidos)
/etiquetas/nueva/                  → formulario de generación (paso 1: buscar SKU)
/etiquetas/nueva/<sku>/            → formulario (paso 2: tipo, PO, fecha)
/etiquetas/historial/              → tabla con filtros (SKU, PO, fecha, tipo)
/etiquetas/proceso/<id>/           → detalle de proceso (muestra snapshot)
/etiquetas/proceso/<id>/pdf/       → GET → devuelve PDF generado on-the-fly
/etiquetas/proceso/<id>/regenerar/ → alias de /pdf/ (mismo endpoint, log "regenerado")
/productos/                        → catálogo local (lista de Productos sincronizados)
/productos/sincronizar/            → POST → fuerza re-sync VTEX de un SKU
/admin/                            → Django admin estándar
/login/, /logout/                  → auth standard
```

### 3.2 Pantallas (wireframes textuales)

#### S1 — Home

```
┌─────────────────────────────────────────────────┐
│ CMX · Etiquetas LED Studio          [user ▾]    │
├─────────────────────────────────────────────────┤
│                                                 │
│  [ + Generar nueva etiqueta ]                   │
│  [ 🔍 Buscar en historial ]                     │
│                                                 │
│  Últimos 10 procesos                            │
│  ┌───────┬─────────────┬──────┬──────┬────────┐ │
│  │ #ID   │ SKU         │ Tipo │ PO   │ Fecha  │ │
│  └───────┴─────────────┴──────┴──────┴────────┘ │
└─────────────────────────────────────────────────┘
```

#### S2 — Nueva etiqueta (paso 1)

```
┌─────────────────────────────────────────────────┐
│ Nueva etiqueta · 1/2 · Seleccionar SKU          │
├─────────────────────────────────────────────────┤
│  SKU:  [_______________]  [ Buscar ]            │
│                                                 │
│  Resultado:                                     │
│  ┌─────────────────────────────────────────┐    │
│  │ [imagen]  C35400035 · PLAFÓN LED ...    │    │
│  │           Marca: LED Studio             │    │
│  │           Última sync: hace 2 horas ✓   │    │
│  │           [ Resincronizar VTEX ]        │    │
│  │           [ Continuar → ]               │    │
│  └─────────────────────────────────────────┘    │
└─────────────────────────────────────────────────┘
```

- "Buscar" → AJAX → `/api/sku/<code>/preview` → si está en BD muestra; si no, sincroniza con VTEX y muestra.
- Si VTEX devuelve 404 → muestra "SKU no existe en VTEX".

#### S3 — Nueva etiqueta (paso 2)

```
┌─────────────────────────────────────────────────┐
│ Nueva etiqueta · 2/2 · Datos de la generación   │
├─────────────────────────────────────────────────┤
│  Producto:  C35400035 · PLAFÓN ...  [ cambiar ] │
│                                                 │
│  Tipo:      ( ) Exterior  ( ) Interior          │
│             ( ) Shipping Mark                   │
│                                                 │
│  PO:           [LSC-______]                     │
│  Fecha fab.:   [📅 2026-06-15]                  │
│                                                 │
│  Vista previa del QR: C35400035/15062026/LSC-…  │
│                                                 │
│  [ Cancelar ]              [ Generar PDF ]      │
└─────────────────────────────────────────────────┘
```

- Submit → crea `ProcesoEtiqueta`, redirige a `/etiquetas/proceso/<id>/pdf/` que devuelve el PDF directamente (descargable / imprimible).

#### S4 — Historial

```
┌─────────────────────────────────────────────────┐
│ Historial                                       │
├─────────────────────────────────────────────────┤
│ SKU [____]  PO [____]  Desde [📅]  Hasta [📅]   │
│ Tipo [Todos ▾]  ID [____]    [ Buscar ]         │
├─────────────────────────────────────────────────┤
│ #ID  Creado     Usuario  Tipo  SKU       PO     │
│ 1284 16/06 14:22 will    EXT   C354…   LSC-…   ▾│
│ 1283 16/06 14:20 will    SHP   C354…   LSC-…   ▾│
│ ...                                             │
└─────────────────────────────────────────────────┘
```

- Cada fila tiene menú "▾" con acciones: **Ver detalle**, **Regenerar PDF**.

#### S5 — Detalle de proceso

Tarjeta con todos los campos del snapshot + dos botones grandes: **Descargar PDF** y **Regenerar PDF**.

### 3.3 Validaciones

- **PO**: regex `^LSC-\d{6}$` (configurable en settings — si los formatos varían, lo soltamos).
- **Fecha fabricación**: no puede ser futura más allá de 90 días (sanity check).
- **SKU**: debe existir en BD o en VTEX. Si VTEX falla por red → error explícito, no se crea proceso.

### 3.4 Permisos

- Todas las URLs (excepto `/login/`) requieren login (`LoginRequiredMixin`).
- Admin Django para gestionar usuarios. No hay roles distintos en la fase 1.

---

## 4. Plan de implementación por fases

Cada fase tiene un criterio de aceptación concreto. No se pasa a la siguiente sin validación.

### Fase 1 — Scaffold + modelos + admin (≈ 2-4h)

- [ ] Proyecto Django creado, `requirements.txt` con: `django`, `mysqlclient`, `weasyprint`, `qrcode[pil]`, `requests`, `python-dotenv`.
- [ ] Apps: `productos`, `etiquetas`.
- [ ] Modelos `Producto` y `ProcesoEtiqueta` con migraciones aplicadas a MySQL.
- [ ] Admin Django con ambos modelos editables.
- [ ] Settings con las constantes `ETIQUETA_*` y `VTEX_*` (leídas de `.env`).
- [ ] `python manage.py runserver` arranca y `/admin/` muestra los modelos.

**Aceptación:** crear manualmente un `Producto` en admin, crear un `ProcesoEtiqueta` con snapshot inventado, verificar que se persiste.

### Fase 2 — Integración VTEX (≈ 2-3h)

- [ ] `cmx/integrations/vtex/client.py` con métodos: `resolve_sku_id(refId)`, `get_sku(sku_id)`.
- [ ] Servicio `sync_producto_desde_vtex(sku_code)` que hace upsert en `Producto`.
- [ ] Mapper de `ProductSpecifications` a campos del modelo (FieldId 267, 273, 264).
- [ ] Tests unitarios con `responses` o `requests-mock` mockeando VTEX.
- [ ] Comando de management `python manage.py vtex_sync_sku C35400035` para probar end-to-end.

**Aceptación:** `python manage.py vtex_sync_sku C35400035` crea/actualiza el `Producto` con los datos reales de VTEX.

### Fase 3 — Generación PDF Shipping Mark (≈ 3-4h)

Empezamos por shipping mark porque es el más simple (sin imagen producto, sin grilla, sin specs técnicas).

- [ ] Template `shipping_mark.html` con CSS para WeasyPrint.
- [ ] Logo LED Studio extraído del PDF y guardado como `static/img/logo_ledstudio.png`.
- [ ] Custom tag `qr_data_uri`, filtros `fecha_corta`.
- [ ] Vista `proceso_pdf(request, id)` que: lee snapshot, renderiza HTML, llama WeasyPrint, devuelve `HttpResponse(pdf, content_type="application/pdf")`.
- [ ] Formulario mínimo en `/etiquetas/nueva/` (sin estética todavía, funcional) que crea el proceso y redirige al PDF.

**Aceptación:** generar un shipping mark con SKU real y compararlo visualmente con la página 1 del PDF de referencia. Diferencias menores OK, layout y campos correctos obligatorio.

### Fase 4 — Generación PDF Exterior (≈ 3-4h)

- [ ] Template `exterior.html` replicando fielmente la página 2 (grid 2×2).
- [ ] Filtro `imagen_remota_data_uri` con cache in-memory por request.
- [ ] Filtro `fecha_larga`.
- [ ] Manejo de imagen producto faltante (placeholder).

**Aceptación:** generar exterior para un SKU con imagen → coincide con la página 2 del PDF.

### Fase 5 — Generación PDF Interior (≈ 2h)

- [ ] Template `interior.html` con el layout propuesto (sin imagen, compacto).
- [ ] **Revisión visual con el usuario antes de avanzar** — esta es la propuesta nueva, no replica.

**Aceptación:** usuario aprueba el layout propuesto (o lo ajustamos).

### Fase 6 — UI completa (≈ 4-6h)

- [ ] Templates base con Bootstrap 5.
- [ ] Pantallas S1 a S5.
- [ ] AJAX para preview de SKU con sincronización on-demand.
- [ ] Validaciones front + back.

**Aceptación:** usuario hace un flujo completo desde el home: buscar SKU, llenar datos, generar PDF, ver historial, regenerar — todo navegable.

### Fase 7 — Historial avanzado + regeneración (≈ 2-3h)

- [ ] Filtros combinados de historial (SKU, PO, fecha, tipo, ID).
- [ ] Paginación.
- [ ] Endpoint `/etiquetas/proceso/<id>/regenerar/` con log de regeneración (campo opcional `regenerado_at` o tabla auditoría).

**Aceptación:** generar etiqueta hoy, modificar el `Producto` en admin, regenerar la etiqueta antigua → debe usar el snapshot original, NO los datos nuevos.

### Fase 8 — Hardening (≈ 2-3h)

- [ ] Logs estructurados.
- [ ] Manejo de errores VTEX (timeout, 401, 404).
- [ ] CSRF, configuración de seguridad Django para producción.
- [ ] Tests de integración del flujo end-to-end.
- [ ] Dockerfile + `docker-compose.yml` con MySQL (opcional según despliegue).

**Aceptación:** suite de tests pasa, app desplegable.

---

## 5. Riesgos conocidos y mitigaciones

| Riesgo | Mitigación |
|---|---|
| VTEX cae o tarda en sincronizar al generar etiqueta | Cache de 24h en `Producto`; si VTEX no responde, usa lo que hay en BD con warning visible al usuario |
| Imagen producto de VTEX cambia de URL (CDN) | Se reembebe en cada regeneración, no se cachea de forma permanente; OK si la URL del snapshot sigue siendo válida |
| Imagen producto desaparece (404) | Placeholder gris; el resto de la etiqueta sigue siendo válido |
| Cambio de norma (Clase, Temp, etc.) | Las constantes están en `settings`. Para procesos viejos NO afecta (snapshot fijo). Para nuevos basta cambiar settings. Si en el futuro un producto necesita override, se agrega campo opcional al modelo y al snapshot |
| Tamaños físicos de etiquetas distintos a los asumidos | Centralizados en CSS variable `@page size`; un solo punto para ajustar por tipo |
| WeasyPrint en Windows requiere GTK | Documentar instalación en README; alternativa: `xhtml2pdf` (más limitado en CSS) si bloquea |

---

## 6. Pendientes antes de empezar Fase 1

- [ ] Confirmar **tamaños físicos reales** de cada etiqueta (`_inputs/tamanos_etiquetas.txt`).
- [ ] **Logo en alta resolución** (idealmente SVG). Si no, lo extraigo del PDF.
- [ ] Confirmar **regex de PO** (asumo `LSC-\d{6}`, pero puede variar).
- [ ] **MySQL local** corriendo (versión 8+) con base creada para cmx.
- [ ] Aprobación de este documento.

---

## 7. Lo que NO se construye en esta fase

Para acotar y no inflar:

- Catálogo VTEX completo navegable (la búsqueda es por SKU directo).
- Roles/permisos granulares (todos los usuarios autenticados pueden todo).
- Generación masiva (1 SKU = 1 proceso).
- Exportación de historial a Excel/CSV (se puede agregar con `import-export` en una fase 9 si lo piden).
- Almacenamiento de PDFs (se descartó por diseño).
- Webhook VTEX para sincronización en tiempo real (la sincronización es on-demand).
