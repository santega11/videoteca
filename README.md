# videoteca
 Una videoteca digital almacena información de su catálogo en una matriz
# -*- coding: utf-8 -*-
# -*- coding: utf-8 -*-
"""
Universidad Nacional Abierta y a Distancia - UNAD
Curso: Fundamentos de Programación (213022) - Grupo 213022_10
Fase 5 - Evaluación Final POA
Estudiante: Adrian Antonio Santana Ortega

Problema 4: Una videoteca digital almacena información de su catálogo en una
matriz con el formato:
    [Título, Año de lanzamiento, Calificación (1 a 10), Género]
El programa cuenta cuántos títulos cumplen simultáneamente:
    - Calificación mayor o igual a un umbral definido por el usuario, y
    - Año de lanzamiento mayor o igual a un año límite definido por el usuario.
"""

# Constantes de validación
CALIFICACION_MIN = 1
CALIFICACION_MAX = 10
AÑO_MIN = 2000
AÑO_MAX = 2026

# R1: Matriz del catálogo (10 filas x 4 columnas)
# Columnas: 0 = Título, 1 = Año, 2 = Calificación, 3 = Género
# Calificaciones consultadas en IMDb (diciembre de 2026)
catalogo = [
    ["Gladiador", 2000, 8.5, "Acción"],
    ["El Señor de los Anillos: El retorno del rey", 2003, 9.0, "Fantasía"],
    ["Batman: El caballero de la noche", 2008, 9.1, "Acción"],
    ["El origen (Inception)", 2010, 8.8, "Ciencia ficción"],
    ["Interestelar", 2014, 8.7, "Ciencia ficción"],
    ["Coco", 2017, 8.4, "Animación"],
    ["Parásitos", 2019, 8.5, "Drama"],
    ["Encanto", 2021, 7.2, "Animación"],
    ["Barbie", 2023, 6.8, "Comedia"],
    ["Jurassic World: Renace", 2025, 5.9, "Ciencia ficción"],
]


def mostrar_catalogo(matriz):
    """R2: Muestra en pantalla el catálogo completo."""
    print("=" * 78)
    print("CATÁLOGO DE LA VIDEOTECA DIGITAL".center(78))
    print("=" * 78)
    print(f"{'N°':<4}{'Título':<46}{'Año':<6}{'Calif.':<8}{'Género'}")
    print("-" * 78)
    numero = 1
    for fila in matriz:
        print(f"{numero:<4}{fila[0]:<46}{fila[1]:<6}{fila[2]:<8}{fila[3]}")
        numero = numero + 1
    print("-" * 78)


def pedir_umbral():
    """R3: Pide y valida el umbral de calificación (1 a 10, con decimales)."""
    while True:
        dato = input("Ingrese el umbral de calificación "
                     f"({CALIFICACION_MIN} a {CALIFICACION_MAX}): ")
        try:
            umbral = float(dato)
        except ValueError:
            print("  Error: debe ingresar un número (ejemplo: 7.5).")
            continue
        if CALIFICACION_MIN <= umbral <= CALIFICACION_MAX:
            return umbral
        print("  Error: el umbral debe estar entre "
              f"{CALIFICACION_MIN} y {CALIFICACION_MAX}.")


def pedir_año_limite():
    """R4: Pide y valida el año de lanzamiento (entero entre 2000 y 2026)."""
    while True:
        dato = input(f"Ingrese el año de lanzamiento ({AÑO_MIN} a {AÑO_MAX}): ")
        try:
            año_limite = int(dato)
        except ValueError:
            print("  Error: debe ingresar un año entero (ejemplo: 2010).")
            continue
        if AÑO_MIN <= año_limite <= AÑO_MAX:
            return año_limite
        print(f"  Error: el año debe estar entre {AÑO_MIN} y {AÑO_MAX}.")


def cumple_criterios(fila, umbral, año_limite):
    """R5: Devuelve True si el título cumple ambos criterios a la vez."""
    año = fila[1]
    calificacion = fila[2]
    return calificacion >= umbral and año >= año_limite


def contar_titulos(matriz, umbral, año_limite):
    """R6: Cuenta cuántos títulos de la matriz cumplen los criterios."""
    contador = 0
    for fila in matriz:
        if cumple_criterios(fila, umbral, año_limite):
            contador = contador + 1
    return contador


def obtener_titulos(matriz, umbral, año_limite):
    """R7: Devuelve una lista con las filas de los títulos que cumplen."""
    titulos_validos = []
    for fila in matriz:
        if cumple_criterios(fila, umbral, año_limite):
            titulos_validos.append(fila)
    return titulos_validos


def mostrar_resultados(contador, titulos_validos, umbral, año_limite):
    """R8: Muestra el informe con el total y la lista de títulos que cumplen."""
    print()
    print("=" * 78)
    print("RESULTADO".center(78))
    print("=" * 78)
    print(f"Criterios: calificación >= {umbral} "
          f"y año de lanzamiento >= {año_limite}")
    print(f"Total de títulos que cumplen ambos criterios: {contador}")
    print("-" * 78)
    if contador == 0:
        print("Ningún título cumple los criterios.")
    else:
        print(f"{'Título':<46}{'Año':<6}{'Calif.':<8}{'Género'}")
        for fila in titulos_validos:
            print(f"{fila[0]:<46}{fila[1]:<6}{fila[2]:<8}{fila[3]}")
    print("=" * 78)


def main():
    """Función principal: organiza el orden de ejecución del programa."""
    mostrar_catalogo(catalogo)
    umbral = pedir_umbral()
    año_limite = pedir_año_limite()
    contador = contar_titulos(catalogo, umbral, año_limite)
    titulos_validos = obtener_titulos(catalogo, umbral, año_limite)
    mostrar_resultados(contador, titulos_validos, umbral, año_limite)


if __name__ == "__main__":
    main()
