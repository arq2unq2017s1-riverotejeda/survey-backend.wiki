# API Desarrollada para la primera etapa

### get -> "/student/:legajo"
Trae la info de un estudiante por legajo. No está bajo ninguna seguridad. 

### post -> "/student"
Guarda un estudiante. No contempla seguridad.

### get -> "/subjects/:year"
Trae las materias para la encuesta de un semestre en particular. (El parámetro year es AñoMes)

### get -> "/subjects/:token/:year"
Trae las materias de una encuesta para un token y un semestre en particular.

### get -> "/subjectsOccupation/:year"
Trae la ocupación de cada materia por semestre (en base a lo respondido en las encuestas).

### post -> "/subject"
Guarda una nueva materia. Sin seguridad.

### get -> "/survey/:studentID/:year"
Muestra la encuesta de un estudiante para un semestre en particular. No contempla seguridad.

### post -> "/survey"
Guarda una encuesta. Falta la seguridad.

### get -> "/surveysCompletition/:year"
Trae la cantidad de encuestas completas por semestre. 

### get -> "/getLastActiveYear"
Muestra el semestre activo.

### get -> "/getAllYears"
Muestra todos los semestres.

