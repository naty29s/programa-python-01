
# PROBLEMA 1: EVALUACION DEL NIVEL DE COMPROMISO

# 1. Crear una matriz con los datos de las sesiones
# Fila: [ID del cliente, duracion, numero de clics]

sesiones = [
    [101, 200, 10],
    [102, 45, 5],
    [103, 120, 6],
    [104, 250, 12],
    [105, 90, 2]
]


# 2. Funcion para calcular la clasificacion del compromiso
def clasificar_compromiso(duracion, clics):

    if duracion > 180 and clics > 8:
        return "Alto"

    elif duracion < 60 or clics < 3:
        return "Bajo"

    else:
        return "Medio"


# 3. Funcion para generar el informe final
def generar_informe(matriz):

    print("======================================")
    print(" INFORME FINAL DE COMPROMISO")
    print("======================================")

    print("ID CLIENTE     CLASIFICACION")
    print("--------------------------------------")

    for sesion in matriz:

        id_cliente = sesion[0]
        duracion = sesion[1]
        clics = sesion[2]

        clasificacion = clasificar_compromiso(
            duracion, clics
        )

        print(f"{id_cliente}             {clasificacion}")

    print("======================================")


# 4. Ejecutar
generar_informe(sesiones)
