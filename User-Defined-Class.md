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