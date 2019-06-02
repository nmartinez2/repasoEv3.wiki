```java
package fusion;

import java.io.*;
import java.util.*;

/**
 * @author Nadia
 * @version 0.2
 * Fusion de ficheros dat
 */

public class DataFu {
	static Scanner in = new Scanner (System.in);
	public static void main(String[] args) {
		String fi1 = "fichero1.dat";
		String fi2 = "fichero2.dat";
		String fi3 = "fichero3.dat";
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
				crearFDatos(fi1, 3);
				crearFDatos(fi2, 2);
			break;
			case 2:
				leerFDatos(fi1);
				leerFDatos(fi2);
			break;
			case 3:
				fusion(fi1, fi2, fi3);
			break;
			case 4:
				leerFDatos(fi3);
			break;
			default:
				System.out.println("Opción invalida.");
			break;
			}
		} while (opt!=0);
	}
	
	public static void crearFDatos(String fi, int cant) {
		try {
			FileOutputStream fos = new FileOutputStream(fi);
			DataOutputStream dos = new DataOutputStream(fos);
			System.out.println("Introduzca "+cant+" numeros");
			for (int i=0; i<cant; i++) {
				Long n = in.nextLong();
				dos.writeLong(n);
			}
			if (dos != null) {
				dos.close();
				fos.close();
			}
			dos.close();
		} catch (IOException e) {
			e.printStackTrace();
		}
		
	}
	
	public static void leerFDatos(String fi) {
		try {
			File f=null;
			FileInputStream fe = null;
			DataInputStream d = null;
			try {
				f=new File(fi);
				if (f.exists()) {
					fe=new FileInputStream(f);
					d=new DataInputStream(fe);
					Long s;
					while(true) {
						s=d.readLong();
						System.out.println(s);
						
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
				if (d != null) {
					d.close();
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
		DataInputStream das1 = null;
		DataInputStream das2 = null;
		DataOutputStream das3 = null;
		long n1 = -1, n2 = -1;
        boolean eof1 = false, eof2 = false;
        
		try {
			try {
				fis1 = new FileInputStream(f1);
				fis2 = new FileInputStream(f2);
				fis3 = new FileOutputStream(f3);
				das1 = new DataInputStream(fis1);
				das2 = new DataInputStream(fis2);
				das3 = new DataOutputStream(fis3);
				
				n1 = das1.readLong();
				n2 = das2.readLong();
				
	
				while (eof1 == false && eof2 == false) {
					if (n1<=n2) {
						das3.writeLong(n1);
						System.out.println(n1);
						try {
	                        n1 = das1.readLong();
	                    } catch (EOFException eofn1) {
	                        eof1 = true;
	                    }
					} else {
						das3.writeLong(n2);
						System.out.println(n2);
						try {
	                        n2 = das2.readLong();
	                    } catch (EOFException eofn2) {
	                        eof2 = true;
	                    }
					}
				}
				
				while (eof1 == false) {
					das3.writeLong(n1);
					System.out.println(n1);
					n1 = das1.readLong();
				}
				while (eof2 == false) {
					das3.writeLong(n2);
					System.out.println(n2);
					n2 = das2.readLong();
				}
				
			} catch (EOFException eof) {
	            System.out.println();
	            System.out.println("-------------------------------------");
	        } finally {
	            if (das1 != null) {
	                das1.close();
	            }
	            if (das2 != null) {
	                das2.close();
	            }
	            if (das3 != null) {
	                das3.close();
	            }
	            fis1.close();
	            fis2.close();
	            fis3.close();
	        }						
		} catch (IOException e) {
			e.printStackTrace();
		}
	}
}
