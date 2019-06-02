```java
//Disco
package ej1;

public class Disco {
	private String fabricante;
	private long nSerie;
	
	public Disco(String fabricante, long nSerie) {
		super();
		this.fabricante = fabricante;
		this.nSerie = nSerie;
	}
	
	public String imprimirF () {
		return fabricante;
	}
	public long imprimirN () {
		return nSerie;
	}	
}
//DiscoDatos
package ej1;

public class DiscoDatos extends Disco {
	private int capacidad;
	private String tipo;
	
	public DiscoDatos(String fabricante, long nSerie, int capacidad) {
		super(fabricante, nSerie);
		this.capacidad = capacidad;
	}

	public int imprimirC () {
		return capacidad;
	}

	
}
//DiscoDuro
package ej1;

public class DiscoDuro extends DiscoDatos{
	private String interfaz;
	private int revl;
	
	public DiscoDuro(String fabricante, long nSerie, int capacidad, String interfaz, int revl) {
		super(fabricante, nSerie, capacidad);
		this.interfaz=interfaz;
		this.revl=revl;
	}
	
	public String imprimirI() {
		return interfaz;
	}

	public int imprimirR() {
		return revl;
	}
}
//Main
package ej1;

public class DDMain {
	public static void main(String[] args) {
		Disco d;
		d = new DiscoDatos("maxell", 1234567, 650);
		d.imprimirN();
		d.imprimirF();
		DiscoDatos dd;
		dd = new DiscoDuro("Seagate", 987654321, 200, "SCSI", 7200);
		dd.imprimirF();
		dd.imprimirN();
		dd.imprimirC();
		((DiscoDuro) dd).imprimirI();
		((DiscoDuro) dd).imprimirR();
	}
}
