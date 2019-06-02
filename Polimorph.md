```java
//Main
package polimorfismo;

import java.util.*;

public class testPersona {
	public static void main (String[] args) {
		Persona p1;
		p1 = new Empleado();
		p1.setNombre("Isaac Asimov");
		/* p1.setSueldo(100); 
		 * error al compilar pq p1 puede llamar a 
		 * métodos de Persona pero no de Empleado
		 * Solución - > Casting
		 * */
		((Empleado)p1).setSueldo(100);
		
		Empleado e1;
		e1 = new Encargado();
		e1.setNombre("Isaac Newton");
		e1.setSueldo(500); 
		/*aunque solo pueda llamar a setSueldo de 
		 * Empleado, como está sobrescrito, Java 
		 * ejecuta el de Encargado e1.setPuesto("Jefe 
		 * almacen"); //da error igual que antes 
		 * consetSueldoBase
		 */
		System.out.println("Sueldo de "+e1.getNombre()+ " = " +e1.getSueldo()); 
		//no da error pero ¿cuál será la salida 500 o 550?
		Encargado encargado1;
		encargado1 = (Encargado) e1;
		System.out.println("Puesto "+encargado1.getNombre());
		encargado1.setPuesto("Supervisor");
		System.out.println("Puesto "+encargado1.getNombre());
		
		System.out.println("\n---Vector de empleados---");
		
		/*
		 * Empleado [] empleados = new Empleado [2];
		 * empleados [0] = (Empleado)p1;
		 * empleados[1] = encargado1;
		 * */
		
		Vector<Empleado> empleados = new Vector<Empleado> ();
		empleados.add((Empleado)p1);
		empleados.add(encargado1);
		
		for (Empleado e: empleados) {
			if (e instanceof Encargado)
				System.out.println("Sueldo de "+e.getNombre()+ " = " +((Encargado)e).getSueldo());
			else 
				System.out.println("Sueldo de "+e.getNombre()+ " = " +e.getSueldo());
		}
	}
}
//Persona
package polimorfismo;

public abstract class Persona {
	protected String nombre;
	public void setNombre(String nom) {
		nombre = nom;
	}
	public String getNombre() {
		return nombre;
	}
	public abstract int getSueldo();
}
//Empleado
package polimorfismo;

public class Empleado extends Persona {
	protected int sueldoBase;
	public void setSueldo(int s) {
		sueldoBase = s;
	}
	public int getSueldo() {
		return sueldoBase;
	}
}

//Encargado
public class Encargado extends Empleado {
	private String puesto;
	public void setPuesto(String pu) {
		puesto = pu;
	}
	public int getSueldo() {
		Double d = new Double(sueldoBase*1.1);
		return d.intValue();
	}
}