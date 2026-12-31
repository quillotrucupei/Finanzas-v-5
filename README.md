# Finanzas HMI

App personal para registrar gastos desde el iPhone. Los datos viven solo en el teléfono; el día que quieras se pegan en la tabla Movimientos de un libro de Excel (Finanzas_DB) que funciona en Excel en la web, sin macros.
La página no envía nada a ningún servidor y este repositorio no contiene datos financieros.

## Contenido del repositorio

| Archivo | Para qué |
|---|---|
| `index.html` | La app completa: registro, dashboard del mes, vista anual, movimientos y ajustes |
| `manifest.webmanifest`, `icon-*.png` | Ícono y modo app al agregarla a la pantalla de inicio |
| `sw.js` | Permite abrir la app sin señal (guarda solo la página, no datos) |
| `.gitignore` | Evita subir por error el Excel, la configuración, los cierres y los respaldos |

No van en el repositorio: `Finanzas_DB.xlsx`, el CSV de configuración, los archivos de envío y los respaldos. Tienen tus números.

## 1. Publicar en GitHub Pages (una sola vez)

1. En GitHub crea un repositorio público (GitHub Pages gratis requiere público), por ejemplo `finanzas`.
2. Sube los archivos de esta carpeta a la raíz del repositorio (Add file > Upload files).
3. Settings > Pages > Build and deployment > Source: "Deploy from a branch". Branch: `main`, carpeta `/ (root)`. Save.
4. En 1 o 2 minutos la app queda en `https://TU-USUARIO.github.io/finanzas/`.

## 2. Instalar en el iPhone

1. Abre la URL en Safari.
2. Toca Compartir > "Agregar a pantalla de inicio".
3. Abre la app desde ese ícono, siempre. El ícono guarda sus datos aparte de la pestaña de Safari, y Safari no borra por inactividad los datos de apps en la pantalla de inicio.
4. Importa la configuración: el CSV que se descarga de la hoja Config_App de Finanzas_DB (ver sección 5).

## 3. Uso diario

Monto > categoría > subcategoría > check "Compartido con [nombre]" o "Dividido a la mitad" > Guardar.
Al elegir Compras atípicas o Ingresos irregulares aparecen Tipo, ¿Recurrente? y Comentario / explicación, que alimentan la hoja Atipicos del Excel.
"Reembolso o descuento" registra el monto restando. La proporción compartida se cambia en Ajustes; cada movimiento guarda la proporción con la que se registró.

### Comparativas del mes

La pestaña del mes muestra dos comparativas, cada una con y sin compras atípicas. "Sin atípicas" quita el gasto atípico y también su budget.

| Comparativa | Cálculo | Ingresos irregulares | Inversión |
|---|---|---|---|
| Vs ingreso neto (disponible final) | Ingreso neto + irregulares - gastos - inversión | Sí | Sí |
| Vs budget | Budget - gastos | No | No |

Cada recuadro de arriba (budget, ingreso, disponible final, inversión y vs plan) se toca para ver su cálculo línea por línea. "Vs plan (colchón)" compara lo que te sobra con el colchón: lo que te sobraría si el mes sale según el plan (ingreso neto - budget - meta de inversión + promedio de irregulares).

En "Por categoría", toca una categoría para ver sus subcategorías y toca una subcategoría para ver las entradas que forman su total: fecha, comentario, tu parte y estado. Toca una entrada para ver su detalle, editarla o borrarla. Lo que vino del histórico de Excel sale como una sola línea, porque la configuración trae el total por mes y no cada movimiento.

En la gráfica "Gasto acumulado vs ritmo del budget", la línea del budget empieza en el total de tus gastos recurrentes del mes (tu parte) y sube en línea recta hasta el budget total el último día. Lo confirmado cuenta con su monto real y lo que falta por confirmar, con el monto de la plantilla; lo omitido y lo pausado no cuentan. Debajo de la gráfica, "Ver cuáles" abre la lista. Si el mes no tiene recurrentes en la app, la línea empieza en 0.

Dashboard_Mes de Finanzas_DB tiene las comparativas y el plan del mes (filas 64 a 88) con fórmulas.

### Gastos recurrentes

Renta, servicios, suscripciones y cualquier pago fijo se definen una vez en Ajustes > Gastos recurrentes: descripción, categoría, subcategoría, monto, división, día del mes, frecuencia (mensual, cada 2 meses, trimestral, cada 4 meses, semestral o anual) y primer mes.
Desde el mes en que lo creas, cada mes aparecen arriba en Registrar como "Recurrentes por confirmar". Opciones por cada uno:

- **Confirmar**: crea un movimiento normal con la fecha de su día del mes (si el mes es más corto, el último día).
- **Editar**: confirma solo ese mes con otro monto, fecha o comentario. La plantilla no cambia y el movimiento guarda el monto de la plantilla para comparar.
- **Omitir**: ese mes no se registra (queda en el Registro de cambios).

No se duplica: un mes queda resuelto cuando ya hay un movimiento de esa plantilla para ese mes o se omitió. Si borras ese movimiento antes de enviarlo, vuelve a quedar por confirmar. Si ya registraste a mano un gasto en la misma subcategoría ese mes, la app te avisa para que no lo confirmes dos veces.
La lista se mantiene en la hoja **Recurrentes** de Finanzas_DB (ID, nombre, categoría, monto, división, día, frecuencia, primer mes, activa) y llega a la app en las filas `rec` de Config_App al importar la configuración: se crean o actualizan por ID y las que borres del Excel quedan pausadas. También se pueden agregar desde la app.
Lo que no confirmes se sigue proponiendo hasta dos meses después. En Excel la fila llega con Origen App, la descripción en Comentario y "Sí (R-XXXX)" en la columna Recurrente, así sabes de qué plantilla salió.

## 4. Enviar a Excel (el día que quieras)

No hace falta esperar a fin de mes. Cada movimiento tiene su propio estado: Pendiente, Enviado (con un Lote) o En Excel.

1. App > Movimientos > "Enviar a Excel (archivo)" o "Copiar filas para Excel". Incluye todo lo que no has confirmado, de cualquier mes, y le pone un Lote (ej. L-20261214-081233).
2. En Excel en la web abre Finanzas_DB, hoja Movimientos, selecciona la celda de la columna A justo debajo de la última fila de la tabla y pega con Ctrl+V (columnas A a O).
3. Revisa la hoja Control_Cargas: en la fila del lote, Filas y Suma del lote deben ser iguales a lo que dice la app o el archivo del envío, y Con error = 0.
4. En la app toca "Ya lo pegué en Excel".

Cada fila cae en su mes por su fecha, así que un envío del 3 de enero puede traer días de diciembre y de enero.
Si envías y no confirmas, el siguiente envío vuelve a incluir esas filas. Si ya estaban pegadas, salen como DUPLICADO (no suma), así que no se cuentan doble y tampoco se pierden.
Una fila enviada no se edita. Si no la pegaste, "No lo pegué: anular envío" la devuelve a Pendiente. Si ya la pegaste, confírmala y registra un ajuste.

## 5. Configuración (budget, ingreso, categorías)

En Finanzas_DB: hoja Config_App > Archivo > Exportar > Descargar esta hoja como CSV. En la app: Ajustes > Importar configuración. También acepta el .xlsx (la hoja Config_App o el libro Finanzas_DB completo, guardado en Excel para que tenga los valores calculados).
Hazlo al inicio de cada año y cuando cambies budget, ingreso, meta o categorías. El ingreso cambia agregando una fila en la tabla Ingresos ("vigente desde"); el budget de 2027 arranca igual al de 2026 y se cambia escribiendo el monto nuevo en la tabla Budget.
Excel en la web exporta ese CSV solo en ASCII: usa nombres de categoría sin acentos.

## 6. Trazabilidad

| Dónde | Qué queda registrado |
|---|---|
| App, cada movimiento | ID único, fecha, hora de captura, monto del recibo, división, proporción, tipo, comentario |
| Archivo del envío | Las filas exactas de un Lote, con su suma para cuadrar y un CSV descargable |
| Finanzas_DB, Control_Cargas | Una fila por Lote: filas, duplicadas, errores y suma, para cuadrar contra la app |
| Finanzas_DB, Movimientos | Una fila por gasto con su Origen (App o celda del archivo anterior), su Lote y una columna Control |
| Finanzas_DB, Control_Migracion | Cuadre de cada celda y de cada total mensual del archivo anterior contra lo migrado |
| Finanzas_DB, Resumen | Fila Cuadre que compara el total de gastos con la suma directa de Movimientos |

## 7. Respaldo

Ajustes > "Exportar respaldo" (la app avisa si pasan más de 7 días). "Restaurar desde respaldo" agrega solo los movimientos que falten (por ID).

## Limitaciones

| Tema | Detalle |
|---|---|
| Datos solo en el teléfono | Sin respaldo, se pierden si borras los datos de Safari o cambias de iPhone |
| Sin sincronización | El iPad o la computadora no ven lo que registras en el iPhone |
| Pegado en Excel | Si la tabla no se extiende sola al pegar, usa Diseño de tabla > Cambiar tamaño de la tabla. Las fechas en formato AAAA-MM-DD requieren Excel en inglés o español de EE. UU./PR |
| Lo migrado | No tenía fecha: queda en el día 1 de su mes |
