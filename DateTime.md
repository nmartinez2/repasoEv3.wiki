```java
//Hoy
package fechaHora;

import java.util.*;

public class Fecha {
	public static void main(String [] args) {
		Date d = new Date();
		GregorianCalendar c = new GregorianCalendar();
		c.setTime(d);
		System.out.print(c.get(Calendar.DAY_OF_MONTH));
		System.out.print("-");
		System.out.print(c.get(Calendar.MONTH)+1);
		System.out.print("-");
		System.out.println(c.get(Calendar.YEAR));
		
		System.out.print(c.get(Calendar.HOUR));
		System.out.print(":");
		System.out.print(c.get(Calendar.MINUTE));
		System.out.print(":");
		System.out.println(c.get(Calendar.SECOND));
	}
}
//Edad
package ejerciciosPDF;
import java.time.*;
import java.time.format.DateTimeFormatter;
import java.util.*;

public class Edad2 {
	public static void main(String[] args) {
		Scanner in = new Scanner(System.in);
		System.out.println("Introduzca su fecha de nacimiento en formato DD/MM/YYYY");
		String fecha = in.next();
		
		//Main 1
		System.out.println("Años "+Calculo(fecha));
		
		//Sol 2 -> Más completa
		
		DateTimeFormatter user = DateTimeFormatter.ofPattern("dd/MM/yyyy");
		LocalDate fechaNac = LocalDate.parse(fecha, user);
		LocalDate sys = LocalDate.now();
		
		Period periodo = Period.between(fechaNac, sys);
		System.out.printf("Tu edad es: %s años %s meses %s dias", periodo.getYears(), periodo.getMonths(), periodo.getDays());
		
		/* Main 3
		Date fecha2 = new Date(fecha);
		GregorianCalendar fechaNac = new GregorianCalendar();
		fechaNac.setTime(fecha2);
		System.out.println("Tu edad es: "+Calcular2(fechaNac));
		*/
		
		//Main 4
		Calendar day = new GregorianCalendar (1994, Calendar.MARCH, 29);
		System.out.println("\nDías vividos "+dias(day));
		
		Calendar day2 = new GregorianCalendar (Integer.parseInt(fecha.substring(6)), Integer.parseInt(fecha.substring(3, 5)), Integer.parseInt(fecha.substring(0, 2)));
		System.out.println("Días vividos "+dias(day));
	}
	
	//Sol 1
	public static int Calculo(String nacer) {
		String [] tokens = nacer.split("/");
		Calendar cal = new GregorianCalendar(Integer.parseInt(tokens[2]), Integer.parseInt(tokens[1])-1, Integer.parseInt(tokens[0]));
		
		Date hoy = new Date();
		Date fecha = new Date(cal.getTimeInMillis());
		
		long dif = (hoy.getTime() - fecha.getTime()) / (24*60*60*1000); //diás vividos
		
		return (int) dif/365;
	}
	
	//Sol 3
	public static int Calcular2(Calendar nacer) {
		Date hoy = new Date();
		Date fecha = new Date(nacer.getTimeInMillis());
		
		long dif = (hoy.getTime() - fecha.getTime()) / (24*60*60*1000); //diás vividos
		
		return (int) dif/365;
	}
	
	//Sol 4
	//ERROR, SUMA 2 AÑOS
	public static int dias(Calendar fecha) {
		Calendar hoy = Calendar.getInstance();
		int dias=0;
		int ndias = (hoy.get(Calendar.YEAR) - fecha.get(Calendar.YEAR)-1) * 365 + hoy.get(Calendar.DAY_OF_MONTH);
		switch (fecha.get(Calendar.MONTH)) {
		case 4: case 6: case 9: case 11:
			dias+=30;
		break;
		case 2:
			if (fecha.get(Calendar.YEAR)%4==0 && fecha.get(Calendar.YEAR)%100!=0 || fecha.get(Calendar.YEAR)%400==0)
				dias+=29;
			else
				dias+=28;
		break;
		default:
			dias+=31;
		}
		//resto de días del primer mes
		ndias+=dias-fecha.get(Calendar.DAY_OF_MONTH);
		//diás de los meses del primer año
		for (int i=fecha.get(Calendar.MONTH)+2; i<=12; i++) {
			switch (i) {
			case 4: case 6: case 9: case 11:
				ndias+=30;
				break;
			case 2:
				if (fecha.get(Calendar.YEAR)%4==0 && fecha.get(Calendar.YEAR)%100!=0 || fecha.get(Calendar.YEAR)%400==0)
					ndias+=29;
				else
					ndias+=28;
				break;
			default:
				ndias+=31;
		}
			//diás de los meses del año actual
		for (int j=1; j<hoy.get(Calendar.MONTH)+1; j++) 
			switch (j) {
			case 4: case 6: case 9: case 11:
				ndias+=30;
			break;
			case 2:
				if (hoy.get(Calendar.YEAR)%4==0 && hoy.get(Calendar.YEAR)%100!=0 || hoy.get(Calendar.YEAR)%400==0)
					ndias+=29;
				else
					ndias+=28;
			break;
			default:
				ndias+=31;
			}
			}
		return ndias;
	}
}
