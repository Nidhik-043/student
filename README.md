import java.util.*;
 class student{
            public static void main(String[]args){
            Scanner s=new Scanner(System.in);
            System.out.println("Enter your mark");
            int mark =s.nextInt();
            student st=new student();
            st.markofstudent(mark);
            
            }
private void markofstudent(int mark){
   
    if(mark<30){
        System.out.println("Student failed the exam");
    }

    else if(mark<=60&&mark>=30)
    {
        System.out.println("Student passed the exam");
    }

   
    else if(mark>60){
        System.out.println("Distinction student ");

    }
}
 }
            
         



