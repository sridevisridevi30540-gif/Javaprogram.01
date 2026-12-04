import java.util.Scanner;

class StringExtract {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter a String : ");
        String str = sc.nextLine();

        System.out.print("Enter starting position : ");
        int start = sc.nextInt();

        System.out.print("Enter ending position : ");
        int end = sc.nextInt();

        String result = str.substring(start, end);

        System.out.println("Extracted String:" + result);
    }
}# Javaprogram.01
