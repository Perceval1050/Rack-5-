# Problema 5: cálculo de horas semanales y clasificación de jornada

UMBRAL = 40


def calcular_jornada(horas_diarias):
    """Calcula el total semanal y clasifica la jornada."""
    total = 0

    # Sumar las horas trabajadas de lunes a viernes
    for horas in horas_diarias:
        total = total + horas

    # Clasificar la jornada según el total
    if total > UMBRAL:
        clasificacion = "Sobretiempo"
    else:
        clasificacion = "Horario estándar"

    return total, clasificacion


def main():
    # Cada fila contiene:
    # [Nombre, Lunes, Martes, Miércoles, Jueves, Viernes]
    recursos = [
        ["Ana", 8, 8, 8, 8, 8],
        ["Luis", 9, 9, 8, 8, 9],
        ["María", 7, 7, 8, 7, 8],
        ["Carlos", 8, 8, 8, 8, 9]
    ]

    print("INFORME DE JORNADAS SEMANALES")
    print("-" * 50)

    # Procesar cada recurso de la matriz
    for recurso in recursos:
        nombre = recurso[0]
        horas_diarias = recurso[1:6]

        total, clasificacion = calcular_jornada(horas_diarias)

        print(f"Nombre: {nombre}")
        print(f"Total semanal: {total} horas")
        print(f"Clasificación: {clasificacion}")
        print("-" * 50)


if __name__ == "__main__":
    main()

