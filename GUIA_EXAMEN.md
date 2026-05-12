# Guía de Resolución Paso a Paso: Examen DeliverUS (Schedules)

Esta guía detalla el proceso mental y los pasos técnicos necesarios para enfrentarte a un examen de React Native (DeliverUS) basado en el enunciado del **Modelo B - Horarios de Productos**. 

El objetivo es que, leyendo el enunciado, sepas exactamente qué archivos tocar, qué conceptos aplicar y en qué orden hacerlo **sin conocer la solución de antemano**.

---

## Estrategia General para el Examen

1. **Lee detenidamente el Modelo Conceptual y la API**: Entender cómo se relacionan las entidades (Restaurantes -> Horarios -> Productos) es vital. La API te dice qué datos vas a recibir y qué datos debes enviar.
2. **Revisa las Pruebas de Aceptación (RFs)**: Son tu checklist. Si cumples lo que dice ahí, el ejercicio está bien.
3. **Identifica las Pantallas (Screens)**: El enunciado te dice explícitamente en qué ficheros trabajar. Ábrelos en tu IDE.
4. **No reinventes la rueda**: Copia patrones de código que ya existen en el proyecto (ej. cómo se hace un GET en otra pantalla, cómo se usa Formik en `CreateRestaurantScreen`, etc.).

---

## Ejercicio 1: Listado de productos con horarios (1,5 puntos)

**Objetivo (RF.01):** Mostrar en `RestaurantDetailScreen.js` el horario asignado a cada producto o "Not Scheduled" si no lo tiene.

### ¿Cómo lo planteo?
1. **Identificar la ubicación:** Abro `RestaurantDetailScreen.js`. Busco dónde se están renderizando los productos. Seguramente haya un `FlatList` que renderiza un componente para cada producto (puede ser una card o un ítem de lista).
2. **Analizar los datos:** Según el enunciado, la llamada a `GET /restaurants/:restaurantId` devuelve un objeto de restaurante que contiene un array `products`, y cada producto puede tener dentro un objeto `schedule`.
3. **Modificar la UI:** 
   - Localizo la función que renderiza cada producto (a menudo llamada `renderProduct` o similar).
   - Necesito extraer el horario: `item.schedule`.
   - Añado lógica condicional: 
     - ¿Existe `item.schedule`? Pinto un texto con `item.schedule.startTime` y `item.schedule.endTime`.
     - ¿No existe? Pinto el texto "Not Scheduled".
   - Añado el icono requerido: El enunciado me dice que use `<MaterialCommunityIcon name="timetable" ... />`.
4. **Validar:** Reviso la "Figura 1" para ver dónde colocar este texto e icono (normalmente debajo del nombre o descripción del producto) y ajusto los estilos básicos.

---

## Ejercicio 2: Gestión de horarios (2,5 puntos)

**Objetivo (RF.02):** Mostrar la lista de horarios en `RestaurantSchedulesScreen.js` con el número de productos asociados, y botones de edición y borrado.

### ¿Cómo lo planteo?
1. **Identificar la ubicación:** Abro `RestaurantSchedulesScreen.js`. Esta pantalla probablemente esté a medio hacer o haya que construir su lista.
2. **Obtener los datos (Estado y Efectos):**
   - Necesito un estado para guardar los horarios: `const [schedules, setSchedules] = useState([])`.
   - Necesito llamar a la API cuando la pantalla se cargue. El enunciado me dice que use `getRestaurantSchedules(id)` desde `RestaurantEndpoints.js`.
   - Uso `useEffect` (o `useFocusEffect` si necesito que se refresque al volver) para hacer el `fetch` de los horarios y guardarlos en el estado.
3. **Renderizar la Lista:**
   - Uso un componente `<FlatList>` pasándole `data={schedules}`.
   - Defino mi `renderItem`. Para cada `schedule`, debo mostrar:
     - `startTime` y `endTime`.
     - Número de productos: Analizando el JSON del enunciado, veo que cada horario trae un array `products`. Por tanto, el número es `item.products.length`.
4. **Añadir Botones:** 
   - Añado dos botones (o Pressables/Icons): uno para "Editar" y otro para "Eliminar". (La lógica del borrado la haré en el Ejercicio 3).

---

## Ejercicio 3: Borrado de horarios (1 punto)

**Objetivo (RF.03):** Implementar el borrado desde la pantalla anterior pidiendo confirmación.

### ¿Cómo lo planteo?
1. **Estado para el Modal:** Para mostrar un modal de confirmación, necesito saber a qué horario le he dado a borrar.
   - Creo un estado: `const [scheduleToBeDeleted, setScheduleToBeDeleted] = useState(null)`.
2. **Acción del botón eliminar:** Al pulsar el botón de eliminar de la lista (del Ejercicio 2), hago `setScheduleToBeDeleted(item)`. Esto hará que el modal se muestre.
3. **Preparar el Modal:** Importo y uso el componente `<DeleteModal>` que ya existe en el proyecto. Le paso como props si es visible (ej. `scheduleToBeDeleted !== null`), y las funciones para cancelar y confirmar.
4. **Llamada a la API:**
   - En la función de confirmación, llamo a `removeSchedule(restaurantId, scheduleToBeDeleted.id)`.
   - Si tiene éxito, el RF.03 dice: "se navega a `RestaurantDetailScreen.js` con el listado de productos actualizado".
   - Uso la navegación para ir atrás: `navigation.navigate('RestaurantDetailScreen', { dirty: true })` (asegurándome de que esto fuerce el refresco en la pantalla de destino, algo común en DeliverUS).

---

## Ejercicio 4: Edición de horario (2,5 puntos)

**Objetivo (RF.05):** Formulario para editar un horario existente precargando datos.

### ¿Cómo lo planteo?
1. **Navegación:** Asegurarme de que el botón de "Editar" del Ejercicio 2 navegue a `EditScheduleScreen`, pasándole el `id` del horario como parámetro por ruta (`route.params`).
2. **Revisar el formulario:** Abro `EditScheduleScreen.js`. Seguramente use `Formik` igual que el de creación.
3. **Precargar datos:**
   - Necesito los datos del horario a editar. Puedo pasarlos por la navegación desde la lista, o bien hacer un GET si existe el endpoint (el enunciado no lo menciona explícitamente, así que si los paso por parámetros de navegación, mejor).
   - Configuro los `initialValues` de `Formik` con estos datos (`startTime` y `endTime`).
4. **Acción de guardado:**
   - En el `onSubmit` de Formik, debo invocar a la API.
   - El enunciado me da la función: `updateSchedule(restaurantId, scheduleId, data)`.
   - Una vez la promesa de `updateSchedule` acabe bien, navego de vuelta: `navigation.navigate('RestaurantDetailScreen')` (tal como pide el RF.05).

---

## Ejercicio 5: Asignar o desasignar horario a producto (2,5 puntos)

**Objetivo (RF.06):** Añadir un desplegable al editar un producto para elegir su horario.

### ¿Cómo lo planteo?
1. **Identificar la ubicación:** Abro `EditProductScreen.js`. Esta pantalla ya existe y tiene un formulario Formik.
2. **Obtener opciones para el desplegable:**
   - Para que el usuario elija un horario, primero tengo que saber qué horarios tiene el restaurante.
   - En el `useEffect` de carga de esta pantalla, añado una llamada a `getRestaurantSchedules(restaurantId)` y guardo el resultado en un estado (ej. `const [schedules, setSchedules] = useState([])`).
3. **Adaptar los datos para DropDownPicker:**
   - Los desplegables suelen esperar un array de objetos con `{ label: '...', value: '...' }`.
   - Creo un array mapeando los `schedules`: `label` será "startTime - endTime" y `value` será `schedule.id`.
   - **IMPORTANTE:** El RF pide poder "desasignar". Añado un elemento extra a mis opciones: `{ label: 'Not scheduled', value: null }`.
4. **Modificar el Formulario (Formik):**
   - Añado el campo `scheduleId` a los `initialValues` tomando el valor actual del producto (`product.scheduleId` o `product.schedule?.id`).
   - Inserto el componente visual del desplegable (`DropDownPicker` o equivalente usado en el proyecto) en la interfaz, enlazado a Formik usando `setFieldValue('scheduleId', value)`.
5. **Comprobar la petición (API):**
   - Asegurarme de que cuando el formulario hace "submit", el objeto de valores incluye `scheduleId` (la función que llama al PUT `updateProduct` suele enviar todos los valores de Formik automáticamente).

---

## Consejos Finales para el Examen
- **Mira los imports:** Si necesitas un icono, búscalo. Si necesitas Formik, copia de otra pantalla.
- **`console.log` es tu amigo:** Úsalo en los `.then()` de las llamadas a API para ver qué estructura exacta te está devolviendo el Backend.
- **Validaciones Formik:** Si copias un formulario, fíjate en el bloque `validationSchema` de Yup para que las reglas coincidan con lo que pide el enunciado.
- **Navegación:** Muchos errores en el examen ocurren por navegar mal o no forzar el repintado (usando `dirty: true` u otros mecanismos de tu versión de DeliverUS). Asegúrate de leer bien a qué pantalla debes redirigir al acabar una acción.
