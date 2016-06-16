``` java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;

public class ImageButton extends JFrame {

	ImageButton() {
		setTitle("image button");
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		
		Container c = getContentPane();
		c.setLayout(new FlowLayout());
		
		ImageIcon normalImage = new ImageIcon("./images/baby1.jpg");
		ImageIcon rollOverImg = new ImageIcon("./images/baby2.jpg");
		ImageIcon pressedImg = new ImageIcon("./images/baby3.png");
		JButton button = new JButton(normalImage);
		button.setRolloverIcon(rollOverImg);
		button.setPressedIcon(pressedImg);
		
		
		c.add(button);
		setSize(512,512);
		setVisible(true);
		
	}
	
	public static void main(String[] arg) {
		new ImageButton();
	}
}

```