import java.util.Scanner;
class Person{
String name;
int age;
}
class Student extends Person{
int id;
String uniname;
void input(){
Scanner sc = new Scanner(System.in);
System.out.println("Enter Your Name: ");
name = sc.nextLine();
System.out.println("Enter Your Age: ");
age = sc.nextInt();
System.out.println("Enter Your ID: ");
id = sc.nextInt();
System.out.println("Enter Your University's Name: ");
uniname = sc.nextLine();
}
void display(){
System.out.println("Student's Details: ");
System.out.println(" ==================== ");
System.out.println("Student's Name is: " + name);
System.out.println("Student's Age is: " + age);
System.out.println("Student's ID is: " + id);
System.out.println("Student's University's Name is: " + uniname);
}
}
class Employee extends Person{
int empid;
String comp;
void Input(){
Scanner sc = new Scanner(System.in);
System.out.println("Enter Your Name: ");
name = sc.nextLine();
System.out.println("Enter Your Age: ");
age = sc.nextInt();
System.out.println("Enter Your Employee ID: ");
empid = sc.nextInt();
sc.nextLine();
System.out.println("Enter Your Company's Name: ");
comp = sc.nextLine();
}
void display(){
System.out.println("Employee's Details: ");
System.out.println(" ====================== ");
System.out.println("Employee's Name is: " + name);
System.out.println("Employee's Age is: " + age);
System.out.println("Employee's ID is: " + empid);
System.out.println("Employee's Company's Name is: " + comp);
}
}
public class Wasi{
public static void main(String[] args){
Student s1 = new Student();
s1.input();
s1.display();
Employee e1 = new Employee();
e1.Input();
e1.display();
}
}
