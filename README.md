# PROGRAMA-PYTHON.
# Función que calcula el total de horas semanales y clasifica la jornada laboral
def calcular_y_clasificar_jornada(horas_dias):
    """
    Recibe una lista con las horas trabajadas de lunes a viernes.
    Retorna una tupla: (total_horas, clasificacion).
    """
    total_horas = sum(horas_dias)
    
    if total_horas > 40:
        clasificacion = "Sobretiempo"
    else:
        clasificacion = "Horario estándar"
        
    return total_horas, clasificacion


# Función que recorre la matriz de recursos y muestra el informe final
def generar_informe_jornadas(matriz_recursos):
    print("=== REPORTE SEMANAL DE HORAS Y JORNADA LABORAL ===\n")
    print(f"{'Recurso':<20} | {'Total Horas':<12} | {'Clasificación'}")
    print("-" * 52)
    
    # Formato de fila: [Nombre del recurso, Lunes, Martes, Miércoles, Jueves, Viernes]
    for fila in matriz_recursos:
        nombre = fila[0]
        horas_lunes_a_viernes = fila[1:6]
        
        total_horas, clasificacion = calcular_y_clasificar_jornada(horas_lunes_a_viernes)
        print(f"{nombre:<20} | {total_horas:<12} | {clasificacion}")


# --- BLOQUE PRINCIPAL ---
if __name__ == "__main__":
    # Matriz con exactamente 4 recursos: [Nombre, Lun, Mar, Mie, Jue, Vie]
    jornadas_semanales = [
        ["Andrés Gómez", 8, 8, 8, 8, 8],      # Total: 40 -> Horario estándar
        ["Valentina Rojas", 9, 9, 8, 9, 9],   # Total: 44 -> Sobretiempo
        ["Carlos Mendoza", 7, 8, 7, 8, 6],    # Total: 36 -> Horario estándar
        ["Laura Sánchez", 10, 8, 9, 8, 7]     # Total: 42 -> Sobretiempo
    ]
    
    generar_informe_jornadas(jornadas_semanales)
