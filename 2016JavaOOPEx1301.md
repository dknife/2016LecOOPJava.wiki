``` java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;

public class LabelExample extends JFrame {
	
	LabelExample() {
		setTitle("Label Example");
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		
		// content pane
		Container c = getContentPane();
		c.setLayout(new FlowLayout());
		
		// label creation
		JLabel label1 = new JLabel("레이블을 달아라");
		ImageIcon myImg = new ImageIcon("./images/flowers.jpg");
		JLabel label2 = new JLabel(myImg);
		
		ImageIcon phoneIcon = new ImageIcon("./images/phone.png");
		JLabel label3 = new JLabel("전화하세요", phoneIcon, SwingConstants.CENTER);
		
		// add labels to the content pane
		c.add(label1);
		c.add(label2);
		c.add(label3);
		
		
		setSize(400,600);
		setVisible(true);
		
	}
	
	public static void main(String[] argv) {
		new LabelExample();
	}

}

```