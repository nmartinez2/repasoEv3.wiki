```java
//Main
import java.util.*;
public class MainDiv {
	public static void main(String[] args) {
		Scanner sc = new Scanner (System.in);
		int num, den;
		System.out.println("Introduzca un numerador");
		num = sc.nextInt();
		System.out.println("Introduzca un denominador");
		den = sc.nextInt();

		try {
			System.out.println(num+"/"+den+"="+dividir(num, den));
		} catch (DivideByZeroException ae) {
			System.out.println(ae.getMessage());
		}
	}
	
	public static double dividir(int num, int den) throws DivideByZeroException {
		if (den==0)
			throw new DivideByZeroException ("Error!");
		return ((double) num/ (double) den);
	}
}

//Exception

public class DivideByZeroException extends ArithmeticException {
	public DivideByZeroException(String msg) {
		super(msg);
	}
}
