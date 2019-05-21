Respecto al trabajo y al modo de realización, la verdad que el trabajo final se parece mucho a la idea inicial del trabajo respecto al ambulatorio. 
El programa empieza pidiendo un usuario y contraseñas, definidos en la función (void validacion(void)):
```
	strcpy (usuarios[0].usuario, "ana"); strcpy (usuarios[0].clave,"1978");
	strcpy (usuarios[1].usuario, "profesor"); strcpy (usuarios[1].clave,"1234");
``` 
También se tuvo que definir la estructura usuario:
```
typedef struct
{
	char usuario[10];
	char clave[10];
	
}Tusuario;
```
Además, también fue necesaria la siguiente función para la validación del usuario y contraseña:
```
int ExisteUsuario(Tusuario usuarioValido[],char username[],char password[])
{
	int validar;
	int i;
	for(i=0;i<u;i++)
	{
		validar=(strcmp(usuarioValido[i].usuario,username)||strcmp(usuarioValido[i].clave,password));
		if(validar==0)
		break;
	}
	return validar;
}
```
En el caso de que se no se introduzcan correctamente el usuario y/o contraseña las 3 primeras veces, el programa mostrará un mensaje en pantalla que diga "Se han agotado el número de intentos.Pulse para salir del programa" y al pulsar, el programa se cerrará.
Una vez introducidos el usuario y contraseña correctamente, se mostrará el menú principal del programa:
```
printf("\nIntroduzca el numero de opcion que desea realizar.\n");
        	printf("\nOpcion 1: Introducir datos de un nuevo paciente.");
	        printf("\nOpcion 2: Modificar datos de un paciente.");
	        printf("\nOpcion 3: Consultar datos de un paciente.");
	        printf("\nOpcion 4: Crear una cita.");
                printf("\nOpcion 5: Modificar una cita.");
	        printf("\nOpcion 6: Consultar una cita.");
	        printf("\nOpcion 7: Guardar y salir.");
```
Para el menú se ha utilizado principalmente un switch-case y un do-while (mientras que la opción sea distinta de 7 al acabar una opción se volverá a mostrar el menú principal del programa, y en el caso de que el usuario introduzca por teclado la opción 7, se guardarán los datos introducidos y se cerrará el programa).

Se podría decir que el menú está principalmente dividido en dos partes: pacientes y citas.
Tanto para los pacientes y las citas, está definido para manejar el programa con 3 fichas de pacientes y 3 consultas de citas (durante la realización del trabajo, se replanteó introducir por teclado el numero de estos anteriores, pero al utilizar los condicionales if-else dentro del bucle for, dio problemas y se optó por definir los números desde un principio para que el programa tuviera los menos errores posibles).

Para los *pacientes* y *citas*, hay tres opciones principales: Introducir nuevos datos, modificar datos e imprimir datos por pantalla.

Para introducir datos de pacientes y citas, se ha utilizado el concepto de "fichas" y "consultas" para que quien maneje el programa, decida en que fichas (1, 2 o 3) o consultas (1, 2 o 3), se almacenen los datos nuevos mediante un switch-case.

La estructura *paciente* está definida así:
```
typedef struct
{
	char nombre[10];
	char apellido1[15];
	char apellido2[15];
	char dni[10];
	char fnacimiento[15];
	int numtarjetasanitaria;
}paciente;
```
La estructura *cita* está definida así:
```
typedef struct
{
	int dia;
	char mes[10];
	int hora;
	int min;	
}cita;
```
A la hora de las opciones de modificar y mostrar _pacientes/citas_ ,se ha utilizado el numero de tarjeta sanitaria para poder identificar los pacientes, y el día de la cita para poder comprobarlas.

Respecto al tema ficheros *"citas.txt"* y *"pacientes.txt"* comentar que se han utilizado dos funciones principales:
```
void Guardar(char nombreficheroC[],char nombreficheroP[],cita[],paciente[]);
void leerficheros(char nombreficheroC[],char nombreficheroP[]);
```

Por último, como datos adicional comentar que el trabajo final y completo, subido al repositorio es el llamado "Ambulatorio-Trabajo definitivo" con sus respectivos ficheros "citas.txt" y "pacientes.txt".



