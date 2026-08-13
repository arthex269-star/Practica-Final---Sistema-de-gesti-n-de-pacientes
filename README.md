# Practica-Final Sistema de gestion de pacientes

-------------------INTEGRANTES-----------------------

Alan Albert Del Rosario Martinez (2025-0370)

Ashley Nicole Salas Antiles 2025-0359

Yineisy Sosa 2023-1011

Esmailin Carrasco 2025-0458

Diego S. Eusebio 2025-0611

---------------FUNCIONALIDAD Del Programa------------

Este proyecto consiste en un sistema desarrollado en C# para la gestión de pacientes en un hospital. Su objetivo principal es facilitar la administración de los expedientes mediante las siguientes funcionalidades:

Registro de pacientes: Permite ingresar nuevos expedientes al sistema.

Listado general: Muestra la totalidad de los pacientes registrados.

Búsqueda individual: Permite localizar pacientes específicos de manera rápida.

Actualización de datos: Modifica la información existente de un paciente.

Eliminación de registros: Remueve pacientes del sistema cuando sea requerido.

-----------Informacion de datos de entrada-----------

El sistema recibe los datos ingresados por el usuario mediante los siguientes controles de Windows Forms:

Cedulla: Texto ingresado en TextBox.

Nombre y Apellido: Texto ingresado en TextBox.

Edad: Número ingresado en TextBox / NumericUpDown.

Sexo: Opción seleccionada en ComboBox.

-----------------Datos que procesa---------------

El programa realiza el procesamiento de la información mediante la clase GestorPacientes ejecutando las siguientes operaciones:  

Validaciones: Comprueba que los campos no estén vacíos y que la edad sea un valor numérico válido.  

Búsquedas: Recorre la lista dinámica para encontrar al paciente por su ID.  

Operaciones CRUD: Agrega nuevos objetos Paciente, modifica sus campos o los elimina de la lista (List<Paciente>).  

Manejo de excepciones y alertas: Captura los casos en los que la búsqueda no es correcta para notificar al usuario mediante un mensaje en pantalla (MessageBox).

-----------------Datos de salida-------------------

El sistema devuelve la información al usuario mediante las siguiente funciones:

Tabla de datos (DataGridView): Muestra la lista completa de pacientes registrados.

Mensajes de confirmación (MessageBox): Avisos en pantalla al registrar, actualizar o eliminar exitosamente un paciente.

Mensajes de alerta y error (MessageBox): Notificaciones cuando un paciente no es encontrado o falla una validación.

-----------------Evidencia visual-----------------

Menu principal:

<img width="587" height="396" alt="image" src="https://github.com/user-attachments/assets/67cb4627-c563-486c-b87d-5ebcdc5d5f01" />

Registro de pacientes:

<img width="499" height="422" alt="image" src="https://github.com/user-attachments/assets/6f1e3304-38df-4103-ae88-885215dc1eba" />

<img width="490" height="421" alt="image" src="https://github.com/user-attachments/assets/81a6ed1c-a948-4464-b7de-c00dc8d8d47c" />

Error al no cumplir con los campos obligatorios:

<img width="499" height="426" alt="image" src="https://github.com/user-attachments/assets/f17c27ba-dac5-4605-9d22-8a79f9ec3e13" />

Lista de pacientes: 

<img width="792" height="457" alt="image" src="https://github.com/user-attachments/assets/e13694a0-d7d4-4a15-b191-8f0b2fb24840" />

Buscar paciente: 

Exitosa:
<img width="748" height="479" alt="image" src="https://github.com/user-attachments/assets/698a1c00-656d-4c5c-96c0-bc129861e22c" />

Fallida: 
<img width="741" height="466" alt="image" src="https://github.com/user-attachments/assets/8e5bd01d-0649-478e-8e27-d523fdb6c4b3" />

Actualizar Paciente:

<img width="453" height="384" alt="image" src="https://github.com/user-attachments/assets/461062f1-00ed-4b9d-9faf-dd7cf15d3024" />

Correctamente:

<img width="460" height="390" alt="image" src="https://github.com/user-attachments/assets/2bc0ff15-85c7-40ef-a569-f804d343f901" />

<img width="450" height="388" alt="image" src="https://github.com/user-attachments/assets/0492061e-5889-449c-8908-67c716314ac6" />

Error:

<img width="452" height="390" alt="image" src="https://github.com/user-attachments/assets/cb68e67c-ea39-4f4d-909a-7dffb00bf772" />

Eliminar paciente: 

<img width="651" height="454" alt="image" src="https://github.com/user-attachments/assets/9b81db05-d665-4228-b7a6-6bd30097b4ec" />

<img width="640" height="443" alt="image" src="https://github.com/user-attachments/assets/b4a5925c-150b-407d-a685-b3c519cde51f" />

<img width="648" height="448" alt="image" src="https://github.com/user-attachments/assets/8528daa3-2418-4416-83cd-c3583867a491" />

Salir:

<img width="592" height="400" alt="image" src="https://github.com/user-attachments/assets/a336c0dd-8c68-41ed-b6b2-8e6b0ff1babd" />
























