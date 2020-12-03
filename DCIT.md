import java.io.*;
import java.util.ArrayList;

 /**
 * The class  DCIT
 */ 
public class DCIT {
    private String courseLocation;
    private String degreeLocation;
    private ArrayList<Programme> courses;
    private ArrayList<Programme>degrees;


/** 
 *
 * It is a constructor. 
 *
 */
    public DCIT(){ 

        courseLocation = "Courses.txt";
        degreeLocation = "Degrees.txt";
        courses = new ArrayList<>();
        degrees = new ArrayList<>();
    }


/** 
 *
 * Load courses
 *
 * @param FileNotFoundException{  the file not found exception{
 * @throws   FileNotFoundException
 */
    public void loadCourses() throws FileNotFoundException{ 

        File courseFile = new File(courseLocation); 
        try{
            BufferedReader bRCF = new BufferedReader(new FileReader(courseFile)); 
            String st;
            while (!(st = bRCF.readLine()).equals("*")){
                String split[] = st.split(",", 0);
                String courseCode = split[0];
                String courseTitle = split[1];
                int semester = Integer.parseInt(split[2]);
                int credits = Integer.parseInt(split[3]);
                String preReq = split[4];
                String description = split[5];
                String type = split[6];
                Course c = new Course(courseCode, courseTitle, semester, credits, preReq, description, type);
                courses.add(c);
            }
            bRCF.close();
        }
        catch (IOException ioe) {
            System.out.println("Trouble reading from the file");
        }
    }


/** 
 *
 * Load degrees
 *
 * @param FileNotFoundException{  the file not found exception{
 * @throws   FileNotFoundException
 */
    public void loadDegrees() throws FileNotFoundException{ 

        File degreeFile = new File(degreeLocation);
        try{
              BufferedReader bRDF = new BufferedReader(new FileReader(degreeFile));
              String st2;
              while (!(st2 = bRDF.readLine()).equals("*")){
                  String split[] = st2.split(",", 0);
                  Degree d1 = new Degree(split[0]);
                  for(int i = 1; i < split.length; i++){
                      d1.addCourse(courses.get(Integer.parseInt(split[i])));
                  }
                  degrees.add(d1);
              }
              bRDF.close();
        }
        catch(IOException ioe) {
            System.out.println("Trouble reading from the file");
        }
    }


/** 
 *
 * Gets the degrees
 *
 * @return the degrees
 */
    public ArrayList<Programme> getDegrees (){ 

        return degrees;
    }


/** 
 *
 * Gets the all courses for
 *
 * @param degreeNum  the degree num
 * @return the all courses for
 */
    public String getAllCoursesFor(int degreeNum){ 

        Programme d1 = degrees.get(degreeNum);
        return d1.getCourseDetails();
    }
    
}