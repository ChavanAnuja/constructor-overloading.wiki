What is Constructor OverLoading?





Advantages:
1.Code Reusability
2.Improves Readability
3.Increased Flexibility
4.Default Parameter Values

Examples:

public class Shape {
	private int width;
	private int height;
 public Shape(int width,int height)
 {      this.width=width;
	this.height=height;
 }
 public Shape(int side)
 {      this.width=side;
	this.height=side;
 }
 public void draw()
 {
    System.out.println("Shape has Width:"+ width +"and height:"+ height);
 } 
	
 public static void main(String[] args)
 {      Shape circle=new Shape(5);
	Shape rectangle = new Shape(8,4);
	
        circle.draw();
	rectangle.draw();
}
}