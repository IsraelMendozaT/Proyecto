Proyecto - Test de cultura general

Los videojuegos son una forma de entretenimiento que ha evolucionado bastante con el paso de los años. Actualmente existen muchos géneros diferentes, como acción, aventura, deportes, estrategia, carreras y juegos de rol. Además de ser una forma de diversión, los videojuegos también pueden ayudar a desarrollar habilidades como la resolución de problemas, la memoria, la toma de decisiones y la coordinación.

Existen videojuegos para diferentes tipos de jugadores y plataformas, como computadoras, consolas y dispositivos móviles. Algunos de los títulos más conocidos han tenido un gran impacto en la industria y se han convertido en parte importante de la cultura popular. Por esta razón, conocer sobre videojuegos puede incluir aspectos como sus personajes, géneros, plataformas, desarrolladores y características principales.

Este programa será un juego de preguntas aleatorias sobre videojuegos. El programa correrá en la terminal utilizando Python 3 y presentará al usuario diferentes preguntas relacionadas con videojuegos, mostrando varias opciones de respuesta. El usuario deberá seleccionar la opción que considere correcta y el programa comparará su respuesta con la respuesta correcta. Al finalizar, se mostrará la cantidad de respuestas correctas y una calificación. Además, el programa permitirá guardar los resultados obtenidos en un archivo de texto y consultar posteriormente los resultados que hayan sido guardados.

Correcciones:

Corrección 1
Sub-Competencia:
Aplica funciones de manera adecuada para segmentar el código y mantener la modularidad y reutilización.
Error original:
El código tenía pocas funciones y las preguntas no estaban separadas en funciones individuales para comprobar las respuestas.
Cambio realizado:
Agregué funciones para comprobar cada una de las cinco preguntas:
def pregunta_mario(respuesta):
def pregunta_zelda(respuesta):
def pregunta_pokemon(respuesta):
def pregunta_minecraft(respuesta):
def pregunta_tetris(respuesta):
Cada función comprueba si la respuesta del usuario es correcta y devuelve 1 si acertó o 0 si se equivocó.
Líneas de código donde se ve la corrección:
Desde la definición de pregunta_mario() hasta el final de pregunta_tetris().

Corrección 2
Sub-Competencia:
Aplica estructuras repetitivas para resolver un problema.
Error original:
El programa no tenía un ciclo que permitiera recorrer las preguntas automáticamente, por lo que habría sido necesario repetir instrucciones para cada pregunta.
Cambio realizado:
Agregué un ciclo for para recorrer las cinco preguntas, recibir las respuestas, comprobarlas y actualizar la puntuación.
for i in range(5):
    print(preguntas[i][0])
    respuesta = input()
    respuesta = normalizar_respuesta(respuesta)
    respuestas.append(respuesta)
    puntos = preguntas[i][1](respuesta)
    total = total + puntos
    puntos_obtenidos.append(puntos)
Líneas de código donde se ve la corrección:
En el ciclo principal del examen, desde for i in range(5): hasta el final de las instrucciones que se encuentran dentro del ciclo.

Corrección 3
Sub-Competencia:
Manipula cadenas de caracteres para procesar información ingresada por el usuario.
Error original:
El programa podía considerar incorrectas algunas respuestas aunque fueran correctas, por ejemplo, si el usuario escribía espacios adicionales o utilizaba letras mayúsculas.
Cambio realizado:
Agregué la función normalizar_respuesta() para eliminar espacios innecesarios y convertir las respuestas a minúsculas.
def normalizar_respuesta(respuesta):
    respuesta = respuesta.strip()
    respuesta = respuesta.lower()
    return respuesta
También se utiliza esta función antes de comprobar cada respuesta.
Líneas de código donde se ve la corrección:
En la definición de normalizar_respuesta() y dentro del ciclo principal, en:
respuesta = normalizar_respuesta(respuesta)

Corrección 4
Sub-Competencia:
Utiliza listas y matrices para almacenar y organizar información.
Error original:
El programa no contaba con una estructura que permitiera guardar de manera organizada las preguntas, las respuestas del usuario y los puntos obtenidos.
Cambio realizado:
Agregué una lista de preguntas y una matriz de resultados. Esta última almacena el texto de cada pregunta, la respuesta del usuario y los puntos obtenidos.
matriz_resultados = [
    [preguntas[0][0], "", 0],
    [preguntas[1][0], "", 0],
    [preguntas[2][0], "", 0],
    [preguntas[3][0], "", 0],
    [preguntas[4][0], "", 0]
]
También agregué instrucciones para actualizar la matriz después de cada respuesta:
matriz_resultados[i][1] = respuesta
matriz_resultados[i][2] = puntos
Líneas de código donde se ve la corrección:
En la creación de preguntas, la inicialización de matriz_resultados y su actualización dentro del ciclo principal.

Corrección 5
Sub-Competencia:
Utiliza archivos para guardar y cargar información de un programa.
Error original:
El programa solamente mostraba los resultados en pantalla y no tenía una manera de conservarlos para consultarlos posteriormente.
Cambio realizado:
Agregué dos funciones: guardar_resultados() y cargar_resultados().
La primera guarda el nombre del participante, su puntuación y sus respuestas en un archivo de texto llamado resultados_examen.txt.
La segunda permite leer y mostrar los resultados guardados anteriormente.
def guardar_resultados(nombre, matriz, total):
    archivo = open("resultados_examen.txt", "a", encoding="utf-8")
def cargar_resultados():
    try:
        archivo = open("resultados_examen.txt", "r", encoding="utf-8")
        contenido = archivo.read()
        archivo.close()
        print(contenido)
    except FileNotFoundError:
        print("Todavia no existen resultados guardados.")
Líneas de código donde se ve la corrección:
En las definiciones de guardar_resultados() y cargar_resultados(), así como en las llamadas al final del programa.

Para no hacer el cuento largo, las modificaciones permitieron que el simulador pasara de ser un programa sencillo de preguntas y respuestas a uno que utiliza funciones, ciclos, cadenas, listas, matrices y archivos para organizar y conservar la información.
