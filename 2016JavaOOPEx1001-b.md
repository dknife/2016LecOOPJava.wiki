``` java

import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;

public class FileInOutTest {
	
	public static void main(String[] arg) {
		
		try {
			FileOutputStream fout = new FileOutputStream("./test.out");
			for(int i=0; i<1024; i++) {	
				fout.write(i); 
				fout.write(i>>8); 
				fout.write(i>>16); 
				fout.write(i>>24);
			}
			fout.close();
			
			FileInputStream fin = new FileInputStream("./test.out");
			int input;
			while( (input = fin.read()) != -1) {
				int value = 0;
				value += input;
				value += fin.read()<<8;
				value += fin.read()<<16;
				value += fin.read()<<24;
				
				System.out.println(value);
			}
			fin.close();
		}
		catch(IOException e) {
			System.out.println("IO Error!");
		}
	}

}

```