#====menu====
def menu():

    print ("¿Que desea hacer?")
    print ("1. registrar nuevo estudiante")
    print ("2. consultar la lista de estudiante")
    print ("3. buscar algun estudiante con algun criterio")
    print ("4. actualizar la informacion del estudiante")
    print ("5. eliminar estudiantes")



Estudiantes= {
    1: {
        "id": 1048229292,
        "nombre": "Luis",
        "edad": 20,
        "curso": "python",
        "estado": "activo"     
    },
    2: {
        "id": 1048229296,
        "nombre": "Javier",
        "edad": 39,
        "curso": "html",
        "estado": "activo"     
    },
    3: {
        "id": 1048229297,
        "nombre": "juan",
        "edad": 69,
        "curso": "java", 
        "estado": "activo"       
    }
}


print(Estudiantes)

nombre = input("dig un nombre: ")

#Nuevo Estudiante

Estudiantes[4] = {"id":100203033,"nombre":nombre, "edad": 20,}

print("imprimiendo luego de añadir otro estudiante\n")

print(Estudiantes)

print("Buscando el nombre de un estudiante especifico")

print(Estudiantes[4])

print("Buscando con el metodo get")

print(Estudiantes.get(11, "No encontrado"))



print("Buscando por numero de documento")

busqueda_id = 1048229292
coder_encontrado = None

for llave, Estudiantes in Estudiantes.items():
    if Estudiantes["id"] == busqueda_id:
        Estudiantes_encontrado = Estudiantes

print(Estudiantes_encontrado)


for j, k in Estudiantes.items():
    if k["id"] == busqueda_id:
        print("Encontrado")
