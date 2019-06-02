```java
package fusion;

import java.io.*;
import java.util.*;

/**
 * @author Nadia
 * @version 0.3
 * Fusion de ficheros obj
 */

public class ObjFu {
	static Scanner in = new Scanner (System.in);
	public static void main(String[] args) {
		String fi1 = "fichero1.obj";
		String fi2 = "fichero2.obj";
		String fi3 = "fichero3.obj";
		int opt = 0;
		
		do {
			System.out.println("====MENU====");
			System.out.println("1. Crear ficheros");
			System.out.println("2. Leer ficheros");
			System.out.println("3. Fusionar ficheros");
			System.out.println("4. Leer fichero fusionado");
			System.out.println("0. Salir");
			System.out.println("\nEscriba una opción:");
			opt = in.nextInt();
			
			switch (opt)  {
			case 0:
				System.out.println("Ha salido del programa");
			break;
			case 1:
				crearFObj(fi1, 3);
				crearFObj(fi2, 2);
			break;
			case 2:
				leerFObj(fi1);
				leerFObj(fi2);
			break;
			case 3:
				fusion(fi1, fi2, fi3);
			break;
			case 4:
				leerFObj(fi3);
			break;
			default:
				System.out.println("Opción invalida.");
			break;
			}
		} while (opt!=0);
	}
	
	public static void crearFObj(String fi, int cant) {
		try {
			FileOutputStream fos = new FileOutputStream(fi);
			ObjectOutputStream oos = new ObjectOutputStream(fos);
			System.out.println("Introduzca "+cant+" numeros");
			for (int i=0; i<cant; i++) {
				int n = in.nextInt();
				Numero num = new Numero(n);
				oos.writeObject(num);
				System.out.println(num.getNum());
			}
			oos.close();
			fos.close();
		} catch (IOException e) {
			e.printStackTrace();
		}
		
	}
	
	public static void leerFObj(String fi) {
		try {
			File f=null;
			FileInputStream fe = null;
			ObjectInputStream ois = null;
			try {
				f=new File(fi);
				if (f.exists()) {
					fe=new FileInputStream(f);
					ois=new ObjectInputStream(fe);
					Numero num2;
					while(true) {
						num2=(Numero) ois.readObject();
						System.out.println(num2.getNum());
					}
				}
			} catch (EOFException eof) {
				System.out.println(" --------------------");
			} catch (FileNotFoundException fnf) {
				System.out.println("Fichero no encontrado "+fnf);
			} catch (IOException e) {
				System.out.println("Se ha producido una IOException");
				e.printStackTrace();
			} catch (Throwable e) {
				System.out.println("Error de programa: "+e);
				e.printStackTrace();
			} finally {
				if (ois != null) {
					ois.close();
					fe.close();
				}
			}
		} catch (IOException e) {
			e.printStackTrace();
		}
	}

	public static void fusion(String f1, String f2, String f3) {
		FileInputStream fis1 = null;
		FileInputStream fis2 = null;
		FileOutputStream fis3 = null;
		ObjectInputStream ois1 = null;
		ObjectInputStream ois2 = null;
		ObjectOutputStream oos3 = null;
		
        boolean eof1 = false, eof2 = false;
        
        Numero n1 = new Numero();
        Numero n2 = new Numero();
        
		try {
			try {
				fis1 = new FileInputStream(f1);
				fis2 = new FileInputStream(f2);
				fis3 = new FileOutputStream(f3);
				ois1 = new ObjectInputStream(fis1);
				ois2 = new ObjectInputStream(fis2);
				oos3 = new ObjectOutputStream(fis3);
				
				n1 = (Numero) ois1.readObject();
				n2 = (Numero) ois2.readObject();
				
	
				while (eof1 == false && eof2 == false) {
					if (n1.getNum()<=n2.getNum()) {
						oos3.writeObject(n1);
						System.out.println(n1.getNum());
						try {
	                        n1 = (Numero) ois1.readObject();
	                    } catch (EOFException eofn1) {
	                        eof1 = true;
	                    }
					} else {
						oos3.writeObject(n2);
						System.out.println(n2.getNum());
						try {
	                        n2 = (Numero) ois2.readObject();
	                    } catch (EOFException eofn2) {
	                        eof2 = true;
	                    }
					}
				}
				
				while (eof1 == false) {
					oos3.writeObject(n1);
					System.out.println(n1.getNum());
					n1 = (Numero) ois1.readObject();
				}
				while (eof2 == false) {
					oos3.writeObject(n2);
					System.out.println(n2.getNum());
					n2 = (Numero) ois2.readObject();
				}
				
			} catch (EOFException eof) {
	            System.out.println();
	            System.out.println("-------------------------------------");
	        } finally {
	            if (ois1 != null) {
	                ois1.close();
	            }
	            if (ois2 != null) {
	            	ois2.close();
	            }
	            if (oos3 != null) {
	            	oos3.close();
	            }
	            fis1.close();
	            fis2.close();
	            fis3.close();
	        }						
		} catch (IOException e) {
			e.printStackTrace();
		} catch (ClassNotFoundException e) {
            e.printStackTrace();
        }
	}
}

//OBJ Numero

package fusion;

public class Numero implements java.io.Serializable {
	int num;

	public Numero() {
		
	}
	
	public Numero(int num) {
		super();
		this.num = num;
	}

	public int getNum() {
		return num;
	}

	public void setNum(int num) {
		this.num = num;
	}
}
