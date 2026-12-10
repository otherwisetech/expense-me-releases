# Cambios en Expense

Todas las versiones son para macOS 11 o posterior en Mac con Apple silicon, con firma *ad hoc*
(la primera vez: clic derecho → Abrir). Las descargas están en
[Releases](https://github.com/otherwisetech/expense-me-releases/releases); las versiones anteriores a
0.3.17 no se publicaron en este repositorio.

## 0.3.24 (2026-12-10)

- **expense me ahora se llama Expense.** La misma app con nombre nuevo: tus libros, ajustes,
  contraseñas guardadas y enlaces siguen igual. La app ahora es **Expense.app**; la primera vez que
  la abres mueve la app vieja "expense me" a la Papelera, y los enlaces y lo que sueltas en el Dock
  se abren en Expense. La app de empresas ahora se llama **Expense Business**.
- **Si también tienes la app de empresas** ("expense"): en macOS "Expense.app" y la vieja
  "expense.app" son el mismo nombre, así que instalar Expense encima la dañaría. Primero actualiza
  la app de empresas a **Expense Business 0.9.27** o posterior y después instala Expense, o instala
  las dos con **Otherwise Hub** 0.8.3 o posterior, que lo hace en ese orden.
- *English:* **expense me is now called Expense.** Same app, same books and settings; the app is
  now **Expense.app** and moves the old "expense me" app to the Trash the first time it opens. The
  business app is now **Expense Business**.
- *English:* **If you also have the business app** ("expense"): on macOS "Expense.app" and the
  old "expense.app" are the same name, so installing Expense over it would damage it. Update the
  business app to **Expense Business 0.9.27** or later first, then install Expense, or install both
  through **Otherwise Hub** 0.8.3 or later, which does it in that order.

## 0.3.23 (2026-12-04)

- **Conectar con mi empresa** (nuevo en Ingresos): si tu empresa lleva sus libros en Expense
  Business, trae tu salario a tu libro y mantenlo al día. Elige el libro de la empresa en este
  computador (solo se lee, no se cambia nada) o pega el código que tu empresa genera al publicar tu
  salario en su servidor Otherwise (Expense Business 0.9.26 o posterior). Solo llega tu salario y
  los pagos que la empresa marcó como hechos; nada de tu libro llega a la empresa. Crea un ingreso
  "Salario" y respeta lo que le pongas; lo que cuenta sigue siendo el depósito en el banco.
  Línea de comandos: `expense-me link …` y `expense-me salary sync`.
- *English:* **Conectar con mi empresa** (in Ingresos) brings your own salary from a company that
  keeps its books in Expense Business, from its book on this computer (read only) or from a code
  for its Otherwise server (Expense Business 0.9.26 or later).

## 0.3.22 (2026-12-03)

- **Desde el celular** (nuevo en Día a día): toma la foto del recibo en el celular y llega a tu
  libro, con la página web o la app de Android. Viene apagado.
- **La tarjeta con que pagaste.** Al revisar un recibo verás "Lo que dice el recibo" y **Pagado
  con**: si los últimos 4 dígitos coinciden con una sola de Mis tarjetas, se enlaza sola. En Mis
  tarjetas, cada tarjeta muestra los recibos pagados con ella.
- **Inicio: este mes y el anterior**, al mismo día. **Cuentas: Sin recibo**, con **Crear gasto**.
- Además: una segunda lectura solo con texto (siempre con un modelo local) cuando la primera falla,
  y una fecha en el futuro se toma como un error de lectura.
- *English:* receipts from the phone (off by default), the card you paid with on each receipt,
  this month vs last month to the same day, and a **Sin recibo** filter in Cuentas.

## 0.3.21 (2026-12-01)

- **Usa mucha menos memoria al revisar recibos.** Cada recibo que abrías en Recibos (y cada zoom)
  se quedaba en memoria y en la tarjeta gráfica hasta cerrar la app; ahora solo guarda las páginas
  que estás viendo y las más recientes. En reposo, después de revisar, pasa de cientos de MB (a
  veces más de 1 GB) a cerca de 100 MB, y el máximo al revisar fotos grandes baja de más de 3 GB a
  menos de 1 GB. Al salir de Recibos se libera la memoria de las páginas.
- *English:* much lower memory use when reviewing receipts: around 100 MB idle after reviewing
  (was hundreds of MB, sometimes over 1 GB) and under 1 GB at peak (was over 3 GB).

## 0.3.20 (2026-12-01)

- **Recibos ahora se puede ordenar, buscar y filtrar.** Ordena por fecha (más recientes o más
  antiguos primero) o por valor (mayor o menor primero); busca por comercio, archivo, categoría o
  valor ("45.000", "45000" y "12,50" funcionan); filtra por estado (con su cuenta), por fecha (este
  mes, últimos 3 meses, este año), por tipo de archivo (PDF, fotos, facturas electrónicas, otros) y
  por categoría. "X de Y por guardar" y **Limpiar filtros**; ↑/↓ y el recibo que se abre después de
  Guardar o Descartar siguen la lista tal como la ves.
- *English:* Recibos can now be sorted by date or amount, searched, and filtered by status, date
  range, file type and category.

## 0.3.19 (2026-11-30)

- **Un tutorial corto** la primera vez que abres tu libro (se repite desde Ayuda → Ver tutorial).
- **Añadir es un menú**: recibos, extracto, ingreso fijo o esperado, suscripción.
- No se publicó en este repositorio; sus cambios vienen en 0.3.20.
- *English:* a short first-run tutorial and Añadir as a menu (not published here; included in 0.3.20).

## 0.3.18 (2026-11-27)

- **Ya no te pide la contraseña del Mac.** Después de cada actualización, macOS volvía a pedir la
  contraseña de inicio de sesión para dejar que Expense usara el llavero, a veces varias veces.
  Ahora las claves que guardas en la app (la del correo y las de tus extractos) quedan en un archivo
  de Expense en este computador que solo tu usuario puede leer, fuera de tus libros y de OneDrive.
- La primera vez que abras esta versión, macOS puede pedir **una última vez** acceso al llavero para
  pasar tus claves guardadas ("Permitir siempre" o "Permitir"). Si eliges "Denegar", no se pierde
  nada: se intenta otra vez al abrir la app.
- *English:* no more Mac password prompts after updates. Saved passwords now live in an Expense
  file on this computer that only your user can read. macOS may ask one last time for keychain
  access the first time you open this version.

## 0.3.17 (2026-11-27)

- **El aspecto de la familia de apps de Otherwise**: la barra lateral con el selector de libro, los
  atajos ⌘1–6, Ajustes y "Tus datos están en este computador"; el pie de página con la versión y
  "Acerca de"; botones y avisos iguales a los de las demás apps. Las pantallas y tus datos no cambian.
- Primera versión publicada en este repositorio público.

## 0.3.16 (2026-11-27)

- **Ingresos en cualquier moneda**: "Agregar ingreso fijo" y "Agregar ingreso esperado" tienen un
  selector de **Moneda** (COP, CAD, USD, EUR…).
- Cada valor dice su moneda ("COP $ 1.800.000", "CA$ 2,000.00"); lo que está en otra moneda muestra
  "≈ COP $ …" debajo.
- Las otras monedas se suman convertidas con la última tasa conocida en lo que esperas este mes, lo
  que puedes gastar, el pronóstico y la Línea de tiempo. Sin tasa, se muestran en su moneda y no se
  suman. Puedes escribir la tasa o pulsar **Traer tasa de hoy en línea** (solo envía el par de monedas
  y la fecha).
- Un pago en otra moneda se reconoce en una cuenta de esa moneda, o convertido.

## 0.3.15 (2026-11-26)

- **Agregar suscripción** y **Editar** en Suscripciones: quién te cobra, valor y moneda, cada cuánto
  (también "cada N meses"), próximo cobro, fin de la prueba gratis, si la pagas con una cuenta o una
  tarjeta, y cuántos días antes avisarte. ⌘Z deshace cualquier cambio.
- Las pruebas gratis muestran "Prueba gratis hasta …" y no cuentan en los totales hasta que terminan;
  recibes un aviso antes de que terminen.

## 0.3.14 (2026-11-25)

- **Lo que entra y lo que sale, mes a mes** en la Línea de tiempo: ingresos, gastos y ahorro por mes,
  los próximos tres meses estimados y el saldo de tus cuentas al final de cada mes.
- "Ya recibiste" y "Ya llegó" en Ingresos ahora coinciden; nada se cuenta dos veces.
- **Busca alternativas más económicas** en Suscripciones y en el asistente (busca solo con nombres de
  productos y categorías, nunca con números de cuenta).

## 0.3.13 (2026-11-25)

- **Mis ingresos**: tus ingresos fijos y los que esperas (seguro / probable / posible), lo esperado
  contra lo recibido este mes, con **Ya llegó** y **No va a llegar**, y un aviso cuando un pago se
  atrasa.
- Lo que puedes gastar y el pronóstico usan tus ingresos. El Calendario muestra los ingresos por llegar.

## 0.3.12 (2026-11-25)

- Expense aparece en el Calendario de **Otherwise Hub**: renovaciones, pagos de tarjeta y cuotas de
  crédito. Privado por defecto: sin valores, y las tarjetas y cuentas solo con sus últimos 4 dígitos.

## 0.3.11 (2026-11-24)

- **"Voy a pagar: Total / Mínimo / Otro monto"** en cada tarjeta de crédito, usado por el Calendario,
  lo que puedes gastar y los avisos.
- Los pagos ya no aparecen dos veces; "No mostrar más" oculta un cobro detectado.
- Saldos refinanciados de tarjetas, "Ajuste a tu favor", saldo real y cuotas en mora en Mis créditos.

## 0.3.10 (2026-11-24)

- **Línea de tiempo** (⌘6): cómo se movió tu plata día a día, con filtros, y **Lo que viene** en los
  próximos 60 días, con un aviso si una cuenta quedaría por debajo de cero.

## 0.3.8 (2026-11-24)

- **Revisa un recibo antes de guardarlo**: el documento al lado de lo que se leyó, con zoom, y corrige
  comercio, fecha, valor, moneda y categoría ahí mismo. ↑/↓ y Enter para ir rápido.

## 0.3.7 y anteriores (2026-11-23 y 2026-11-24)

- Recibos y movimientos rápidos con miles de registros; muchas menos peticiones del llavero.
- Guardar vuelve a funcionar cuando OneDrive sincroniza el libro abierto.
- Nuevo icono; nuevos diseños de Calendario, Ajustes (con apariencia clara, oscura o la del sistema),
  Recibos, Cuentas y extractos, Pagos pendientes, Mi presupuesto, En qué se me va y Patrimonio.
- Ollama en el asistente; nombres de comercios más limpios.
- Hogar, Simular un crédito con cronograma, Mis tarjetas y Mis créditos.
- 0.1.0: la primera versión: Inicio, Recibos, Cuentas, Lo que debo, Suscripciones, Mi presupuesto,
  Pagos pendientes, Patrimonio, Calendario, En qué se me va, Ajustes y el Asistente (⌘J).
