 /**
 * The class Course implements programme
 */ 
public class Course implements Programme{
    private String courseCode;
    private String courseTitle;
    private int semester;
    private int credits;
    private String preReq;
    private String description;
    private String type;


/** 
 *
 * Course
 *
 * @param courseCode  the course code
 * @param courseTitle  the course title
 * @param semester  the semester
 * @param credits  the credits
 * @param preReq  the pre request
 * @param description  the description
 * @param type  the type
 * @return public
 */
    public Course(String courseCode, String courseTitle, int semester, int credits, String preReq, String description, String type){ 

        this.courseCode = courseCode;
        this.courseTitle = courseTitle;
        this.semester = semester;
        this.credits = credits;
        this.preReq = preReq;
        this.description = description;
        this.type = type;
    }


/** 
 *
 * Gets the course details
 *
 * @return the course details
 */
    public String getCourseDetails(){ 

        String str = "";
        str+= "Course Code: "+ courseCode+"\n";
        str+= "Course Title: "+ courseTitle+"\n";
        str+= "Semester: "+String.valueOf(semester)+"\n";
        str+= "Credits: "+String.valueOf(credits)+"\n";
        if(preReq.equals("")){
            str+= "Pre- Requsite: "+"None"+"\n";
        }
        else{
            str+= "Pre- Requsite: "+preReq+"\n";
        }
        str+= "Description: "+description+"\n";
        str+= "Type: "+type+"\n";
        return str;
    }

}
