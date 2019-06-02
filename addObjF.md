```java
//Main
package AddObjToFile;

import java.io.*;

import ejemplo.Amigo;

public class addAmigos {
	public static void main(String[] args) {
		String [] amigos = {"Juan", "Maria", "Pepe", "Manuela", "Antonio", "Carmen"};
		long [] tel = {666555444, 666111222, 666333777, 666888999, 666000222, 666999777};
		
		escribirAmigos(amigos, tel, "amigos.txt");
		aniadirAmigos("amigos.txt");
		leerAmigos("amigos.txt");		
	}
	
	public static void escribirAmigos(String [] amigos, long [] tel, String fichero) {
		try {
			FileOutputStream fs = new FileOutputStream(fichero);
			ObjectOutputStream os = new ObjectOutputStream(fs);
			
			for (int i=0; i<amigos.length; i++) {
				Amigo a = new Amigo(amigos [i], tel[i]);
				os.writeObject(a);
			}
			
			if (os != null) {
				os.close();
				fs.close();
			}
		} catch (IOException e) {
			e.printStackTrace();
		}
	}
	
	public static void leerAmigos(String fichero) {
		try {
			File f=null;
			FileInputStream fe = null;
			ObjectInputStream ois = null;
			try {
				f=new File(fichero);
				if (f.exists()) {
					fe=new FileInputStream(f);
					ois=new ObjectInputStream(fe);
					while(true) {
						Amigo a = null;
						a = (Amigo) ois.readObject();
						a.print();
					}
				}
			} catch (EOFException eof) {
				System.out.println("--------------------------");
			} catch (FileNotFoundException fnf) {
				System.out.println("Fichero no encontrado "+fnf);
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
	
	public static void aniadirAmigos(String fichero) {
		try {
			MyObjectOutputStream myos = new MyObjectOutputStream(new FileOutputStream(fichero, true));
			Amigo p = new Amigo("Manolo", 666121212);
			myos.writeUnshared(p);
		} catch (Exception e) {
			e.printStackTrace();
		}
	}
}
//Amigo
package AddObjToFile;

public class Amigo implements java.io.Serializable {
	private String nombre;
	private long tel;
	
	public Amigo(String nombre, long tel) {
		this.nombre = nombre;
		this.tel = tel;
	}
	
	public void print () {
		System.out.println(nombre+" -> "+tel);
	}
}

//MyObj
package AddObjToFile;
import java.io.*;

/*
 * @author Nadia
 * Redefinir clase ObjectOutputStream para que no escriba una 
 * cabecera al principio del Stream (al agregar datos a un 
 * fichero previamente creado)
 * */

public class MyObjectOutputStream extends ObjectOutputStream {

	public MyObjectOutputStream(OutputStream out) throws IOException  {
		super(out);
	}

	public MyObjectOutputStream() throws IOException, SecurityException {
		super();
	}
	
	protected void writeStreamHeader() throws IOException {
		
	}
	
}
