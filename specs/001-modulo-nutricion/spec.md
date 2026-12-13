# Especificación del módulo de nutrición

**Rama de la funcionalidad** — `001-modulo-nutricion`

**Fecha de creación** — 13 de diciembre de 2026

**Estado** — Borrador validado para planificación

**Referencia** — [Propuesta de NutriFit](../../docs/propuesta.md#funcionalidad-1--nutrición)

El módulo de nutrición permite consultar e interpretar los valores nutricionales de alimentos y productos alimenticios y llevar un registro personal del consumo diario. El alcance comprende el catálogo público, las explicaciones educativas, las cuentas y el diario privado de alimentación, así como el envío y la revisión de propuestas de catálogo. Los visitantes pueden consultar el catálogo y las explicaciones. Las personas con sesión iniciada pueden gestionar su propio diario y enviar propuestas. El rol de administrador habilita la revisión de propuestas y la autorización de publicaciones del catálogo. El entrenamiento deportivo, las rutinas y las recomendaciones dietéticas personalizadas quedan fuera de esta funcionalidad.

## Aclaraciones

### Sesión del 13 de diciembre de 2026

- **Pregunta** — ¿Qué debe pasar con los consumos ya guardados cuando cambian los valores nutricionales de un alimento del catálogo? **Respuesta** — Cada consumo conserva los valores de referencia aplicados al registrarlo. Los nuevos registros usan los valores vigentes en el momento del alta.

- **Pregunta** — ¿Qué fechas debe poder elegir una persona al registrar un consumo o corregir su fecha? **Respuesta** — Puede elegir hoy o cualquier fecha anterior. Las fechas futuras se rechazan.

- **Pregunta** — ¿Cómo deben redondearse los aportes por consumo y los totales diarios que se muestran en el diario? **Respuesta** — Se muestran hasta dos decimales. Se suman los aportes sin redondeo previo y se redondea al mostrar cada aporte o total, con los empates hacia arriba.

## Escenarios de usuario y pruebas

### Historia 1 — Consultar y ampliar el catálogo de alimentos (prioridad P1)

Como persona usuaria, quiero encontrar alimentos y productos alimenticios por su nombre y consultar sus valores nutricionales para saber qué aporta la cantidad indicada en la ficha.

**Motivo de la prioridad.** El catálogo permite conocer los valores de referencia de cada alimento y seleccionar qué registrar. Las contribuciones amplían el catálogo y la revisión comprueba sus datos antes de publicarlos.

Como persona con sesión iniciada, quiero proponer un alimento que falta en el catálogo, con datos nutricionales verificables y, si los conozco, lugares donde comprarlo.

Como administrador, quiero revisar y resolver cada propuesta desde un panel para incorporar al catálogo las fichas que cumplan los requisitos de publicación.

**Prueba independiente.** Buscar y abrir fichas del catálogo inicial sin iniciar sesión. Con una cuenta de usuario, enviar una propuesta. Con una cuenta de administrador, revisar esa propuesta y otras de prueba y comprobar cuáles llegan al catálogo público.

**Criterios de aceptación**

1. **Dado** un catálogo con «Avena» y «Copos de avena integral», **cuando** la persona busca «AVENA», **entonces** aparecen ambas entradas identificadas por su nombre y puede abrir cada ficha. (RF-001)
2. **Dado** un alimento con 200 kcal, 10 g de proteínas, 20 g de carbohidratos y 8 g de grasas por 100 g, **cuando** se abre su ficha, **entonces** se muestran esos cuatro valores, sus unidades y la referencia de 100 g. (RF-002)
3. **Dado** un término sin coincidencias, **cuando** se realiza la búsqueda, **entonces** se informa de que no hay resultados y se puede buscar otro término. (RF-001)
4. **Dada** cualquier entrada publicada, **cuando** se revisa el origen de sus valores, **entonces** pueden localizarse la referencia, la entidad responsable y la fecha de consulta o versión, y comprobarse que respaldan los valores y sus unidades. (RF-003)
5. **Dada** una entrada a la que le falta uno de los cuatro valores, una cantidad de referencia positiva o una fuente contrastable, **cuando** se busca el alimento por su nombre, **entonces** esa entrada no aparece entre las fichas publicadas. (RF-003)

6. **Dado** el conjunto inicial de alimentos y productos aportado por el equipo de desarrollo y autorizado para su publicación por un administrador, **cuando** una persona consulta el catálogo en su lanzamiento sin iniciar sesión, **entonces** puede encontrar y abrir las fichas de ambos tipos y consultar sus explicaciones. (RF-001, RF-012, RF-016)
7. **Dada** una persona con sesión iniciada, **cuando** envía una propuesta con datos completos y omite las tiendas, **entonces** recibe confirmación de que está pendiente y el alimento sigue sin aparecer en las búsquedas ni está disponible para registrar consumos. (RF-017, RF-018)
8. **Dada** una persona con sesión iniciada, **cuando** intenta enviar una propuesta con un nombre vacío, un aporte negativo, una cantidad de referencia igual a cero, una unidad incompatible o una referencia incompleta, **entonces** se indican los campos que debe corregir y la propuesta no se envía. Sin sesión iniciada, tampoco puede enviarla. (RF-017)
9. **Dadas** dos propuestas pendientes completas, una sin tiendas y otra con una tienda física de Madrid, **cuando** un administrador abre ambas desde el panel, **entonces** puede revisar individualmente los datos nutricionales, la referencia, las fuentes y las tiendas indicadas. Si acepta la primera y rechaza la segunda, solo se publica la primera, sin apartado de tiendas, y cada propuesta queda en su estado final. (RF-018, RF-019, RF-020)
10. **Dada** una propuesta válida con una tienda física identificada por su nombre y municipio, **cuando** un administrador la acepta, **entonces** se publica una única ficha consultable sin sesión, con sus datos nutricionales y esa tienda como lugar orientativo de compra. (RF-002, RF-017, RF-020)
11. **Dada** una propuesta pendiente, **cuando** una persona sin rol de administrador intenta acceder al panel o resolverla, **entonces** se deniega el acceso o la acción y la propuesta permanece pendiente. (RF-019, RF-020)
12. **Dada** una propuesta cuya fuente no respalda los valores o que describe un producto ya publicado, **cuando** un administrador intenta aceptarla, **entonces** la incorporación queda impedida y la propuesta puede rechazarse. Dos productos diferentes con el mismo nombre pueden publicarse si las fuentes permiten distinguirlos. (RF-003, RF-020)
13. **Dada** una propuesta que dos administradores están revisando, **cuando** uno la resuelve antes de que el otro guarde su decisión, **entonces** la primera decisión prevalece, el segundo recibe el estado definitivo y se publica como máximo una ficha. (RF-020)

### Historia 2 — Registrar alimentos y ver el total diario (prioridad P1)

Como persona usuaria, quiero indicar cuánto he consumido de cada alimento para conocer los valores correspondientes a cada consumo y el total del día.

**Motivo de la prioridad.** El cálculo por cantidad y la suma diaria permiten llevar el seguimiento del consumo.

**Prueba independiente.** Registrar dos consumos con fichas de valores conocidos y comparar sus aportes y el total con los cálculos esperados.

**Criterios de aceptación**

1. **Dado** un alimento con 200 kcal, 10 g de proteínas, 20 g de carbohidratos y 8 g de grasas por 100 g y un día sin registros, **cuando** se registran 150 g, **entonces** el consumo aparece en la fecha local en curso con 300 kcal, 15 g de proteínas, 30 g de carbohidratos y 12 g de grasas, y el total del día coincide con esos valores. (RF-004, RF-005, RF-006)
2. **Dado** el registro anterior y otro alimento con 80 kcal, 4 g de proteínas, 12 g de carbohidratos y 2 g de grasas por 100 g, **cuando** se guardan 100 g del segundo alimento el mismo día, **entonces** ambos consumos aparecen por separado y el total del día es de 380 kcal, 19 g de proteínas, 42 g de carbohidratos y 14 g de grasas. (RF-004, RF-006)
3. **Dada** una ficha de bebida que indica 40 kcal, 0 g de proteínas, 10 g de carbohidratos y 0 g de grasas por 100 ml, **cuando** se registran 125,5 ml, **entonces** se muestran 50,2 kcal, 0 g de proteínas, 12,55 g de carbohidratos y 0 g de grasas para ese consumo. (RF-004, RF-005)
4. **Dada** una cantidad vacía, no numérica, cero o negativa, o una unidad distinta de la indicada para el alimento, **cuando** se intenta guardar un consumo, **entonces** se indica qué dato debe corregirse y los registros y totales previos se conservan. (RF-007)
5. **Dado** un registro previo del mismo alimento en el día, **cuando** se guarda otro consumo de ese alimento, **entonces** se muestran dos registros que pueden gestionarse por separado y ambos aportes se suman al total. (RF-004, RF-006)

6. **Dado** un consumo de ayer que todavía no se ha registrado, **cuando** la persona selecciona la fecha de ayer y guarda una cantidad válida, **entonces** el consumo y su aporte aparecen en el día elegido y el total de hoy se conserva. Si intenta guardar con una fecha futura, se indica el error y los totales se conservan. (RF-004, RF-006, RF-007)

7. **Dado** un alimento con 0,5 kcal y 0,4 g de proteínas por 100 g, **cuando** se registran dos consumos de 1 g el mismo día, **entonces** cada registro muestra 0,01 kcal y 0 g de proteínas, y el total muestra 0,01 kcal y 0,01 g de proteínas. La misma regla se aplica a carbohidratos y grasas. (RF-005, RF-006)

### Historia 3 — Acceder a la cuenta y gestionar el historial privado (prioridad P2)

Como persona usuaria, quiero crear una cuenta, iniciar y cerrar sesión y consultar, corregir o eliminar mis registros por fecha para llevar un diario privado que refleje lo que consumí.

**Motivo de la prioridad.** El historial permite retomar el seguimiento y mantener correctos los totales de los días ya registrados.

**Prueba independiente.** Crear una cuenta e iniciar sesión. Con registros preparados para dos fechas, consultar y corregir el día anterior. Cerrar sesión y comprobar que el diario solo vuelve a estar accesible al iniciar sesión con la cuenta titular.

**Criterios de aceptación**

1. **Dados** registros guardados en dos fechas distintas, **cuando** la persona vuelve a NutriFit en un día posterior y selecciona una de esas fechas, **entonces** ve los alimentos, cantidades, unidades, aportes y total correspondientes a sus registros de esa fecha. (RF-008, RF-009)
2. **Dados** los dos consumos del ejemplo de la historia 2 en una fecha anterior, **cuando** se cambia de 150 g a 50 g la cantidad del primer registro, **entonces** su aporte es de 100 kcal, 5 g de proteínas, 10 g de carbohidratos y 4 g de grasas, y el total de la fecha pasa a 180 kcal, 9 g de proteínas, 22 g de carbohidratos y 6 g de grasas. Los registros y totales de otras fechas se conservan. (RF-005, RF-006, RF-010)
3. **Dado** un registro guardado, **cuando** se sustituye su alimento por otro del catálogo y se guarda una cantidad válida para ese alimento, **entonces** el registro muestra el alimento nuevo y el total de la fecha incorpora el aporte nuevo en lugar del anterior. Si la cantidad es inválida, se indica el error y se conservan el registro y total previos. (RF-005, RF-006, RF-007, RF-010)
4. **Dados** dos registros en una fecha, **cuando** se elimina uno, **entonces** el registro eliminado deja de aparecer y el total coincide con el aporte del registro restante. Al eliminar el último, el día se muestra sin registros y con los cuatro totales en cero. (RF-006, RF-011)
5. **Dados** dos usuarios con consumos registrados el mismo día, **cuando** uno consulta su historial, **entonces** solo ve sus registros y sus totales. Sus intentos de modificar o eliminar registros del otro usuario se rechazan. (RF-009)
6. **Dado** un registro modificado y otro eliminado, **cuando** la persona vuelve a consultar esa fecha en una visita posterior, **entonces** la modificación y la eliminación se reflejan en la lista y el total. (RF-006, RF-009, RF-010, RF-011)

7. **Dada** una persona sin cuenta, **cuando** se registra con una dirección de correo válida y disponible y una contraseña, **entonces** obtiene una cuenta con rol de usuario, puede iniciar sesión y acceder a su diario. Se rechazan el registro con un correo ya usado, incluso si solo cambia el uso de mayúsculas, y el inicio de sesión con una contraseña incorrecta. (RF-013, RF-014)
8. **Dada** una sesión iniciada, **cuando** la persona cierra sesión y vuelve al diario, **entonces** no puede ver sus registros ni operar sobre ellos hasta iniciar sesión. El cierre tampoco permite seguir enviando propuestas ni, si la persona era administradora, seguir accediendo al panel. (RF-009, RF-015, RF-017, RF-019)
9. **Dado** un consumo guardado con una referencia de 200 kcal por 100 g y una posterior actualización del alimento a 240 kcal por 100 g, **cuando** la persona consulta el consumo de 50 g guardado y registra otro consumo de 50 g del mismo alimento, **entonces** el primero sigue mostrando 100 kcal y el segundo muestra 120 kcal. Si corrige la cantidad del primero a 100 g, ese registro muestra 200 kcal. La regla se aplica también a los tres macronutrientes. (RF-005, RF-006, RF-010, RF-021)
10. **Dado** un registro con fecha incorrecta, **cuando** la persona cambia solo su fecha a otra fecha válida, **entonces** el registro aparece una sola vez, en la fecha corregida, con el mismo aporte. Los totales de ambas fechas se actualizan. Si intenta moverlo a una fecha futura, se indica el error y se conservan el registro y ambos totales. (RF-006, RF-007, RF-010, RF-021)
11. **Dado** un administrador con sesión iniciada, **cuando** intenta consultar, crear, editar o eliminar registros en el diario de otra cuenta, **entonces** se deniega la acción y el diario ajeno se conserva. (RF-009)

### Historia 4 — Entender los valores nutricionales (prioridad P2)

Como persona usuaria, quiero consultar explicaciones en lenguaje sencillo para interpretar las kilocalorías y los macronutrientes que aparecen en una ficha.

**Motivo de la prioridad.** Las explicaciones ayudan a entender qué mide cada cifra, en qué se diferencian y por qué importan en la alimentación.

**Prueba independiente.** Abrir una ficha y consultar desde ella las explicaciones de los cuatro valores.

**Criterios de aceptación**

1. **Dada** una ficha de alimento, **cuando** la persona consulta las explicaciones nutricionales, **entonces** puede encontrar una explicación para cada uno de los cuatro valores que indica qué representa, su unidad y su importancia en la alimentación. (RF-012)
2. **Dadas** las explicaciones, **cuando** se revisa cómo comparan los cuatro valores, **entonces** distinguen las kilocalorías como medida de energía y los gramos como medida de la cantidad de cada macronutriente, y describen al menos una función o aporte de las proteínas, los carbohidratos y las grasas. (RF-012)

### Casos límite

- Una búsqueda sin coincidencias permite volver a intentarlo con otro término.
- Una cantidad decimal positiva es válida. Una cantidad ausente, no numérica, cero o negativa, o una unidad distinta de la indicada para el alimento, impide guardar el alta o la edición.
- Una fecha futura o inexistente impide guardar el alta o la edición. Al iniciar un alta se propone la fecha local en curso.
- Dos consumos del mismo alimento en una fecha se cuentan por separado.
- Una fecha sin registros se muestra con los cuatro totales en cero. Los totales pueden diferir de la suma de las cifras mostradas por consumo, porque el redondeo se aplica después de sumar.
- Una ficha incompleta queda fuera del catálogo publicado. Un valor de cero respaldado por la fuente es un dato válido.
- Si dos administradores intentan resolver la misma propuesta, solo se aplica la primera decisión confirmada.
- La revisión de duplicados distingue entre propuestas sobre el mismo alimento y productos distintos con nombres iguales.
- Las tiendas físicas son orientativas. La ficha admite alimentos sin tiendas y lugares fuera de Madrid y de España.
- Una modificación en la cantidad o unidad de referencia del catálogo se trata igual que un cambio en los valores nutricionales. Los consumos anteriores conservan la referencia con la que se calcularon.

## Requisitos

### Requisitos funcionales

- **RF-001** — El sistema debe permitir buscar sin iniciar sesión alimentos genéricos y productos alimenticios publicados por coincidencia total o parcial en el nombre, sin distinguir mayúsculas de minúsculas, abrir cualquiera de las fichas encontradas e informar cuando no hay coincidencias.
- **RF-002** — Cada ficha publicada debe mostrar el nombre del alimento, la cantidad y unidad de referencia, el valor energético en kilocalorías y las cantidades de proteínas, carbohidratos y grasas en gramos. Si la ficha incluye tiendas físicas, debe mostrar su nombre y municipio como lugares orientativos de compra.
- **RF-003** — Cada entrada del catálogo publicado debe permitir identificar la fuente que respalda sus valores y unidades mediante una URL o referencia bibliográfica, la entidad responsable y la fecha de consulta o versión. La publicación requiere un nombre, los cuatro valores nutricionales no negativos, una cantidad de referencia positiva y una fuente contrastable.
- **RF-004** — Una persona con sesión iniciada debe poder guardar un consumo individual indicando un alimento del catálogo, la cantidad en la unidad de la ficha y la fecha del consumo. La fecha local en curso se propone por defecto. Se permite elegir cualquier fecha anterior y registrar varias veces el mismo alimento.
- **RF-005** — El sistema debe calcular y mostrar, para cada registro, las kilocalorías y los gramos de proteínas, carbohidratos y grasas. Para cada valor, el aporte es el valor de referencia multiplicado por la cantidad consumida y dividido por la cantidad de referencia, expresadas ambas en la misma unidad. Cada aporte se muestra con un máximo de dos decimales. Se redondea al valor más cercano y, cuando el resultado queda exactamente a mitad entre dos valores, se elige el mayor.
- **RF-006** — El sistema debe sumar, por separado, los cuatro aportes sin redondeo previo de los registros propios de la fecha seleccionada. Cada total se muestra con la regla de redondeo de RF-005 y se actualiza al guardar, modificar o eliminar un registro. Si no quedan registros, los cuatro totales deben ser cero.
- **RF-007** — El sistema debe aceptar cantidades numéricas positivas, incluidas las decimales, en la unidad de referencia aplicable al registro según RF-021. En altas y ediciones debe rechazar las fechas inexistentes o posteriores a la fecha local en curso y las cantidades inválidas. Debe indicar el motivo y conservar los registros y los totales previos.
- **RF-008** — La persona usuaria debe poder consultar por fecha los alimentos, cantidades, unidades, aportes individuales y totales de sus registros.
- **RF-009** — El sistema debe conservar los registros guardados y las correcciones para su consulta en días posteriores. Solo la cuenta titular con sesión iniciada debe poder crear, consultar, modificar o eliminar sus registros. El rol de administrador concede acceso a las propuestas y al panel de moderación. Los diarios ajenos son privados para todos los roles.
- **RF-010** — La persona usuaria debe poder corregir el alimento, la cantidad o la fecha de un registro propio. Al cambiar únicamente la fecha debe conservarse el aporte, y deben actualizarse los totales de las fechas de origen y destino. En un alta con fecha anterior se aplica la referencia vigente al guardar, con independencia de la fecha del consumo.
- **RF-011** — La persona usuaria debe poder eliminar un registro propio del día en curso o de un día anterior. Una vez eliminado, ese registro deja de aparecer en el historial y de contribuir al total de su fecha.
- **RF-012** — Desde una ficha, la persona usuaria debe poder acceder a explicaciones en español sobre qué representan las kilocalorías, las proteínas, los carbohidratos y las grasas, sus unidades, sus diferencias y su importancia en la alimentación.

- **RF-013** — Una persona debe poder registrar una cuenta de usuario con una dirección de correo válida, única sin distinguir mayúsculas de minúsculas, y una contraseña. El registro público asigna siempre el rol de usuario.
- **RF-014** — Una persona registrada debe poder iniciar sesión con el correo y la contraseña de su cuenta. Si los datos no corresponden a una cuenta válida, se deniega el inicio de sesión.
- **RF-015** — Una persona con sesión iniciada debe poder cerrarla. Tras cerrarla, el diario, el envío de propuestas y el panel de moderación requieren iniciar sesión de nuevo con una cuenta autorizada.
- **RF-016** — El catálogo público debe disponer desde el lanzamiento de un conjunto inicial de alimentos genéricos y productos alimenticios proporcionados por el equipo de desarrollo. Un administrador debe autorizar su publicación con los mismos requisitos de calidad y trazabilidad que se aplican al resto de fichas.
- **RF-017** — Una persona con sesión iniciada debe poder enviar mediante un formulario una propuesta de alimento o producto con nombre, los cuatro valores nutricionales no negativos, cantidad de referencia positiva, unidad y las fuentes de RF-003. Puede añadir tiendas físicas indicando al menos su nombre y municipio, con España y Madrid como ámbito preferente. Ante datos inválidos se indican los campos afectados y el formulario queda disponible para corregirlos.
- **RF-018** — Una propuesta válida queda pendiente de revisión al enviarse y el sistema confirma el envío a su autor. Solo las fichas publicadas pueden encontrarse en el catálogo o seleccionarse para registrar consumos.
- **RF-019** — Solo una persona con sesión iniciada y rol de administrador debe poder acceder al panel de moderación, consultar la lista y el estado de las propuestas y revisar individualmente los datos completos de cada una.
- **RF-020** — Solo un administrador puede aceptar o rechazar individualmente una propuesta pendiente. Para aceptarla, debe verificar la fuente y comprobar que se trata de un alimento o producto nuevo. La aceptación cambia el estado a aceptada y publica una única ficha con los datos aprobados. El rechazo cambia el estado a rechazada y la propuesta queda fuera del catálogo. La primera decisión definitiva prevalece ante intentos simultáneos o repetidos.
- **RF-021** — Las actualizaciones publicadas de los valores o de la cantidad y unidad de referencia del catálogo requieren autorización de un administrador. Cada consumo conserva los datos de referencia que se le aplicaron. Una edición de cantidad usa esa misma referencia. Al sustituir el alimento por otro o guardar un consumo nuevo, se usa la referencia vigente del alimento seleccionado en el momento de guardar. La actualización del catálogo por sí sola no cambia los aportes ni los totales históricos.

### Entidades principales

- **Cuenta** — Identifica por su correo a la persona titular de un diario y a la autora de sus propuestas. Su rol determina el acceso a la moderación.
- **Alimento o producto alimenticio** — Entrada publicada del catálogo con nombre, cantidad y unidad de referencia vigentes, cuatro valores nutricionales, fuentes y tiendas físicas opcionales.
- **Propuesta de catálogo** — Solicitud de una cuenta para incorporar un alimento o producto, con la información de la futura ficha y estado pendiente, aceptada o rechazada. Una propuesta aceptada da lugar a una sola ficha.
- **Tienda física** — Lugar de compra orientativo, identificado por nombre y municipio, que puede estar asociado a una propuesta o ficha publicada.
- **Fuente nutricional** — Referencia localizable, entidad responsable y fecha de consulta o versión que respaldan los valores y las unidades de una o más entradas.
- **Explicación nutricional** — Contenido educativo sobre un valor nutricional, su unidad y su relevancia alimentaria.
- **Registro de consumo** — Consumo individual asociado a una cuenta, una fecha de consumo, un alimento, una cantidad con su unidad, los cuatro valores y la cantidad y unidad de referencia aplicados, y los aportes calculados.
- **Resumen diario** — Los cuatro totales de consumo de una persona para una fecha, obtenidos de los registros de ese día.

## Criterios de éxito

### Resultados medibles

- **CE-001** — El 100 % de las fichas iniciales y de las publicadas a partir de propuestas presenta los cuatro valores con sus unidades y una cantidad de referencia positiva, y cuenta con una fuente contrastable que los respalda.
- **CE-002** — Los cuatro aportes por registro y los cuatro totales coinciden con los resultados esperados en todos los escenarios numéricos de alta, corrección y eliminación, incluidas las cantidades decimales, los empates de redondeo, los casos en que el total difiere de la suma de los aportes mostrados y el día vacío.
- **CE-003** — En una verificación con dos usuarios y dos fechas, cada usuario recupera en una visita posterior el 100 % de sus registros vigentes en la fecha seleccionada y el 0 % de registros ajenos o eliminados. La prueba incluye un alta retrospectiva y un cambio de fecha, con sus aportes asignados una sola vez al día correspondiente.
- **CE-004** — En una prueba con cinco personas, al menos cuatro encuentran un alimento por su nombre, registran la cantidad indicada y localizan el total diario en su primer intento, sin ayuda.
- **CE-005** — En una prueba con cinco personas, al menos cuatro, después de consultar las explicaciones y sin ayuda, identifican las kilocalorías como medida de energía y pueden explicar una función o aporte de al menos uno de los tres macronutrientes.

- **CE-006** — En una prueba con una visita sin sesión, dos cuentas de usuario y una cuenta de administrador, se deniega el 100 % de los intentos de acceder a un diario ajeno o de acceder al diario sin sesión. Solo la cuenta de administrador puede consultar el panel y resolver propuestas.
- **CE-007** — En una prueba con propuestas válidas, rechazadas y pendientes, el catálogo contiene exactamente una ficha por cada propuesta aceptada y ninguna por las pendientes o rechazadas, incluso si se repite una decisión.
- **CE-008** — En una prueba que modifica los cuatro valores de referencia de una ficha, el 100 % de los consumos anteriores conserva los valores aplicados. Cada consumo nuevo usa la referencia vigente.

## Supuestos

- El catálogo inicial incluirá alimentos genéricos y productos alimenticios. La publicación de fichas depende de contar con fuentes contrastables que aporten los datos completos.
- La cantidad de consumo se expresa en la unidad de referencia de la ficha. Se usarán gramos para los sólidos y mililitros para los líquidos.
- NutriFit dispone de al menos una cuenta con rol de administrador para autorizar el catálogo inicial y gestionar las propuestas.
