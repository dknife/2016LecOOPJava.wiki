``` java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;

public class checkboxes extends JFrame {

	checkboxes() {
		setTitle("image button");
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		
		Container c = getContentPane();
		c.setLayout(new FlowLayout());
		
		ImageIcon cherryImg = new ImageIcon("./images/cherry.png");
		ImageIcon checkCherryImg = new ImageIcon("./images/checkedCherry.png");
		
		JCheckBox apple = new JCheckBox("사과");
		JCheckBox pear = new JCheckBox("배", true);
		JCheckBox cherry = new JCheckBox("체리", cherryImg);
		cherry.setSelectedIcon(checkCherryImg);
		
		c.add(apple);
		c.add(pear);
		c.add(cherry);
		
		setSize(512,512);
		setVisible(true);
	}
	
	public static void main(String[] arg) {
		
		new checkboxes();
		
	}
}

```