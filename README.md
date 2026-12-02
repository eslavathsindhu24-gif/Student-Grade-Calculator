# Student-Grade-Calculator

import java.util.Scanner;

public class StudentGradeCalculator {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int total = 0;
        int marks;

        System.out.println("===== STUDENT GRADE CALCULATOR =====");

        System.out.print("Enter number of subjects: ");
        int n = sc.nextInt();

        while (n <= 0) {
            System.out.print("Enter a valid number of subjects: ");
            n = sc.nextInt();
        }

        // Input and validation
        for (int i = 1; i <= n; i++) {

            System.out.print("Enter marks for subject " + i + ": ");
            marks = sc.nextInt();

            while (marks < 0 || marks > 100) {
                System.out.println("Invalid marks! Enter marks between 0 and 100.");
                System.out.print("Enter marks again: ");
                marks = sc.nextInt();
            }

            // Calculate total
            total += marks;
        }

        // Calculate average
        double average = (double) total / n;

        // Grade calculation
        char grade;

        if (average >= 90) {
            grade = 'A';
        }
        else if (average >= 80) {
            grade = 'B';
        }
        else if (average >= 70) {
            grade = 'C';
        }
        else if (average >= 60) {
            grade = 'D';
        }
        else {
            grade = 'F';
        }

        // Display results
        System.out.println("\n===== STUDENT RESULT =====");
        System.out.println("Total Marks: " + total);
        System.out.printf("Average Percentage: %.2f%%\n", average);
        System.out.println("Grade: " + grade);

        sc.close();
    }
}
