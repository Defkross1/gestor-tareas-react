Informe Técnico: Gestor Básico de Tareas en React 🐾

Institución: INACAP

Asignatura: Programación Front-End

Proyecto: Gestor Básico de Tareas en React (SPA)

Estudiante: Antolin Molina Sanhueza



1. Explicación de los Componentes del Proyecto

La aplicación se diseñó utilizando una arquitectura modular basada en componentes reutilizables en React, distribuyendo las responsabilidades de la siguiente manera:

App.jsx (El Cerebro del Sistema): Actúa como el componente principal (contenedor de estado). Es el encargado de centralizar la lista de tareas (tasks), controlar los flujos de agregar, cambiar estados y eliminar registros, además de coordinar la persistencia local.

TaskForm.jsx (Formulario de Ingreso): Maneja la entrada de datos del usuario de forma segura. Controla su propio estado local (taskText) para capturar el texto ingresado y procesar las reglas de validación en el envío (handleSubmit) antes de despachar el evento hacia el componente superior.

TaskList.jsx (Renderizador de Listados): Es un componente de presentación intermedio. Valida si existen elementos dentro de la lista de tareas; de estar vacía, retorna un contenedor informativo de advertencia. Si contiene elementos, realiza un mapa (map) de los objetos para instanciar a TaskItem de forma iterativa.

TaskItem.jsx (Ficha de la Tarea): Representa cada tarea individual dentro de la lista. Aplica estilos condicionales basados en el estado de la tarea (tachado de texto si está completada) y expone de forma directa los controladores de eventos para los botones "Completar/Pendiente" y "Eliminar".

AdviceBox.jsx (Consumo de API): Un contenedor aislado encargado exclusivamente de consultar consejos aleatorios mediante un servicio asíncrono para mejorar la experiencia e interacción del usuario en la interfaz.

2. Implementación y Uso de Local Storage

Para que las tareas permanezcan guardadas incluso después de recargar el navegador, se implementaron dos efectos (useEffect) en el componente App.jsx:

Efecto de Carga Inicial (Lectura): Al montarse la aplicación en el navegador (arreglo de dependencias vacío []), lee la clave 'tasks' guardada en el Local Storage. Si el registro existe, se procesa mediante el método JSON.parse() para convertir la cadena de texto plano a formato de objeto/arreglo de JavaScript, poblando de inmediato el estado inicial del sistema:

------------------------------------------------------------------
useEffect(() => {
  const savedTasks = localStorage.getItem('tasks');
  if (savedTasks) {
    setTasks(JSON.parse(savedTasks));
  }
}, []);
------------------------------------------------------------------

Efecto de Sincronización (Escritura): Cada vez que el estado de las tareas (tasks) sufre alguna modificación (se agrega, completa o elimina un registro), el segundo efecto se activa automáticamente para serializar el arreglo mediante JSON.stringify() y actualizar la persistencia en el navegador:

------------------------------------------------------------------
useEffect(() => {
  localStorage.setItem('tasks', JSON.stringify(tasks));
}, [tasks]);
------------------------------------------------------------------

3. Consumo de la API con Async y Await

El componente AdviceBox.jsx realiza consultas externas utilizando el método nativo del navegador fetch combinado con control asíncrono. La consulta se aisló dentro de un bloque estructurado try-catch-finally para evitar la caída de la aplicación si el servidor remoto de la API no responde:

------------------------------------------------------------------
const getAdvice = async () => {
  try {
    setLoading(true);
    setError('');
    const response = await fetch('https://api.adviceslip.com/advice');
    
    if (!response.ok) {
      throw new Error('Error al obtener el consejo.');
    }
    
    const data = await response.json();
    setAdvice(data.slip.advice); // Guardamos el texto del consejo procesado
  } catch (error) {
    setError('No se pudo cargar el consejo desde la API.');
  } finally {
    setLoading(false); // Apagamos el estado de carga
  }
};
------------------------------------------------------------------

4. Buenas Prácticas de Desarrollo Seguro Aplicadas

Sanitización e Inyecciones: Se utiliza el método trim() antes de procesar el texto ingresado en el formulario, eliminando espacios en blanco innecesarios en los extremos. No se utiliza dangerouslySetInnerHTML en ningún componente, previniendo ataques de Cross-Site Scripting (XSS).

Validaciones Robustas: El formulario cuenta con un doble filtro en el cliente: bloquea el ingreso de tareas vacías y exige que la descripción tenga al menos 3 caracteres.

Control del Estado: Los cambios se manejan de manera inmutable haciendo uso de desestructuración ([...tasks]) y filtros de arreglos nativos (filter/map), asegurando que React identifique de forma óptima los re-renders necesarios.

Gestión Segura en Local Storage: No se almacena información sensible ni credenciales de acceso dentro del almacenamiento del navegador, reduciendo el impacto ante posibles inspecciones maliciosas.

5. Evidencia de Uso de Herramientas de IA y Calidad

Soporte de Inteligencia Artificial: Se utilizó la inteligencia artificial para auditar y corregir errores de conversión del documento de estudio (PDF), logrando reparar llaves perdidas y resolver inconsistencias sintácticas en los manejadores de eventos dinámicos.

SonarQube Readiness: Se incorporó el archivo de configuración en la raíz del proyecto para habilitar un escaneo automático de la calidad del código, asegurando la exclusión correcta de la carpeta pesada de node_modules y la de producción en el análisis estático.


