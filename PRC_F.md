```java
package prc_fich;

import java.io.*;
import java.util.*;

/**
 * @author Nadia, Vero, Dani, Javi
 * @version 0.3
 */

public class Practica {
	public static void main(String[] args) {
		String fArt = "articulos.dat";

		crearFDatos(fArt);
		actualizar(fArt);
	}

	public static void crearFDatos(String fi) {
		try {
			FileOutputStream fos = new FileOutputStream(fi);
			DataOutputStream dos = new DataOutputStream(fos);
			
			dos.writeInt(1);
			dos.writeInt(2);
			dos.writeUTF("Rojo");
			dos.writeDouble(17.2);
			dos.writeInt(100);
			
	        dos.writeInt(2);
	        dos.writeInt(3);
	        dos.writeUTF("Verde");
	        dos.writeDouble(24.7);
	        dos.writeInt(100);
	        
	        dos.writeInt(3);
	        dos.writeInt(4);
	        dos.writeUTF("Azul");
	        dos.writeDouble(21.1);
	        dos.writeInt(100);
	        
	        dos.writeInt(4);
	        dos.writeInt(5);
	        dos.writeUTF("Amarillo");
	        dos.writeDouble(12.4);
	        dos.writeInt(100);
	        
	        dos.writeInt(5);
	        dos.writeInt(6);
	        dos.writeUTF("Negro");
	        dos.writeDouble(26.5);
	        dos.writeInt(100);
	        
			dos.close();
			fos.close();
			
		} catch (FileNotFoundException fnf) {
            fnf.printStackTrace();
        } catch (IOException e) {
            e.printStackTrace();
        }
	}
	
	public static void actualizar(String f) {
		 try {
	            FileInputStream fis = new FileInputStream(f);
	            DataInputStream dis = new DataInputStream(fis);

	            File fax = new File("ventas.txt");
	            FileReader fr = new FileReader(fax);
	            BufferedReader br = new BufferedReader(fr);

	            File fnew = new File("articulosActualizados.dat");
	            FileOutputStream fos = new FileOutputStream(fnew);
	            DataOutputStream dos = new DataOutputStream(fos);

	            int[] v = new int[8];
	            int codArt;
	            int seccion;
	            String aux, texto = null;
	            String descripcion;
	            double precio;
	            int existencias;

	            //ventas
	            try {
	                texto = br.readLine();
	                if (texto != null) {
	                    obtenerTokens(v, texto);
	                }
	            } catch (IOException ex) {
	                ex.printStackTrace();
	            }
	            try {
	                while (true) {
	                    //articulos
	                    codArt = dis.readInt();
	                    seccion = dis.readInt();
	                    descripcion = dis.readUTF();
	                    precio = dis.readDouble();
	                    existencias = dis.readInt();
	                    if (texto != null && codArt == v[0]) {
	                        existencias -= (v[1] + v[2] + v[3] + v[4] + v[5] + v[6] + v[7]);
	                        StringTokenizer tokens = new StringTokenizer(" ");
	                        texto = br.readLine();
	                        if (texto != null) {
	                            obtenerTokens(v, texto);
	                        }

	                    }
	                    System.out.println("----------");
	                    System.out.println(codArt);
	                    System.out.println(seccion);
	                    System.out.println(descripcion);
	                    System.out.println(precio);
	                    System.out.println(existencias);
	                    System.out.println("----------");
	                    dos.writeInt(codArt);
	                    dos.writeInt(seccion);
	                    dos.writeUTF(descripcion);
	                    dos.writeDouble(precio);
	                    dos.writeInt(existencias);

	                }

	            } catch (EOFException eof) {
	            }
	            dos.close();
	            fos.close();
	            br.close();
	            fis.close();
	            dis.close();
	            fr.close();
	        } catch (FileNotFoundException fnf) {
	            fnf.printStackTrace();
	        } catch (IOException ex) {
	            ex.printStackTrace();
	        }
	}
	
	public static void obtenerTokens(int[] v, String texto) {
       StringTokenizer tokens = new StringTokenizer(texto);
       v[0] = Integer.parseInt(tokens.nextToken());
       v[1] = Integer.parseInt(tokens.nextToken());
       v[2] = Integer.parseInt(tokens.nextToken());
       v[3] = Integer.parseInt(tokens.nextToken());
       v[4] = Integer.parseInt(tokens.nextToken());
       v[5] = Integer.parseInt(tokens.nextToken());
       v[6] = Integer.parseInt(tokens.nextToken());
       v[7] = Integer.parseInt(tokens.nextToken());
   }
}
