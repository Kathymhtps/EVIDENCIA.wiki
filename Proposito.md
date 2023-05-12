Proyecto:
El proyecto consta de varias clases que interactúan entre sí para el funcionamiento del sistema. A continuación, se describe cada una de las clases incluidas:

Doctor:

Propósito: Representa a un doctor en el consultorio clínico.
Descripción: Almacena la información del doctor, como nombre, número, especialidad, horario y ubicación. También mantiene una lista de pacientes asignados al doctor.
Paciente:

Propósito: Representa a un paciente en el consultorio clínico.
Descripción: Almacena la información del paciente, como nombre, doctor asignado, número, fecha de nacimiento, peso, estatura y sexo. Cada paciente tiene un ID único generado automáticamente.
Cita:

Propósito: Representa una cita médica en el consultorio clínico.
Descripción: Almacena la información de la cita, como fecha, hora, paciente, ubicación y doctor asociado.
Administrador:

Propósito: Representa un administrador del sistema de citas.
Descripción: Almacena la información del administrador, como el nombre de usuario y la contraseña.
Consultorio:

Propósito: Gestiona el consultorio clínico y sus operaciones.
Descripción: Contiene listas de doctores, pacientes y citas. Permite agregar doctores, pacientes y citas. También proporciona métodos para mostrar listas de doctores y pacientes.
Main:

Propósito: Clase principal del programa.
Descripción: Contiene el punto de entrada del programa. Gestiona la interacción con el usuario, incluyendo la autenticación del administrador y la presentación de las opciones del menú.
