```java
//Empleado
package ej2;

public abstract class Empleado implements java.io.Serializable {
	private String nombre;
	//(T - Tempo, P - Prac, I - Indef)
	private char tipoContrato;
	private int antig;
	//Directivo, Tecnico, Administrativo
	private String cat;
	private float comp=0;
	
	public Empleado(String nombre, char tipoContrato, int antig, String cat) {
		super();
		this.nombre = nombre;
		this.tipoContrato = tipoContrato;
		this.antig = antig;
		this.cat = cat;
	}
	
	public abstract float calcularSueldo();

	public String getNombre() {
		return nombre;
	}

	public void setNombre(String nombre) {
		this.nombre = nombre;
	}

	public char getTipoContrato() {
		return tipoContrato;
	}

	public void setTipoContrato(char tipoContrato) {
		this.tipoContrato = tipoContrato;
	}

	public int getAntig() {
		return antig;
	}

	public void setAntig(int antig) {
		this.antig = antig;
	}

	public String getCat() {
		return cat;
	}

	public void setCat(String cat) {
		this.cat = cat;
	}

	public float getComp() {
		return comp;
	}

	public void setComp(float comp) {
		this.comp = comp;
	}

	public void imprimirInformacion() {
		System.out.println(nombre+": "+cat+" con contrato "+tipoContrato+" desde hace "+
	antig+" años y sueldo "+calcularSueldo()+" euros.");
	}
}

//Directivo
package ej2;

public class Directivo extends Empleado {

	public Directivo(String nombre, int antig) {
		super(nombre, 'I', antig, "Directivo");
	}

	@Override
	public float calcularSueldo() {
		float res=(float)(40000+6000*getAntig());
		return res;
	}

}

//Admin
package ej2;

public class Administrativo extends Empleado {

	public Administrativo(String nombre) {
		super(nombre, 'T', 0, "Administrativo");
	}

	@Override
	public float calcularSueldo() {
		return 12000f;
	}

}

//Tecnic
package ej2;

public class Tecnico extends Empleado{

	public Tecnico(String nombre, char tipoContrato, int antig) {
		super(nombre, tipoContrato, antig, "Técnico");
		// TODO Auto-generated constructor stub
	}

	@Override
	public float calcularSueldo() {
		float res=(float) (21000*0.05*getAntig());
		return res;
	}

}

//Personal
package ej2;

import java.io.*;
import java.util.*;

public class Personal {
	static Scanner in = new Scanner (System.in);
	public static void main(String[] args) {
		ArrayList <Empleado> personal = new ArrayList <Empleado> ();
		int opt = 0, pos;
		leer(personal);
		do {
			System.out.println("+---Menu---+");
			System.out.println("1. Insertar Directivo");
			System.out.println("2. Insertar Administrativo");
			System.out.println("3. Insertar Técnico");
			System.out.println("4. Mostrar empleados");
			System.out.println("5. Calcular sueldos y %");
			System.out.println("0. Salir");
			System.out.println("Introduzca su opción");
			opt = in.nextInt();
			
			switch (opt) {
			case 1:
				System.out.println("Nombre");
				String nom = in.next();
				System.out.println("Antigüedad");
				int ant = in.nextInt();
				Directivo d = new Directivo(nom, ant);
				personal.add(d);
				guardar(personal);
			break;
			case 2:
				System.out.println("Nombre");
				nom = in.next();
				Administrativo a = new Administrativo(nom);
				personal.add(a);
				guardar(personal);
			break;
			case 3:
				System.out.println("Nombre");
				 nom = in.next();
				System.out.println("Contrato (T - Tempo, P - Prac, I - Indef)");
				char c = in.next().charAt(0);
				System.out.println("Antigüedad");
				ant = in.nextInt();
				Tecnico t = new Tecnico(nom, c, ant);
				personal.add(t);
				guardar(personal);
			break;	
			case 4:
				for (int i=0; i<personal.size();i++) {
					personal.get(i).imprimirInformacion();
				}
			break;
			case 5:
				float sueldoD = 0, sueldoA = 0, sueldoT = 0, sueldoTot = 0, per1=0, per2=0, per3=0;
				for (int i=0; i<personal.size();i++) {
					if(personal.get(i).getCat().equals("Directivo")) {
						sueldoD += personal.get(i).calcularSueldo(); 
					} else if (personal.get(i).getCat().equals("Administrativo")) {
						sueldoA += personal.get(i).calcularSueldo(); 
					} else {
						sueldoT += personal.get(i).calcularSueldo(); 
					}
				}
				sueldoTot = sueldoD+sueldoA+sueldoT;
				per1 = sueldoD*100/sueldoTot;
				per2 = sueldoA*100/sueldoTot;
				per3 = sueldoT*100/sueldoTot;
				System.out.println("Directivos: "+sueldoD+" euros "+per1+"%");
				try {
					FileOutputStream fos = new FileOutputStream("sueldo.dat");
					DataOutputStream dos = new DataOutputStream(fos);
					FileWriter fw = new FileWriter("sueldo.html");

					while(true) {
						//DIR
						dos.writeUTF("Directivos");
						dos.writeFloat(sueldoD);
						dos.writeFloat(per1);
						
						fw.write("Directivos");
						fw.write((int) sueldoD);
						fw.write((int) per1);
					}
				} catch (FileNotFoundException fnf) {
		            fnf.printStackTrace();
		        } catch (IOException e) {
		            e.printStackTrace();
		        }
				guardar(personal);
			break;
			}
		} while (opt!=0);
	}
	
	public static void guardar(ArrayList <Empleado> personal) {
		try {
			FileOutputStream fos = new FileOutputStream("personal.obj");
			ObjectOutputStream oos = new ObjectOutputStream(fos);  

			for (int i=0; i<personal.size(); i++) {
				oos.writeObject(personal.get(i));
			}
			oos.close();
			fos.close();
		} catch (IOException e) {
			e.printStackTrace();
		}
	}
	
	
	public static void leer(ArrayList <Empleado> personal) {
		try {
			File f = null;
			FileInputStream fis = null;
			ObjectInputStream ois = null;
			try {
				f = new File ("personal.obj");
				if (f.exists()) {
					fis = new FileInputStream(f);
					ois = new ObjectInputStream(fis);
					while (true) {
						Empleado viejo = (Empleado) ois.readObject();
						personal.add(viejo);
					}
				}
			} catch (EOFException eof) {
                System.out.println("--------------------------");
            } catch (FileNotFoundException fnf) {
                System.out.println("Fichero no encontrado " + fnf);
            } catch (Throwable e) {
                System.out.println("Error de programa: " + e);
                e.printStackTrace();
            } finally {
                if (ois != null) {
                    ois.close();
                    fis.close();
                }
            }
		} catch (IOException e) {
			e.printStackTrace();
		}
	}
}
