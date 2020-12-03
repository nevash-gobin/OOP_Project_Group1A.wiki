/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package AdvisorApp;
import java.io.FileNotFoundException;
import java.util.ArrayList;
import java.util.Collections;
import java.util.Scanner;

/**
 *
 * @author Adesh Maraj
 */
public class AdvisorApp implements Subject {

    private ArrayList<Observer> observers;
    private DCIT dcit;
    private String degreeString;
    
    private ArrayList<String> degreeList;
    private ArrayList<String> finalDegreeList;
    private String mathString;
    private String englishString;


/** 
 *
 * Advisor application
 *
 * @return public
 */
    public AdvisorApp() { 

        observers = new ArrayList<>();
        dcit = new DCIT();
        degreeList = new ArrayList<>();
        finalDegreeList = new ArrayList<>();
    }

    @Override

/** 
 *
 * Notify observer
 *
 */
    public void notifyObserver() { 

        for (Observer i : observers) {
            i.update();
        }
    }

    @Override

/** 
 *
 * Add observer
 *
 * @param o  the o
 */
    public void addObserver(Observer o) { 

        observers.add(o);
    }

    @Override

/** 
 *
 * Remove observer
 *
 * @param o  the o
 */
    public void removeObserver(Observer o) { 

        observers.remove(o);
    }
    

/** 
 *
 * Gets the observer
 *
 * @return the observer
 */
    public ArrayList<Observer> getObserver(){ 

        return observers;
    }

    
    

/** 
 *
 * Gets the student degree
 *
 * @return the student degree
 */
    public ArrayList<String> getStudentDegree() {    

        System.out.println("");
        finalDegreeList = (ArrayList<String>)notifyObserver1().clone();
        return finalDegreeList;
    }
    

/** 
 *
 * Notify observer1
 *
 * @return ArrayList<String>
 */
    public ArrayList<String> notifyObserver1() { 

        String y="";
        for (Observer i : observers) {
            y=i.update();
            if(y != null){
                degreeList.add(y);
            }
        }
        return degreeList;
    }
    

/** 
 *
 * Gets the student math
 *
 * @return the student math
 */
    public String getStudentMath () { 

        System.out.println("get student math");
        String math = notifyObserver2();
        return math;
    }

/** 
 *
 * Notify observer2
 *
 * @return String
 */
    public String notifyObserver2() { 

        String y="";
        for (Observer i : observers) {
            y=i.update();
        }
        return y;
    }

/** 
 *
 * Sets the student math
 *
 * @param x  the x
 */
    public void setStudentMath (String x){ 

        mathString = x;
    }
    

/** 
 *
 * Gets the math string
 *
 * @return the math string
 */
    public String getMathString() { 

        return mathString;
    }
    

/** 
 *
 * Gets the student english
 *
 * @return the student english
 */
    public String getStudentEnglish () { 

        System.out.println("get student english");
        String eng = notifyObserver3();
        return eng;
    }
    

/** 
 *
 * Notify observer3
 *
 * @return String
 */
    public String notifyObserver3() { 

        String y="";
        for (Observer i : observers) {
            y=i.update();
        }
        return y;
    }
    

/** 
 *
 * Sets the student eng
 *
 * @param x  the x
 */
    public void setStudentEng (String x) { 

        englishString = x;
    }

/** 
 *
 * Gets the eng string
 *
 * @return the eng string
 */
    public String getEngString() { 

        return englishString;
    }

/** 
 *
 * Sets the student degree
 *
 * @param x  the x
 */
    public void setStudentDegree(String x){ 

        degreeString = x;
    }



/** 
 *
 * Gets the dcit
 *
 * @return the dcit
 */
    public DCIT getDcit() { 

        return dcit;
    }


/** 
 *
 * Gets the degree string
 *
 * @return the degree string
 */
    public String getDegreeString() { 

        return degreeString;
    }


/** 
 *
 * Sets the up degrees
 *
 */
    public void setUpDegrees() { 

        try {
            dcit.loadCourses();
            System.out.println("Course loaded");
        } catch (FileNotFoundException e){
            System.out.println("Error");
        }
        try {
            dcit.loadDegrees();
            System.out.println("Degree loaded");
        } catch (FileNotFoundException e) {
            System.out.println("Error");
        }
    }
    

/** 
 *
 * Main
 *
 * @param args  the args
 * @throws  Exception 
 */
    public static void main(String[] args)throws Exception { 

        AdvisorApp a = new AdvisorApp();
        Observer o = new DegreeObserver(a);
        Observer o1 = new MathObserver(a);
        Observer o2 = new EnglishObserver(a);
        a.addObserver(o);
        a.addObserver(o1);
        a.addObserver(o2);
        a.setUpDegrees();
        System.out.println("end1");
        Login x = new Login(a);
        x.setVisible(true);
        
        


    }
}