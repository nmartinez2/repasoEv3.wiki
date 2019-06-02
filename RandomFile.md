```java
//Convierte el caracter en la posición pos en mayus.
package accesoDir;

import java.io.FileNotFoundException;
import java.io.RandomAccessFile;

/**
 * @author Nadia
 * @version 1
 * Convierte el caracter en la posición pos en mayus.
 */

public class RandomFIle {
	public static void main(String[] args) {
		//La variable 'pos' indicará la posición del puntero del fichero,
		// señalando el lugar donde se leerá o escribirá
		int pos = 12;
		String nombreFichero = "prueba.txt";
		RandomAccessFile raf = null;
		try {
		    //Se abre el fichero para permitir lectura y escritura
			raf = new RandomAccessFile(nombreFichero,"rw");
			//Obtener el tamaño del fichero
			long tamaño = raf.length();
			//Posicionar el puntero del fichero en la posición indicada
			raf.seek(pos);
			//Comprobar si se intenta posicionar el puntero más allá
			// del tamaño del fichero
			if(raf.getFilePointer()<tamaño) {
				//Leer un carácter y avanzar puntero al siguiente carácter
				//Los caracteres leídos se toman de tipo entero
				int caract = raf.read();
				//Retroceder una posición para volver a la posición anterior
				raf.seek(raf.getFilePointer()-1);
				//Escribir el carácter leído convertido a mayúsculas
				raf.write(Character.toUpperCase(caract));
			}
		} catch (FileNotFoundException e) {
			System.out.println("Error: Fichero no encontrado");
			System.out.println(e.getMessage());
		} catch(Exception e) {
			System.out.println("Error de lectura/escritura en el fichero");
			System.out.println(e.getMessage());
		} finally {
			try {
				if(raf != null)
				raf.close();
			} catch (Exception e) {
				System.out.println("Error al cerrar el fichero");
				System.out.println(e.getMessage());
			}
		}
	}
}
//Convierte la primera letra de cada palabra, excepto la primera palabra, en mayus.
package accesoDir;

import java.io.FileNotFoundException;
import java.io.RandomAccessFile;

/**
 * @author Nadia
 * @version 2
 * Convierte la primera letra de cada palabra, excepto la primera palabra, en mayus.
 */

public class Ejemplo2 {
	public static void main(String[] args) {
		int pos = 0;
		String nombreFichero = "prueba.txt";
		RandomAccessFile raf = null;
		try {
			//lectura y escritura
			raf = new RandomAccessFile(nombreFichero,"rw");
			long tamaño = raf.length();
			Character unaLetra;
			int caract;
			boolean espacio = true;
			if(raf.getFilePointer()<tamaño) {
				for(int i=pos;i<raf.length()-1;i++) {
					raf.seek(i);
					caract = raf.read();
					raf.seek(raf.getFilePointer()-1);
					unaLetra = (char) caract;
					if(espacio == true) {
						unaLetra = Character.toUpperCase(unaLetra);
						raf.write(unaLetra);
						espacio = false;
					}
					if(unaLetra ==' ' || unaLetra =='\n')
						espacio = true;
				}
			}
		} catch (FileNotFoundException e) {
			System.out.println("Error: Fichero no encontrado");
			System.out.println(e.getMessage());
		} catch(Exception e) {
			System.out.println("Error de lectura/escritura en el fichero");
			System.out.println(e.getMessage());
		} finally {
			try {
				if(raf != null)
				raf.close();
			} catch (Exception e) {
				System.out.println("Error al cerrar el fichero");
				System.out.println(e.getMessage());
			}
		}
	}
}
//Crea un fichero y lo rellena con doubles, modificando el value 5, que equivale al sexto double
package accesoDir;

import java.io.FileNotFoundException;
import java.io.RandomAccessFile;

/**
 * @author Nadia
 * @version 3
 * Crea un fichero y lo rellena con doubles, modificando el value 5, que equivale al sexto double
 */

public class Ejemplo3 {
	public static void main(String[] args) {
		String nombreFichero = "rtest.dat";
		RandomAccessFile rf = null;
		try {
			// throws IOException
			// acceso de lectura/escritura
			rf = new RandomAccessFile(nombreFichero, "rw");
			for(int i = 0; i < 10; i++)
				rf.writeDouble(i*1.00);
			rf.close();
			rf = new RandomAccessFile(nombreFichero, "rw");
			rf.seek(5*8); // salta 5 doubles (8 bytes cada uno)
			rf.writeDouble(47.00); // modifica el sexto double
			rf.close();
			// acceso de sólo lectura
			rf = new RandomAccessFile(nombreFichero, "r");
			for(int i = 0; i < 10; i++)
				System.out.println( "Value " + i + ": " + rf.readDouble());
			rf.close();
		} catch (FileNotFoundException e) {
			System.out.println("Error: Fichero no encontrado");
			System.out.println(e.getMessage());
		} catch(Exception e) {
			System.out.println("Error de lectura/escritura en el fichero");
			System.out.println(e.getMessage());
		} finally {
			try {
				if(rf != null)
				rf.close();
			} catch (Exception e) {
				System.out.println("Error al cerrar el fichero");
				System.out.println(e.getMessage());
			}
		}
	}
}
