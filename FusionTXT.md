```java
package fusion;

import java.io.*;

/**
 * @author Nadia
 * @version 0.1
 * Fusion de ficheros txt
 */

public class Fusion {
	public static void main(String[] args) {
		
		File f1 = new File ("fichero1.txt");
		File f2 = new File ("fichero2.txt");
		File f3 = new File ("fichero3.txt");
		
		fusion(f1, f2, f3);
	}
	
	public static void fusion(File f1,File f2, File f3) {
		try {

			FileReader fr1 = new FileReader(f1);
			FileReader fr2 = new FileReader(f2);
			FileWriter fw3 = new FileWriter(f3);
			BufferedReader br1 = new BufferedReader(fr1);
			BufferedReader br2 = new BufferedReader(fr2);
			
			
			String s1, s2;
			int n1, n2;
			
			s1 = br1.readLine(); 
			s2 = br2.readLine();
			
			while (s1!=null && s2!=null) {
				n1 = Integer.parseInt(s1);
				n2 = Integer.parseInt(s2);
				if (n1<n2) {
					fw3.write(s1);
					System.out.println(s1);
					fw3.write("\r\n");
					s1 = br1.readLine(); 
				} else {
					fw3.write(s2);
					System.out.println(s2);
					fw3.write("\r\n");
					s2 = br2.readLine();
				}
			}
			while (s1!=null) {
				fw3.write(s1);
				System.out.println(s1);
				fw3.write("\r\n");
				s1 = br1.readLine(); 
			}
			while (s2!=null) {
				fw3.write(s2);
				System.out.println(s2);
				fw3.write("\r\n");
				s2 = br2.readLine();
			}
			
			fr1.close();
			fr2.close();
			fw3.close();
		} catch (IOException e) {
			e.printStackTrace();
		}
	}
}
