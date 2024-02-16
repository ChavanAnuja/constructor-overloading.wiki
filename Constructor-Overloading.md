## What is Constructor OverLoading?

* A Class having the same method names but having different no of parameters or type of parameters.
* A Constructor is called depending upon the number and type of parameter/argument passed to it.
* Multiple constructors for a class, each with a different number or type of parameters.


## Why we use Constructor Overloading?
* Construction overloading provides the initiation of the object of a specific class.

## Advantages:
1.Code Reusability
2.Improves Readability
3.Increased Flexibility
4.Default Parameter Values

## Examples:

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
Output:
      Shape has Width:5 and height:5
      Shape has Width:8 and height:4
