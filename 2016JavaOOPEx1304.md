``` java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;


public class RadioButtons extends JFrame {
	
	JLabel label;
	
	RadioButtons() {
		setTitle("radio button");
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		
		Container c = getContentPane();
		c.setLayout(new FlowLayout());
		
		ButtonGroup group = new ButtonGroup();
		JRadioButton apple = new JRadioButton("apple", true);
		JRadioButton pear = new JRadioButton("pear");
		JRadioButton cherry = new JRadioButton("cherry");
		label = new JLabel("You selected apple");
		
		apple.addItemListener(new MyItemListener());
		pear.addItemListener(new MyItemListener());
		cherry.addItemListener(new MyItemListener());
		
		group.add(apple);
		group.add(pear);
		group.add(cherry);
		
		c.add(apple);
		c.add(pear);
		c.add(cherry);
		c.add(label);
		
		setSize(512,512);
		setVisible(true);
	}

	
	public static void main(String[] arg) {
		new RadioButtons();
	}
	
	class MyItemListener implements ItemListener {
		public void itemStateChanged(ItemEvent e) {
			if(e.getStateChange() == ItemEvent.SELECTED) {
				label.setText(" Yout selected "+ 
							((JRadioButton) e.getItem()).getText());
			}
		}
	}

}

```