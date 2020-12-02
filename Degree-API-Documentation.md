import java.util.ArrayList;


 /**
 * The class Degree implements programme
 */ 
public class Degree implements Programme{
    private String name;
    private ArrayList<Programme> courses;


/** 
 *
 * Degree
 *
 * @param name  the name
 * @return public
 */
    public Degree (String name){ 

        this.name = name;
        courses = new ArrayList<>();
    }


/** 
 *
 * Add course
 *
 * @param obj  the obj
 */
    public void addCourse (Programme obj){ 

        courses.add(obj);
    }


/** 
 *
 * Gets the course details
 *
 * @return the course details
 */
    public String getCourseDetails(){ 

        String str = "";
        str += name +"\n";
        if (courses.isEmpty()){
            return str;
        }
        for (Programme i: courses){
            str += i.getCourseDetails()+"\n";
        }
        return str;
    }
    
}