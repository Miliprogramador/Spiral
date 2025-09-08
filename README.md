#include <stdio.h>
#include <stdlib.h>

int main() {
    int filas = 5, columnas = 4;
    int **espiral;

    espiral = (int **)malloc(filas * sizeof(int *));
    for (int i = 0; i < filas; i++) {
        espiral[i] = (int *)malloc(columnas * sizeof(int));
    }

    int inicioFila = 0, finFila = filas - 1;
    int inicioCol = 0, finCol = columnas - 1;
    int valor = 1;

    while (inicioFila <= finFila && inicioCol <= finCol) {
 
        for (int j = inicioCol; j <= finCol; j++) {
            espiral[inicioFila][j] = valor++;
        }
        inicioFila++;

        for (int i = inicioFila; i <= finFila; i++) {
            espiral[i][finCol] = valor++;
        }
        finCol--;

        if (inicioFila <= finFila) {
            for (int j = finCol; j >= inicioCol; j--) {
                espiral[finFila][j] = valor++;
            }
            finFila--;
        }

        if (inicioCol <= finCol) {
            for (int i = finFila; i >= inicioFila; i--) {
                espiral[i][inicioCol] = valor++;
            }
            inicioCol++;
        }
    }

    printf("Matriz espiral %dx%d:\n", filas, columnas);
    for (int i = 0; i < filas; i++) {
        for (int j = 0; j < columnas; j++) {
            printf("%3d ", espiral[i][j]);
        }
        printf("\n");
    }

    for (int i = 0; i < filas; i++) {
        free(espiral[i]);
    }
    free(espiral);

    return 0;
}
