```java
//Articulo

/**
 * @author Nadia
 * @version 0.1
 * @param cod
 * Codigo de articulo
 * @param seccion
 * Sección de articulos
 * @param descript
 * Nombre del articulo
 * @param precio
 * Precio del articulo
 * @param existencias 
 * Existencias del articulo
 */

public class Articulo implements java.io.Serializable {
	//Atrib
	private int cod;
	private int seccion;
	private String descript;
	private double precio;
	private int existencias;
	
	//Construct
	public Articulo() {
		
	}
	
	public Articulo(int cod, int seccion, String descript, double precio, int existencias) {
		super();
		this.cod = cod;
		this.seccion = seccion;
		this.descript = descript;
		this.precio = precio;
		this.existencias = existencias;
	}
	
	//Method
	public int getCod() {
		return cod;
	}

	public void setCod(int cod) {
		this.cod = cod;
	}

	public int getSeccion() {
		return seccion;
	}

	public void setSeccion(int seccion) {
		this.seccion = seccion;
	}

	public String getDescript() {
		return descript;
	}

	public void setDescript(String descript) {
		this.descript = descript;
	}

	public double getPrecio() {
		return precio;
	}

	public void setPrecio(double precio) {
		this.precio = precio;
	}

	public int getExistencias() {
		return existencias;
	}

	public void setExistencias(int existencias) {
		this.existencias = existencias;
	}

	@Override
	public String toString() {
		return "Articulo [cod=" + cod + ", seccion=" + seccion + ", descript=" + descript + ", precio=" + precio
				+ ", existencias=" + existencias + "]";
	}
}
//T1
import java.io.*;
import java.util.*;

/**
 * @author Nadia, Vero, Dani
 * @version 0.4
 * Generar, a partir de un fichero txt, un fichero binario y uno de objetos.
 */

public class Practica {
	public static void main(String[] args) {
		String TxtArt = "articulos.txt";
		String BinArt = "articulos.bin";
		String ObjArt = "articulos.obj";
		
		crearFDatos(TxtArt, BinArt, ObjArt);
	}
	
	public static void crearFDatos(String fi, String fi2, String fi3) {
		try {
			FileReader fr = new FileReader(fi);
			BufferedReader br = new BufferedReader(fr);
			FileOutputStream fos = new FileOutputStream(fi2);
			DataOutputStream dos = new DataOutputStream(fos);
			FileOutputStream fos2 = new FileOutputStream(fi3);
			ObjectOutputStream oos = new ObjectOutputStream(fos);  

			String texto = "";
			int cod, seccion, existencias;
			String descript;
			double precio;
			
			while ((texto = br.readLine())!= null) {
				StringTokenizer tokens = new StringTokenizer(texto, "|");
				cod = Integer.parseInt(tokens.nextToken());
				seccion = Integer.parseInt(tokens.nextToken());
				descript = tokens.nextToken();
				precio = Double.parseDouble(tokens.nextToken());
				existencias = Integer.parseInt(tokens.nextToken());
				
				//ART Bin
				dos.writeInt(cod);
				dos.writeInt(seccion);
				dos.writeUTF(descript);
				dos.writeDouble(precio);
				dos.writeInt(existencias);
				
				//ART Obj
				Articulo art = new Articulo(cod, seccion, descript, precio, existencias);
				oos.writeObject(art);
			}
            oos.close();
			dos.close();
			fos2.close();
			fos.close();
			fr.close();
			br.close();
			
		} catch (FileNotFoundException fnf) {
            fnf.printStackTrace();
        } catch (IOException e) {
            e.printStackTrace();
        }
	}
}
//T2
import java.io.*;
import java.util.*;

/**
 * @author Nadia, Vero, Dani
 * @version 0.1
 * Lee el fichero A y guarda la información del mismo, 
 * alterando palabra, en el fichero B.
 */

public class Tarea2 {
	public static void main(String[] args) {
		String fi = "fichero.txt";
		alterar(fi);
	}

	public static void alterar(String fi) {
		
		File fremizclao = new File("ficheroAlter.txt");
		try {
			BufferedReader lec1 = new BufferedReader (new FileReader(fi));
			BufferedWriter writermezclao = new BufferedWriter(new FileWriter(fremizclao));
			String s1 = lec1.readLine();
			while(s1!=null) {
				StringTokenizer stmezclao = new StringTokenizer(s1);
				while(stmezclao.hasMoreTokens()) {
					String aux = "", aux3 = "";
					aux = stmezclao.nextToken();
					StringBuffer s1b = new StringBuffer(aux);
					for(int i = 1; i< aux.length()-1;i++) {
						char aux2 = aux.charAt(i);
						int pos = (int)(Math.random()*(aux.length()-2)+1);
						s1b.setCharAt(i, aux.charAt(pos));
						s1b.setCharAt(pos, aux2);
			
			
					}
					writermezclao.write(s1b+" ");
					System.out.println(s1b);
				}
				s1=lec1.readLine();
	
			}

		writermezclao.close();
		lec1.close();
		}catch(IOException e) {
		e.printStackTrace();
		}

		}
}

//T3
import java.util.*;
import java.io.*;

/**
 * @author Nadia, Vero, Dani
 * @version 0.1
 * Inventario de articulos desde archivo obj.
 */

public class Tarea3 {
	static Scanner in = new Scanner (System.in);
	public static void main(String[] args) {
		ArrayList<Articulo> stock = new ArrayList<Articulo> ();
		int opt = 0, pos, cod, seccion, existencias;
		String descript, aux1;
		double precio;
		
		leer(stock);
		
		do {
			System.out.println("*----- Menu -----*");
			System.out.println("1. Insertar producto.");
			System.out.println("2. Eliminar producto.");
			System.out.println("3. Listar productos.");
			System.out.println("4. Mostrar un producto concreto, introduciendo su nombre");
			System.out.println("0. Salir.");
			System.out.println("\nEscriba una opción:");
			opt = in.nextInt();
			
			switch (opt) {
			case 1:
				System.out.println("Código");
				cod = in.nextInt();
				
				boolean encontrado=false;
				for (int i=0; i<stock.size(); i++) {
					if(stock.get(i).getCod() == cod) {
						System.out.println("Codigo de producto duplicado");
						encontrado=true;
					}
				} 
				
				if (encontrado==false) {
					System.out.println("Sección");
					seccion = in.nextInt();
					System.out.println("Nombre");
					descript = in.next();
					System.out.println("Precio");
					precio = in.nextDouble();
					System.out.println("Existencias");
					existencias = in.nextInt();
					Articulo art = new Articulo(cod, seccion, descript, precio, existencias);
					stock.add(art);
				}
				guardar(stock);
			break;
			case 2:
				boolean eliminado = false;
				System.out.println("Introduzca un Codigo");
				int aux = in.nextInt();
				for (int i=0; i<stock.size(); i++) {
					if(stock.get(i).getCod()==aux) {
						stock.remove(i);
						 eliminado = true;
						break;
					}
				}
				if(eliminado == false) {
					 System.out.println("Producto no encontrado");
				}
				guardar(stock);
			break;
			case 3:
				Iterator it = stock.iterator();
				while (it.hasNext()) {
					System.out.println(it.next());
				}
				contadorSeccion(stock);
			break;
			case 4:
				System.out.println("Introduzca un Nombre");
				aux1 = in.next();
				for (int i=0; i<stock.size(); i++) {
					if(stock.get(i).getDescript().equals(aux1)) {
						System.out.println(stock.get(i));
					}
				}
			break;
			}
		} while (opt!=0);
		
	}
	public static void leer(ArrayList<Articulo> stock) {
		try {
			File f = null;
			FileInputStream fis = null;
			ObjectInputStream ois = null;
			try {
				f = new File ("articulos.obj");
				if (f.exists()) {
					fis = new FileInputStream(f);
					ois = new ObjectInputStream(fis);
					while (true) {
						Articulo viejo = (Articulo) ois.readObject();
						stock.add(viejo);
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
	
	public static void contadorSeccion(ArrayList<Articulo> stock) {
		try {
			File f = null;
			ArrayList <Integer> contadores = new ArrayList <Integer>();
			int contador = 0;
			FileInputStream fis = null;
			ObjectInputStream ois = null;
			try {
				System.out.println("Introduce el numero de la seccion que quieres consultar ");
				 int opt = in.nextInt();
				 Double pr = 0.0;
				 f = new File ("articulos.obj");
				 if (f.exists()) {
					 fis = new FileInputStream(f);
					 ois = new ObjectInputStream(fis);
					 for (int i = 0; i<stock.size();i++) {
						 if(stock.get(i).getSeccion()==opt) {
						 contador++;
						 pr+=stock.get(i).getPrecio()*stock.get(i).getExistencias();
						 }
					 }
					 contadores.add(contador);
					 Iterator it = contadores.iterator();
					 while (it.hasNext()) {
						 System.out.println( "La cantidad de productos en la seccion "+opt +" son "+it.next()+" Y el precio total es "+ pr+" €");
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
	
	public static void guardar(ArrayList<Articulo> stock) {
		try {
			FileOutputStream fos = new FileOutputStream("articulos.obj");
			ObjectOutputStream oos = new ObjectOutputStream(fos);  

			for (int i=0; i<stock.size(); i++) {
				oos.writeObject(stock.get(i));
			}
			oos.close();
			fos.close();
		} catch (IOException e) {
			e.printStackTrace();
		}
	}
}
