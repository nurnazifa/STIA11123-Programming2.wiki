# Example:

### Student Class

```java
public class Student{
    private int matric;
    private String name;

    public Student(int x){
        System.out.println("Hello Constructor " + x);
    }

    public void setMatric(int matric){
        this.matric = matric;
    }

    public int getMatric(){
        return matric;
    }

    public void setName(String name){
        this.name = name;
    }

    public String getName(){
        return name;
    }
}
```

### App Class

```java
public class App{
    public static void main(String[] args) {
        Student s1 = new Student(77);
        s1.setName("Nazifa");
        System.out.println(s1.getName());
    }
}
```

### Output:
> Hello Constructor 77  
Nazifa

# Default Constructor Method:

### Student Class

```java
public class Student{

    // Attributes/data
    private String name;
    private int matricNo;
    private double mark;
        
    //Member method 
    public String computeGrade(){
        String grade;
        if (mark>50){
            grade = "Pass";
        }
         else {
            grade = "Fail" ;
        }  
        return grade;  
    }

    public void setName(String newName){
        name = newName; 
    }

    public String getName(){
        return name;
    }

    public void setMatric(int newMatric){
        matricNo = newMatric;
    }

    public int getMatric(){
        return matricNo;
    }

    public void setMark(double newMark){
        mark = newMark;
    }

    public double getMark (){
        return mark;
    }
}
```

### App Class

```java
public class App{
        public static void main(String[] args) {
       
        //Default constructor method 
        // Student takdak error sbb dah ada class and dah defined 
         Student s1 = new Student();
         Student s2 = new Student ();

         //set the value to the variable 
         s1.setName("Ahmad");
         s1.setMatric(123456);
         s1.setMark(75);

         s2.setName("Aqilah");
         s2.setMatric(123123);
         s2.setMark(49);

         System.out.println("Student 1");
         System.out.println("Name: " + s1.getName());
         System.out.println("Matric: " + s1.getMatric());
         System.out.println("Mark: " + s1.getMark());
         System.out.println("Grade: " + s1.computeGrade());

         System.out.println("===================");

         System.out.println("Student 2");
         System.out.println("Name: " + s2.getName());
         System.out.println("Matric: " + s2.getMatric());
         System.out.println("Mark: " + s2.getMark());
         System.out.println("Grade: " + s2.computeGrade());
    }
}
```

### Output:
>Student 1  
Name: Ahmad  
Matric: 123456  
Mark: 75.0  
Grade: Pass  
===================  
Student 2  
Name: Aqilah  
Matric: 123123  
Mark: 49.0  
Grade: Fail  

# Defined Constructor Method:

### Student Class

```java
public class Student{

    // Attributes/data
    private String name;
    private int matricNo;
    private double mark;
    

    //Constuctor Method
    Student (String name, int matricNo, double mark){
        this.name = name;
        this.matricNo = matricNo;
        this.mark = mark;
    }

    //Member method
    public String computeGrade(){
        String grade;
        if (mark>50){
            grade = "Pass";
        }
         else {
            grade = "Fail" ;
        }  
        return grade;  
    }

    public void setName(String newName){
        name = newName; 
    }

    public String getName(){
        return name;
    }

    public void setMatric(int newMatric){
        matricNo = newMatric;
    }

    public int getMatric(){
        return matricNo;
    }

    public void setMark(double newMark){
        mark = newMark;
    }

    public double getMark (){
        return mark;
    }
}
```
### App Class

```java
public class App{
        public static void main(String[] args) {
       
        //Constructor method 
        //set the value to the variable 
         Student s1 = new Student("Ahmad", 123456, 75);
         Student s2 = new Student ("Aqilah", 123123, 49);

         //Display
         System.out.println("Student 1");
         System.out.println("Name: " + s1.getName());
         System.out.println("Matric: " + s1.getMatric());
         System.out.println("Mark: " + s1.getMark());
         System.out.println("Grade: " + s1.computeGrade());

         System.out.println("===================");

         System.out.println("Student 2");
         System.out.println("Name: " + s2.getName());
         System.out.println("Matric: " + s2.getMatric());
         System.out.println("Mark: " + s2.getMark());
         System.out.println("Grade: " + s2.computeGrade());
    }
}
```

### Output:

>Student 1  
Name: Ahmad  
Matric: 123456  
Mark: 75.0  
Grade: Pass  
===================  
Student 2  
Name: Aqilah  
Matric: 123123  
Mark: 49.0  
Grade: Fail  