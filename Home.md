Welcome to the apeb2-taller10-Pedro-Vr75 wiki!
import java.util.Random;
import java.util.Scanner;

/*
Dada una matriz cuadrada (m X m) de valores enteros aleatorios, 
desarrollar su procesamiento para presentar los elementos:
    *De la diagonal principal.
    *De la diagonal segundaria.
    *Ubicados bajo la diagonal principal.
    *Ubicados sobre la diagonal principal.
    *Ubicados bajo la diagonal secundaria.
    *Ubicados sobre la diagonal secundaria.

 * @author Pedro Vargas
 */
public class Ejercicio01 {

    public static void main(String[] args) {
        Scanner tcl = new Scanner(System.in);
        Random random = new Random();
        int n;
        System.out.print("Ingrese la madida de la matriz cuadrada: ");
        n = tcl.nextInt();
        int[][] matriz = new int[n][n];
        for (int i = 0; i < matriz.length; i++) {
            for (int j = 0; j < matriz.length; j++) {
                matriz[i][j] = (int) (random.nextInt(9) + 1);
                System.out.print(matriz[i][j] + "\t ");
            }
            System.out.println("");
        }
        System.out.println("La diagonal principal OBVIA es: ");
        for (int i = 0; i < matriz.length; i++) {
            for (int j = 0; j < matriz.length; j++) {
                if (i == j) {
                    System.out.print(matriz[i][j] + "\t");
                }
            }
        }
        System.out.println("\nLa diagonal principal EFICIENTE es: ");
        for (int i = 0; i < matriz.length; i++) {
                System.out.print(matriz[i][i] + "\t");
        }
        System.out.println("\nLa diagonal secundaria OBVIA es: ");
        for (int i = 0; i < matriz.length; i++) {
            for (int j = 0; j < matriz.length; j++) {
                if ((i+j)==matriz.length-1){
                    System.out.print(matriz[i][j]+"\t");
                }
            }
        }
        System.out.println("\nLa diagonal secundaria EFICIENTE es: ");
        for (int i = 0; i < matriz.length; i++) {
                    System.out.print(matriz[i][matriz.length-1-i]+"\t");                            
        }
        System.out.println("\nLos valores por debajo de la diagonal principal OBVIA son: ");
        for (int i = 0; i < matriz.length; i++) {
            for (int j = 0; j < matriz.length; j++) {
                if (i>j){
                    System.out.print(matriz[i][j]+"\t");
                }
            }
        }
        System.out.println("\nLos valores por debajo de la diagonal principal EFICIENTE son: ");
        for (int i = 1; i < matriz.length; i++) {
            for (int j = 0; j < i; j++) {
                System.out.print(matriz[i][j]+"\t");
            }
        }
        System.out.println("\nLos valores por arriba de la diagonal principal OBVIA son: ");
        for (int i = 0; i < matriz.length; i++) {
            for (int j = 0; j < matriz.length; j++) {
                if (i<j){
                    System.out.print(matriz[i][j]+"\t");
                }
            }
        }       
    }
}