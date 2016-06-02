``` java
import java.io.*;

public class FileInOutTest {
	
	public static void main(String[] arg) {
		
		try {
			FileOutputStream fout = new FileOutputStream("./test.out");
			for(int i=0; i<100; i++) {
				fout.write(i);
			}
			fout.close();
			
			FileInputStream fin = new FileInputStream("./test.out");
			int input;
			while( (input = fin.read()) != -1) {
				System.out.println(input);
			}
			fin.close();
		}
		catch(IOException e) {
			System.out.println("IO Error!");
		}
	}

}
```