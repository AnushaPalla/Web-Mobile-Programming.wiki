# **Lab - 1 : Online student portal web application**  

**Team member 1:**

**Name** : Jakkala Bhaskar Hiresh

**Partner Class Id** : 16

**Team member 2:**

**Name** : Naga Bindu Madamanchi

**Partner Class Id** : 21

**Team member 3:**

**Name** : Anusha Palla.

**Class Id** : 29

## **Objective :**

To design a responsive online student portal website using bootstrap, jQuery, html and JavaScript.

## **Approach :**

For student web application we need to store the student details. For this, we used mlab database to store student details. After that, we used local storage on the client side and load that data when home page load. We used bootstrap for responsive web design.

## **Modules List :** 

1.	Home Page.
2.	Login page.
3.	Registration Page.
4.	Courses page.
5.	Profile page.
6.	Books page.
7.	About page.
8.	Calendar page.

### **Demo :**

https://drive.google.com/open?id=1C0tLkzanZjmq-seBtSHWtEWeJ4hwS2cd

### **Source code :**

https://github.com/AnushaPalla/Web-Mobile-Programming/tree/master/LAB1/Source



## **Web Pages :**
### **1.	Login Page**

![](https://github.com/AnushaPalla/Web-Mobile-Programming/blob/master/LAB1/Documentation/1.JPG)
 
### **2. Validation for Login Page**

![](https://github.com/AnushaPalla/Web-Mobile-Programming/blob/master/LAB1/Documentation/2.JPG)
 
### **3. Registration Page**

![](https://github.com/AnushaPalla/Web-Mobile-Programming/blob/master/LAB1/Documentation/3.JPG)
 

### **4. Registration Page with error message**

![](https://github.com/AnushaPalla/Web-Mobile-Programming/blob/master/LAB1/Documentation/4.JPG)

### **5.Success message after new user registration**

![](https://github.com/AnushaPalla/Web-Mobile-Programming/blob/master/LAB1/Documentation/4.1.JPG)
 
### **6. Landing page after successful login**

![](https://github.com/AnushaPalla/Web-Mobile-Programming/blob/master/LAB1/Documentation/5.JPG)

### **7. Profile page**

![](https://github.com/AnushaPalla/Web-Mobile-Programming/blob/master/LAB1/Documentation/6.JPG)

### **8. Edit page where user can edit details**

![](https://github.com/AnushaPalla/Web-Mobile-Programming/blob/master/LAB1/Documentation/7.JPG)

### **9. User details after successful edit**

![](https://github.com/AnushaPalla/Web-Mobile-Programming/blob/master/LAB1/Documentation/8.JPG)

### **10. Course page which will display courses in which user had enrolled**

![](https://github.com/AnushaPalla/Web-Mobile-Programming/blob/master/LAB1/Documentation/9.JPG)

### **11. Alert message if user try to enroll to already enrolled courses**
 
![](https://github.com/AnushaPalla/Web-Mobile-Programming/blob/master/LAB1/Documentation/10.JPG)

### **12. If user enroll to new course then alert message "Enrolled successful" will pop up**

![](https://github.com/AnushaPalla/Web-Mobile-Programming/blob/master/LAB1/Documentation/11.JPG)

### **13. About us page**

![](https://github.com/AnushaPalla/Web-Mobile-Programming/blob/master/LAB1/Documentation/12.JPG)

## **Code explanation:**

### **1. Login Page and Registration Page**

![](https://github.com/AnushaPalla/Web-Mobile-Programming/blob/master/LAB1/Documentation/13.JPG)

UI for student to login and registration page for new student to signup.

### **2. Validations for Student Inputs**

![](https://github.com/AnushaPalla/Web-Mobile-Programming/blob/master/LAB1/Documentation/14.JPG)

![](https://github.com/AnushaPalla/Web-Mobile-Programming/blob/master/LAB1/Documentation/15.JPG)

Storing the Student input to Mongodb and validating the login details from the db by calling Mlab db collection using URL and it returns the data in JSON format.

### **3.Editing the user details**

![](https://github.com/AnushaPalla/Web-Mobile-Programming/blob/master/LAB1/Documentation/16.JPG)

So initially we are getting the user details using GET method from MLab URL and any changes to the user details are stored back in the db by using POST method

### **4. Course Page**

![](https://github.com/AnushaPalla/Web-Mobile-Programming/blob/master/LAB1/Documentation/17.JPG)

When enrolling into new course we are adding it to students list of enroll subjects. If user is already enrolled for the particular course then alert message will pop up stating that user is already enrolled to the course.
 
![](https://github.com/AnushaPalla/Web-Mobile-Programming/blob/master/LAB1/Documentation/18.JPG)

### **References**

https://docs.mlab.com/


