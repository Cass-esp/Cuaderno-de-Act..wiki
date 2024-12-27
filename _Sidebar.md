Ejemplos de expresiones aritméticas 
# Expresiones Aritméticas en Matemáticas

## Operaciones Básicas
* Suma: $2 + 3 = 5$
* Resta: $8 - 5 = 3$
* Multiplicación: $4 \times 6 = 24$
* División: $15 \div 3 = 5$

## Expresiones Combinadas
* $(4 + 3) \times 2 = 14$
* $8 \div 2 + 5 = 9$
* $12 - (3 \times 2) = 6$

## Expresiones con Potencias y Raíces
* Cuadrado: $5^2 = 25$
* Cubo: $3^3 = 27$
* Raíz cuadrada: $\sqrt{16} = 4$
* Raíz cúbica: $\sqrt[3]{27} = 3$

## Fracciones
* $\frac{1}{2} + \frac{1}{4} = \frac{3}{4}$
* $\frac{3}{4} \times \frac{2}{3} = \frac{1}{2}$

## Ecuaciones
* $x + 5 = 12$
* $2x - 3 = 7$
* $\frac{x}{2} = 6$

def minutos_a_horas(minutos):
    # Calcular horas dividiendo los minutos entre 60
    horas = minutos / 60
    # Obtener las horas enteras
    horas_enteras = int(horas)
    # Calcular los minutos restantes
    minutos_restantes = int((horas - horas_enteras) * 60)
    
    return f"{horas_enteras} horas y {minutos_restantes} minutos"

# Ejemplos de uso
minutos_test = [90, 145, 60, 30, 200]

for mins in minutos_test:
    print(f"{mins} minutos son {minutos_a_horas(mins)}")


class GestorObjetivos:
    def __init__(self):
        self.objetivos = []
        
    def agregar_objetivo(self, objetivo):
        self.objetivos.append(objetivo)
        print(f"✓ Objetivo agregado: {objetivo}")
        
    def listar_objetivos(self):
        if not self.objetivos:
            print("No hay objetivos registrados.")
        else:
            print("\n=== LISTA DE OBJETIVOS ===")
            for i, objetivo in enumerate(self.objetivos, 1):
                print(f"{i}. {objetivo}")
            print("========================")
            
    def eliminar_objetivo(self, indice):
        try:
            objetivo_eliminado = self.objetivos.pop(indice - 1)
            print(f"✓ Objetivo eliminado: {objetivo_eliminado}")
        except:
            print("❌ Índice no válido")

# Crear instancia de gestor
gestor = GestorObjetivos()

# Ejemplos de uso
gestor.agregar_objetivo("Aprender Python")
gestor.agregar_objetivo("Dominar Pandas")
gestor.agregar_objetivo("Crear proyecto de ML")
gestor.agregar_objetivo("Practicar visualización de datos")

# Mostrar lista
gestor.listar_objetivos()

# Eliminar un objetivo
gestor.eliminar_objetivo(2)

# Mostrar lista actualizada
gestor.listar_objetivos()


