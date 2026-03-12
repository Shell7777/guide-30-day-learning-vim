# 🧠 Plan de 30 Días para Aprender Vim (15 minutos al día)

Este plan está diseñado para aprender **Vim desde cero absoluto**
dedicando solo **15 minutos diarios**.

Editor: Vim / Neovim\
Duración: 30 días\
Tiempo diario: 15 minutos

------------------------------------------------------------------------

# Semana 1 --- Movimiento básico

## Día 1

Aprender movimientos:

-   h → izquierda
-   j → abajo
-   k → arriba
-   l → derecha

Ejercicio: navega un archivo solo usando `hjkl`.

## Día 2

Movimientos por palabra:

-   w → siguiente palabra
-   b → palabra anterior
-   e → final de palabra

Ejercicio:

    hola esto es una prueba de vim

Muévete palabra por palabra.

## Día 3

-   0 → inicio de línea
-   \$ → final de línea

Ejercicio: salta entre inicio y final de línea.

## Día 4

-   gg → inicio del archivo
-   G → final del archivo

Ejercicio: abre un archivo largo y navega.

## Día 5

Usar números:

-   3w
-   5j
-   2b

Ejercicio: navega usando multiplicadores.

## Día 6

Buscar texto:

-   /palabra
-   n → siguiente coincidencia
-   N → coincidencia anterior

## Día 7

Repaso general de la semana.

------------------------------------------------------------------------

# Semana 2 --- Edición de texto

## Día 8

Modo inserción:

-   i → insertar antes
-   a → insertar después
-   o → nueva línea debajo

## Día 9

Salir del modo inserción:

-   ESC

## Día 10

Eliminar caracteres:

-   x

## Día 11

Eliminar palabras:

-   dw

## Día 12

Eliminar líneas:

-   dd

## Día 13

Copiar y pegar:

-   yy
-   p

## Día 14

Repaso semana 2.

------------------------------------------------------------------------

# Semana 3 --- Poder real de Vim

## Día 15

Cambiar palabra:

-   cw

## Día 16

Eliminar hasta final de línea:

-   d\$

## Día 17

Repetir último comando:

-   .

## Día 18

Deshacer:

-   u

## Día 19

Rehacer:

-   Ctrl+r

## Día 20

Moverse por párrafos:

-   {
-   }

## Día 21

Repaso semana 3.

------------------------------------------------------------------------

# Semana 4 --- Nivel productivo

## Día 22

Text object:

-   ciw → cambiar palabra completa

## Día 23

-   diw → borrar palabra completa

## Día 24

Editar dentro de comillas:

-   ci"

## Día 25

Editar dentro de paréntesis:

-   ci(

## Día 26

Macros:

-   qa → iniciar grabación
-   q → detener
-   @a → ejecutar macro

## Día 27

Modo visual:

-   v
-   V

## Día 28

Guardar y salir:

-   :w
-   :q
-   :wq
-   :q!

## Día 29

Ejercicio real: editar un archivo completo usando Vim.

## Día 30

Repaso final.

------------------------------------------------------------------------

# Resultado después de 30 días

Si practicas **15 minutos al día durante 30 días**:

-   Podrás editar código cómodamente en Vim
-   Navegarás sin usar flechas
-   Conocerás el 80% de los comandos usados por programadores

------------------------------------------------------------------------

# Regla de oro de Vim

**Verbo + Movimiento**

Ejemplos:

    dw  -> delete word
    cw  -> change word
    d$  -> delete to end of line
