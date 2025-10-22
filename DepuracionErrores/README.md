## 1. Descripción de los errores encontrados

Durante la ejecución y depuración del programa original, se detectaron los siguientes problemas:

#### Error 1: Bucle que pide una nota de más
**Código original:**
```java
while (contador <= numAlumnos)

#### Error 2: Validación incorrecta de notas
**Código original:**

if (nota < 0 || nota > 10)
    System.out.println("Error: la nota debe estar entre 0 y 10");
suma = suma + nota;

Aunque se detectaban notas inválidas, se sumaban igualmente. No había control para volver a pedir la nota si era incorrecta. La media resultaba errónea por incluir notas inválidas.

#### Error 3: Media mal calculada
**Código original:**

double media = suma / numAlumnos;

Si se introducían valores fuera del rango o se pedían notas de más, la media no representaba los valores reales.
La suma contenía notas incorrectas o de más

## 2. Cómo los detectaste

Se utilizaron las herramientas de depuración de Eclipse:

- Breakpoint en sc.nextDouble(): El programa pedía una nota adicional, y daba error en condición del bucle (<=).
- Vista Variables: mostró que el contador llegaba a numAlumnos + 1, y el error era una iteración extra.
- Vista Console: Se aceptaban notas fuera del rango (por ejemplo 12 o -3), el error era la falta de control de validación.
- Vista Expressions: La variable suma aumentaba con notas inválidas, y el error un mal calculo de media.

## 3. Cambios realizados para corregirlos

**Corrección 1: Límite del bucle**
while (contador < numAlumnos) -> Ahora se piden exactamente las notas indicadas por el usuario.

**Corrección 2: Validación de notas con do-while**
double nota;
do {
    System.out.print("Introduce la nota del alumno " + contador + ": ");
    nota = sc.nextDouble();
    if (nota < 0 || nota > 10)
        System.out.println("Error: la nota debe estar entre 0 y 10");
} while (nota < 0 || nota > 10);

El programa vuelve a pedir la nota hasta que sea válida (entre 0 y 10) y evita sumar notas incorrectas.

**Corrección 3: Cálculo correcto de la media**
double media = suma / numAlumnos; -> La media representa correctamente el promedio de notas válidas.

## 4. Breakpoint condicional

Se configuró un breakpoint condicional en la línea:
- nota = sc.nextDouble();
**Condición usada:**
nota < 0 || nota > 10
El objetivo era detener la ejecución solo cuando la nota introducida sea inválida (menor que 0 o mayor que 10).

## 5. Expresiones en Debug (Expressions View)

En la vista Expressions, se agregaron las siguientes expresiones:

- suma: Muestra la suma total de notas válidas.
- contador: Muestra cuántas notas se han introducido.
- suma / (contador == 0 ? 1 : contador): Calcula una media evitando la división entre 0.

## 6. Plantilla de código (Template)

- Ruta: Window > Preferences > Java > Editor > Templates
- Nombre: pedirnota
- Descripción: Plantilla que solicita la nota de un alumno y valida el rango permitido.

**Código:**
double nota;
do {
    System.out.print("Introduce la nota del alumno ${index}: ");
    nota = sc.nextDouble();
} while (nota < 0 || nota > 10);

${cursor}