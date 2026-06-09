# Insumos para el diseño técnico

Esta carpeta es temporal — los archivos NO entran al repositorio final. Solo me sirven para
diseñar la integración VTEX y reproducir fielmente los diseños de las etiquetas en WeasyPrint.

Cuando termines de poner los archivos, escríbeme **"insumos listos"** en el chat y arranco
el documento de diseño técnico.

## 1. Credenciales VTEX

Crea un archivo `vtex.env` con este contenido (rellenado):

```
VTEX_ACCOUNT_NAME=
VTEX_ENVIRONMENT=vtexcommercestable
VTEX_APP_KEY=
VTEX_APP_TOKEN=
VTEX_DEFAULT_SALES_CHANNEL=1
```

Notas:
- `VTEX_ACCOUNT_NAME` es el subdominio de la tienda (ej. si la tienda es `ledstudio.vtexcommercestable.com.br`, el account name es `ledstudio`).
- `VTEX_APP_KEY` y `VTEX_APP_TOKEN` se generan en el Admin VTEX → Account Settings → Application Keys, con permisos al menos de **Catalog Read**.
- Si tienes una tienda de QA/staging, mejor entrega esas credenciales primero.

## 2. SKU(s) de ejemplo

Crea un archivo `skus_ejemplo.txt` con 2-3 SKUs reales que pueda usar para inspeccionar la API
y validar el mapeo de especificaciones técnicas. Uno por línea, por ejemplo:

```
C35400035
LSC-002807
```

## 3. Diseños de etiquetas

Pon los archivos de referencia con estos nombres exactos (acepto PDF, PNG o JPG):

- `etiqueta_exterior.pdf` (o `.png` / `.jpg`) — diseño de la **caja**
- `etiqueta_interior.pdf` (o `.png` / `.jpg`) — formato interior (producto)
- `shipping_mark.pdf` (o `.png` / `.jpg`) — Master Carton Label

Si tienes el tamaño físico de cada etiqueta (ancho x alto en mm), agrégalo a un archivo
`tamanos_etiquetas.txt`:

```
exterior: 100x70 mm
interior: 80x50 mm
shipping_mark: 200x150 mm
```

(Esos son ejemplos — reemplaza con los reales.)

## 4. Logo

- `logo_ledstudio.png` (o `.svg`) — el logo que va en el Shipping Mark.

## Checklist rápido

- [ ] `vtex.env` con credenciales
- [ ] `skus_ejemplo.txt` con 2-3 SKUs reales
- [ ] `etiqueta_exterior.*`
- [ ] `etiqueta_interior.*`
- [ ] `shipping_mark.*`
- [ ] `tamanos_etiquetas.txt` (si lo tienes)
- [ ] `logo_ledstudio.*`
