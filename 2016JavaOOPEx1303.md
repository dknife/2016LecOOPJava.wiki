``` java
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
import javax.swing.event.*;

public class checkboxes extends JFrame {

	int sum = 500;
	JCheckBox apple;
	JCheckBox pear;
	JCheckBox cherry;
	JLabel sumLabel;
	
	checkboxes() {
		setTitle("image button");
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		
		Container c = getContentPane();
		c.setLayout(new FlowLayout());
		
		ImageIcon cherryImg = new ImageIcon("./images/cherry.png");
		ImageIcon checkCherryImg = new ImageIcon("./images/checkedCherry.png");
	
		JLabel label = new JLabel("사과 100원, 배 500원, 체리 2000원: 선택하세요.");
		sumLabel = new JLabel("모두 500원입니다.");
				
		apple = new JCheckBox("사과");
		pear = new JCheckBox("배", true);
		cherry = new JCheckBox("체리", cherryImg);
		cherry.setSelectedIcon(checkCherryImg);
		
		apple.addItemListener(new MyItemListener());
		pear.addItemListener(new MyItemListener());
		cherry.addItemListener(new MyItemListener());
		
		c.add(label);
		c.add(apple);
		c.add(pear);
		c.add(cherry);
		c.add(sumLabel);
		
		setSize(512,512);
		setVisible(true);
	}

	
	public static void main(String[] arg) {
		new checkboxes();
	}
	
	class MyItemListener implements ItemListener {
		public void itemStateChanged(ItemEvent e) {
			if(e.getStateChange() == ItemEvent.SELECTED) {
				if(e.getItem()==apple) sum+=100;
				else if(e.getItem()==pear) sum+=500;
				else if(e.getItem()==cherry) sum+=2000;
			}
			else {
				if(e.getItem()==apple) sum-=100;
				else if(e.getItem()==pear) sum-=500;
				else if(e.getItem()==cherry) sum-=2000;				
			}
			sumLabel.setText("모두 "+sum+"원입니다");
		}
	}
}
```