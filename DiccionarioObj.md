```java
//Main
package diccionarioObj;

import java.util.*;
import java.io.*;

/**
 * @author Nadia
 * @version 0.2
 * Diccionario trilingüe de archivo.obj
 */

public class DiccionarioObj {
	static Scanner in = new Scanner (System.in);
	public static void main(String[] args) {

		int opt = 0, pos;
		ArrayList<Palabra> palabras = new ArrayList<Palabra> ();
		
		leerVocabulario(palabras);
		do {
			System.out.println("1. Introducir palabra");
			System.out.println("2. Diccionario de ingles");
			System.out.println("3. Diccionario de aleman");
			System.out.println("4. Diccionario de español");
			System.out.println("5. Eliminar palabra indicando idioma");
			System.out.println("6. Listar diccionario ordenado espa�ol");
			System.out.println("7. Modificar");
			System.out.println("8. Guardar diccionario");
			System.out.println("0. Terminar");
			System.out.println("\nEscriba opción:");
			opt = in.nextInt();
			
			switch (opt) {
			case 1:
				System.out.println("Palabra en ingles");
				String cad1 = in.next();
				in.nextLine();
				System.out.println("Palabra en aleman");
				String cad2 = in.next();
				in.nextLine();
				System.out.println("Palabra en espaniol");
				String cad3 = in.next();
				in.nextLine();
				
				Palabra nueva = new Palabra (cad1, cad2, cad3);
				palabras.add(nueva);
			break;
			case 2:
				boolean encontrado = false;
				System.out.println("Introduzca una palabra en ingles");
				String ing = in.next();
				
				if ((pos=buscar2(palabras, ing, 1))<0) {
					System.out.println("No esta");
				} else {
					System.out.println(pos);
				}
			break;
			case 3:
				System.out.println("Introduzca una palabra en aleman");
				String alm = in.next();

				if ((pos=buscar2(palabras, alm, 2))<0) {
					System.out.println("No esta");
				} else {
					System.out.println(pos);
				}
			break;
			case 4:
				System.out.println("Introduzca una palabra en español");
				String esp = in.next();

				if ((pos=buscar2(palabras, esp, 3))<0) {
					System.out.println("No esta");
				} else {
					System.out.println(pos);
				}
			break;
			case 5:
				System.out.println("Seleccione un idioma (1-ing, 2-alm, 3-esp)");
				int idioma = in.nextInt();
				String x1, x2, x3;
				
				switch (idioma) {
				case 1:
					System.out.println("Introduzca una palabra");
					x1 = in.next();
					for (int i=0;i<palabras.size();i++) {
						if(palabras.get(i).getPingles().equals(x1)) {
							palabras.remove(i);
							break;
						}
					}
				break;
				case 2:
					System.out.println("Introduzca una palabra");
					x2 = in.next();
					for (int i=0;i<palabras.size();i++) {
						if(palabras.get(i).getPaleman().equals(x2)) {
							palabras.remove(i);
							break;
						}
					}
				break;
				case 3:
					System.out.println("Introduzca una palabra");
					x3 = in.next();
					for (int i=0;i<palabras.size();i++) {
						if(palabras.get(i).getPespaniol().equals(x3)) {
							palabras.remove(i);
							break;
						}
					}
				break;
				}
			break;
			case 6:
				seleccionDirecta(palabras);
				Iterator it = palabras.iterator();
				while (it.hasNext()) {
					System.out.println(it.next());
				}
			break;
			case 7:
				System.out.println("Seleccione un idioma (1-ing, 2-alm, 3-esp)");
				int idioma1 = in.nextInt();
				String xx1, xx2, xx3, y1, y2, y3;
				
				switch (idioma1) {
				case 1:
					System.out.println("Introduzca una palabra a modificar");
					xx1 = in.next();
					System.out.println("Introduzca la nueva palabra");
					y1 = in.next();
					if ((pos=buscar2(palabras, xx1, 1))>=0) {
						Palabra p = palabras.get(pos);
						p.setPingles(y1);
						palabras.set(pos, p);
						//palabra.get(pos).setPingles(y1);
					}
				break;
				case 2:
					System.out.println("Introduzca una palabra a modificar");
					xx2 = in.next();
					System.out.println("Introduzca la nueva palabra");
					y2 = in.next();
					
					if ((pos=buscar2(palabras, xx2, 2))>=0) {
						Palabra p = palabras.get(pos);
						p.setPaleman(y2);
						palabras.set(pos, p);
						//palabra.get(pos).setPaleman(y2);
					}
				break;
				case 3:
					System.out.println("Introduzca una palabra a modificar");
					xx3 = in.next();
					System.out.println("Introduzca la nueva palabra");
					y3 = in.next();
					
					if ((pos=buscar2(palabras, xx3, 3))>=0) {
						Palabra p = palabras.get(pos);
						p.setPespaniol(y3);
						palabras.set(pos, p);
						//palabra.get(pos).setPespaniol(y3);
					}
				break;
				}
			break;
			case 8:
				guardarVocabulario(palabras);
			break;
			}
		} while (opt!=0);
	}
	
	public static void guardarVocabulario(ArrayList<Palabra> palabras) {
		try {
			FileOutputStream fos = new FileOutputStream("vocabulario.obj");
			ObjectOutputStream oos = new ObjectOutputStream(fos);  

			for (int i=0; i<palabras.size(); i++) {
				oos.writeObject(palabras.get(i));
			}
			oos.close();
			fos.close();
		} catch (IOException e) {
			e.printStackTrace();
		}
	}
	
	public static void leerVocabulario(ArrayList<Palabra> palabras) {
		try {
			File f = null;
			FileInputStream fis = null;
			ObjectInputStream ois = null;
			try {
				f = new File ("vocabulario.obj");
				if (f.exists()) {
					fis = new FileInputStream(f);
					ois = new ObjectInputStream(fis);
					while (true) {
						Palabra oldP = (Palabra) ois.readObject();
						palabras.add(oldP);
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
	
	public static boolean buscar (ArrayList<Palabra> palabra, String pal, int idioma) {
		boolean encontrado = false;
		for (int i=0; i<palabra.size() && !encontrado; i++)
			switch (idioma) {
			case 1:
				if (palabra.get(i).getPingles().equals(pal)) {
					System.out.println(palabra.get(i).toString());
					encontrado = true;
				} 
			break;
			case 2:
				if (palabra.get(i).getPaleman().equals(pal)) {
					System.out.println(palabra.get(i).toString());
					encontrado = true;
				} 
			break;
			case 3:
				if (palabra.get(i).getPespaniol().equals(pal)) {
					System.out.println(palabra.get(i).toString());
					encontrado = true;
				} 
			break;
			}
			
		
		return encontrado;
	}
	
	public static int buscar2 (ArrayList<Palabra> palabra, String pal, int idioma) {
		int pos = -1;
		for (int i=0; i<palabra.size() && pos<0; i++)
			switch (idioma) {
			case 1:

				if (palabra.get(i).getPingles().equals(pal)) {
					pos = i;
				} 
			break;
			case 2:
				if (palabra.get(i).getPaleman().equals(pal)) {

					pos = i;
				} 
			break;
			case 3:
				if (palabra.get(i).getPespaniol().equals(pal)) {
					pos = i;
				} 
			break;
			}
			
		
		return pos;
	}
	
	public static void seleccionDirecta(ArrayList<Palabra> palabra){
        int i, j, k;
        for(i = 0; i < palabra.size()-1; i++){ 
        	Palabra aux = palabra.get(i);
        	k = i;
            for (j = i+1; j < palabra.size(); j++) 
            if (palabra.get(j).getPespaniol().compareTo(aux.getPespaniol())<0){
                aux = palabra.get(j);
                k = j; 
            }
            palabra.set(k, palabra.get(i));    
            palabra.set(i, aux);
        }
    }
}

//Palabra
package diccionarioObj;

/**
 * @author Nadia
 * @version 0.2
 * Palabras para el diccionario con serialización de objetos
 */


public class Palabra implements java.io.Serializable {
	private String pingles;
	private String paleman;
	private String pespaniol;
	
	public Palabra () {
		
	}
	public Palabra(String pingles, String paleman, String pespaniol) {
		super();
		this.pingles = pingles;
		this.paleman = paleman;
		this.pespaniol = pespaniol;
	}
	
	public String getPingles() {
		return pingles;
	}
	public void setPingles(String pingles) {
		this.pingles = pingles;
	}
	public String getPaleman() {
		return paleman;
	}
	public void setPaleman(String paleman) {
		this.paleman = paleman;
	}
	public String getPespaniol() {
		return pespaniol;
	}
	public void setPespaniol(String pespaniol) {
		this.pespaniol = pespaniol;
	}
	
	public String toString() {
		return "Palabra [ingles=" + pingles + ", aleman=" + paleman + ", espaniol=" + pespaniol + "]";
	}
}
