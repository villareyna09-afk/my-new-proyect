# my-new-proyect
Es para el uso del despeje en matemática y física
# DespejeTutor IA
Proyecto del curso de IA en desarrollo
import math


def sigmoid(z: float) -> float:
    return 1.0 / (1.0 + math.exp(-z))


def diagnosticar_estudiante(
    errores_signo: int,
    errores_fraccion: int,
    intentos_sin_pista: int,
    tiempo_prom_seg: float,
) -> dict:
    # Pesos ilustrativos (ajustables con datos reales de práctica)
    sesgo = -2.2
    z = (
        sesgo
        + 0.95 * errores_signo
        + 0.80 * errores_fraccion
        + 0.35 * intentos_sin_pista
        + 0.015 * tiempo_prom_seg
    )
    prob_refuerzo = sigmoid(z)

    if errores_signo >= errores_fraccion and errores_signo > 0:
        foco = "Cambio de signo y transposición de términos"
        ejercicio = "Resuelve: 3x - 7 = 2x + 5 (justifica cada paso)"
    elif errores_fraccion > 0:
        foco = "Operaciones con fracciones y mínimo común múltiplo"
        ejercicio = "Despeja x: (x / 4) + (1 / 2) = 3"
    else:
        foco = "Consolidación de ecuaciones lineales con paréntesis"
        ejercicio = "Despeja y: 2(y - 3) = 4y + 1"

    return {
        "probabilidad_refuerzo": round(prob_refuerzo, 3),
        "foco_recomendado": foco,
        "siguiente_ejercicio": ejercicio,
    }


if __name__ == "__main__":
    resultado = diagnosticar_estudiante(
        errores_signo=2,
        errores_fraccion=1,
        intentos_sin_pista=3,
        tiempo_prom_seg=75.0,
    )
    print("Diagnóstico:", resultado)
