Algoritmo ControlInventario
    Definir inventario Como Cadena
    Dimension inventario[10, 3]
    Definir opcion Como Entero
    
    // Inicializar la matriz con vacíos para saber qué espacios están libres
    Para i <- 0 Hasta 9 Con Paso 1 Hacer
        inventario[i, 0] <- ""
        inventario[i, 1] <- ""
        inventario[i, 2] <- ""
    FinPara
    
    Repetir
        Escribir "----- MENÚ -----"
        Escribir "1. Registrar producto"
        Escribir "2. Mostrar productos"
        Escribir "3. Actualizar producto"
        Escribir "4. Eliminar producto"
        Escribir "5. Salir"
        Escribir "Seleccione una opción:"
        Leer opcion
        
        Segun opcion Hacer
            1: RegistrarProducto(inventario)
            2: MostrarProductos(inventario)
            3: ActualizarProducto(inventario)
            4: EliminarProducto(inventario)
            5: Escribir "Saliendo del sistema..."
            De Otro Modo: Escribir "Opción no válida."
        FinSegun
        Escribir ""
    Hasta Que opcion = 5
FinAlgoritmo

Subproceso

RegistrarProducto(matriz Por Referencia)
    Definir i, espacio Como Entero
    Definir cod, nom, cant Como Cadena
    espacio <- -1
    
    // Buscar el primer espacio vacío
    Para i <- 0 Hasta 9 Con Paso 1 Hacer
        Si matriz[i, 0] = "" Y espacio = -1 Entonces
            espacio <- i
        FinSi
    FinPara
    
    Si espacio <> -1 Entonces
        Escribir "Ingrese Código del producto:"
        Leer cod
        Escribir "Ingrese Nombre del producto:"
        Leer nom
        Escribir "Ingrese Cantidad en existencia:"
        Leer cant
        
        matriz[espacio, 0] <- cod
        matriz[espacio, 1] <- nom
        matriz[espacio, 2] <- cant
        Escribir "Producto registrado con éxito."
    Sino
        Escribir "Inventario lleno. No hay espacio."
    FinSi
FinSubproceso

Subproceso 

MostrarProductos(matriz Por Referencia)
    Definir i Como Entero
    Definir hayProductos Como Logico
    hayProductos <- Falso
    
    Escribir "CÓDIGO | NOMBRE | CANTIDAD"
    Escribir "---------------------------"
    Para i <- 0 Hasta 9 Con Paso 1 Hacer
        Si matriz[i, 0] <> "" Entonces
            Escribir matriz[i, 0], " | ", matriz[i, 1], " | ", matriz[i, 2]
            hayProductos <- Verdadero
        FinSi
    FinPara
    
    Si No hayProductos Entonces
        Escribir "No hay productos registrados."
    FinSi
FinSubproceso

Subproceso 

ActualizarProducto(matriz Por Referencia)
    Definir i, posicion Como Entero
    Definir buscarCodigo, nom, cant Como Cadena
    posicion <- -1
    
    Escribir "Ingrese el código del producto a modificar:"
    Leer buscarCodigo
    
    Para i <- 0 Hasta 9 Con Paso 1 Hacer
        Si matriz[i, 0] = buscarCodigo Entonces
            posicion <- i
        FinSi
    FinPara
    
    Si posicion <> -1 Entonces
        Escribir "Producto encontrado: ", matriz[posicion, 1]
        Escribir "Ingrese nuevo Nombre:"
        Leer nom
        Escribir "Ingrese nueva Cantidad:"
        Leer cant
        
        matriz[posicion, 1] <- nom
        matriz[posicion, 2] <- cant
        Escribir "Producto actualizado con éxito."
    Sino
        Escribir "Código no encontrado."
    FinSi
FinSubproceso

Subproceso 

EliminarProducto(matriz Por Referencia)
    Definir i, posicion Como Entero
    Definir buscarCodigo Como Cadena
    posicion <- -1
    
    Escribir "Ingrese el código del producto a eliminar:"
    Leer buscarCodigo
    
    Para i <- 0 Hasta 9 Con Paso 1 Hacer
        Si matriz[i, 0] = buscarCodigo Entonces
            posicion <- i
        FinSi
    FinPara
    
    Si posicion <> -1 Entonces
        matriz[posicion, 0] <- ""
        matriz[posicion, 1] <- ""
        matriz[posicion, 2] <- ""
        Escribir "Producto eliminado del sistema."
    Sino
        Escribir "Código no encontrado."
    FinSi
FinSubproceso
