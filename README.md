# Generador de KuDE

Genera la representación impresa (KuDE) de facturas electrónicas de Paraguay a partir del XML descargado de **e-Kuatia** (SIFEN).

- Es un único archivo HTML: se abre con doble clic en cualquier navegador.
- Funciona **sin conexión**. Ningún dato sale de la computadora (la política de seguridad CSP bloquea toda conexión de red).
- Carga XML sueltos, una carpeta entera o un `.zip`; los muestra como hojas o como tabla, con filtros y totales.
- Descarga PDF con texto real (uno por documento, todos en un `.zip` o uno solo combinado) y una planilla Excel.
- Controla cada XML: **firma digital**, dígito verificador del CDC, CDC contra los datos del XML, QR de e-Kuatia y totales.

> La firma se verifica contra el certificado que trae el propio XML: confirma que el contenido no se modificó después de firmarse. No se comprueba en línea que la autoridad certificadora esté habilitada ni el estado del documento en el SIFEN; para eso, consultá el CDC en <https://ekuatia.set.gov.py/consultas/>.

## Uso

1. Abrí `Generador_KuDE.html` (siempre es la última versión).
2. Arrastrá los XML (o una carpeta, o un `.zip`) o tocá «Cargar XML».
3. Revisá los controles y los avisos, y usá «Imprimir» o «Descargar». Ambos actúan sobre los documentos visibles según los filtros.

## Descargar los XML desde SIFEN

En [`herramientas/`](herramientas/LEEME.md) hay un programa que, con la firma digital `.p12` de la empresa, descarga de SIFEN el XML de cada CDC de una lista. Instrucciones en [`herramientas/LEEME.md`](herramientas/LEEME.md).

## Versiones

| Versión | Archivo | Cambios |
|---|---|---|
| 3.1 | [`versiones/Generador_KuDE_v3.1.html`](versiones/Generador_KuDE_v3.1.html) | La información adicional del emisor va al pie, en letra chica, y se puede omitir. |
| 3.0 | [`versiones/Generador_KuDE_v3.0.html`](versiones/Generador_KuDE_v3.0.html) | Firma digital, PDF con texto real, vista de tabla, filtros, totales, Excel, carpetas y .zip (ver abajo). |
| 2.5 | [`versiones/Generador_KuDE_v2.5.html`](versiones/Generador_KuDE_v2.5.html) | Muestra el código de cliente asignado por el emisor y permite buscar por él. |
| 2.4 | [`versiones/Generador_KuDE_v2.4.html`](versiones/Generador_KuDE_v2.4.html) | Ítems bonificados, redondeo por ítem, descuento total y guaraníes sin decimales. |
| 2.3 | [`versiones/Generador_KuDE_v2.3.html`](versiones/Generador_KuDE_v2.3.html) | En notas de crédito y débito, el documento asociado muestra el número de factura en lugar del CDC. |
| 2.2 | [`versiones/Generador_KuDE_v2.2.html`](versiones/Generador_KuDE_v2.2.html) | Correcciones de seguridad y lista con scroll, buscador y filtro (ver abajo). |
| 2.1 | [`versiones/Generador_KuDE_v2.1.html`](versiones/Generador_KuDE_v2.1.html) | Versión inicial publicada en este repositorio. |

Cada versión está en su propio commit del historial.

### v3.1

- La **información adicional del emisor** (leyendas, sucursales, condiciones) ya no ocupa el recuadro de datos de la operación: va debajo de los totales, en letra chica y en un solo párrafo. Los `<br>` que algunos emisores escriben como texto se reemplazan por « · ».
- En «Ajustes» se puede desactivar «Imprimir la información adicional del emisor».

### v3.0

**Controles**
- **Firma digital:** se verifica la firma XMLDSig del documento (canonicalización exc-c14n, huella SHA-256 y RSA-SHA256 con el certificado incluido). Detecta cualquier cambio posterior a la firma. Se muestra quién firmó, la autoridad certificadora y la vigencia del certificado.
- **Avisos** (no invalidan el documento): dígito verificador del RUC del emisor y del receptor, fecha de emisión futura o fuera del timbrado, número repetido con distinto CDC, firma fuera de la vigencia del certificado y documento emitido a otro RUC.
- **Mi RUC** (en «Ajustes»): si se completa, avisa cuando un documento está emitido a otro RUC.
- Los XML repetidos (mismo CDC) se omiten y se informa cuántos.

**Hoja y PDF**
- El PDF se dibuja con **texto real**: se puede buscar y copiar, pesa mucho menos y se ve nítido. Si el detalle ocupa más de una hoja, repite el encabezado de la tabla y numera «Página 1 de 2».
- Se imprime el **motivo** de las notas de crédito y débito, la orden de compra o de venta, la información adicional del emisor y el número de **protocolo de autorización**.
- Al imprimir ya no aparecen la ruta del archivo ni la fecha del navegador en los bordes.
- Los nombres de los PDF empiezan con la fecha: `AAAA-MM-DD_Proveedor_número.pdf`.

**Trabajo con muchos documentos**
- Carga de una **carpeta** entera (arrastrándola o con «Elegir carpeta…») o de un **.zip**, hasta 500 XML por vez.
- Vista **Tabla** ordenable por fecha, tipo, número, proveedor, cliente, IVA, total o estado.
- Filtros por tipo, proveedor y rango de fechas, además del buscador; la barra de **totales** suma los documentos visibles por moneda (las notas de crédito restan).
- **Nombres de locales** por código de cliente (en «Ajustes»); se usan en la lista, la tabla, el buscador y la planilla, pero no se imprimen en el KuDE.
- Las notas de crédito se vinculan con su factura cuando las dos están cargadas.
- Descargas: un solo PDF con todos, PDF individuales en un `.zip`, PDF sueltos o **planilla Excel** (`.xlsx`, una fila por documento, notas de crédito en negativo).

**Interfaz**
- Botón «Cargar XML» y menú «Descargar» en la barra superior; «Quitar todas» pide confirmación.
- Zoom y «Ajustar» para la vista previa; en el celular se ajusta solo al ancho.

**Técnico**
- Se quitó html2canvas: el PDF ya no se genera como imagen.

### v2.5

- Muestra el **código de cliente** que el emisor asigna al receptor (`dCodCliente`), en la hoja y en la lista. Algunos proveedores lo usan para distinguir locales o sucursales del mismo cliente (por ejemplo `29638-1`, `29638-2`).
- El buscador también encuentra facturas por ese código.

### v2.4

- **Ítems bonificados:** un ítem con descuento del 100 % (total neto 0) ya no toma su total bruto, que hacía fallar el control «Suma de ítems = total de la operación».
- **Redondeo:** los controles de suma de ítems e IVA admiten hasta 1 Gs. de diferencia por ítem (0,01 en otras monedas), porque cada ítem puede venir redondeado por separado. La diferencia se muestra en el detalle del control.
- **Descuento total:** ya no se suma dos veces (`dDescTotal` ya incluye los descuentos por ítem).
- **Guaraníes sin decimales:** los montos en guaraníes se imprimen redondeados y sin coma; las demás monedas siguen con 2 decimales.

### v2.3

- En **notas de crédito y de débito**, el campo «Documento asociado» muestra el tipo y número del documento (por ejemplo, `Factura electrónica N° 001-002-0000777`) obtenidos del CDC asociado, en lugar del CDC completo.
- Antes de convertirlo se verifica el dígito verificador del CDC; si no es válido, se muestra el CDC tal cual para no imprimir un número equivocado.
- En las facturas y en los documentos asociados impresos (no electrónicos) no cambia nada.

### v2.2

**Seguridad y robustez**
- Un XML con total negativo ya no cuelga la página (recursión infinita en el monto en letras).
- La generación de PDF trabaja sobre cada factura y bloquea los botones mientras corre, para que el nombre del PDF siempre coincida con su contenido.
- Control del QR más estricto: dominio oficial, sin puerto ni credenciales y con la ruta `/consultas…`.
- La librería de QR se reemplazó por la versión oficial `qrcode-generator` 2.0.4 (la anterior tenía una línea modificada).
- Se quitaron funciones de prueba expuestas en `window` (`__lastPdf`, `__sheetToPdf`, `__printOnly`).
- Máximo 100 archivos por carga. Si una hoja falla, solo esa factura muestra el error.
- CSP ampliada con `frame-src`, `worker-src` y `manifest-src 'none'`.
- Monto en letras con redondeo correcto, nombres de PDF sin punto inicial y tolerancia de suma por moneda.
- La etiqueta «Controles OK» pasa a «Coherencia OK» y se avisa que la firma digital no se verifica.

**Interfaz**
- La lista de facturas tiene su propio scroll; la zona de carga queda siempre visible.
- Buscador por proveedor, número, CDC o archivo, y filtro «Todas / Con fallas / Sin fallas».
- Contador de facturas con fallas, factura seleccionada resaltada y botones más compactos.
- Las notas de ayuda pasan a un desplegable «Información».

## Librerías incluidas

Todas van embebidas en el HTML, idénticas a las publicadas en npm (las versiones hasta la 2.5 incluían además html2canvas 1.4.1):

- [jsPDF](https://github.com/parallax/jsPDF) 4.2.1 (MIT)
- [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 2.0.4 (MIT)

## Si se modifica el código

La CSP del archivo autoriza cada `<script>` por su hash SHA-256. Si se cambia cualquier script, hay que recalcular su hash y actualizar la etiqueta `Content-Security-Policy`; si no, el navegador no lo ejecuta.
