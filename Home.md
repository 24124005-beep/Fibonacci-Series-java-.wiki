Welcome to the Fibonacci-Series-java- wiki!
import java.util.Scanner;

public class FibonacciSeries {
    public static void main(String[] args) {
        int n, first = 0, second = 1, next;

       
        try (Scanner sc = new Scanner(System.in)) {
            System.out.print("Enter number of terms: ");
            
            if (!sc.hasNextInt()) {
                System.out.println("Invalid input. Please enter a number.");
                return;
            }
            n = sc.nextInt();

            if (n <= 0) {
                System.out.println("The number of terms must be a positive integer.");
                return;
            }

            System.out.println("Fibonacci Series:");

            
            for (int i = 1; i <= n; i++) {
                System.out.print(first + " ");
                
                
                next = first + second;
                
                
                first = second;
                second = next;
            }
            System.out.println(); 
        } catch (Exception e) {
             System.out.println("An error occurred: " + e.getMessage());
        }
    }
}