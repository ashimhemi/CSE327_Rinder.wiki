### Title: Login

**Actor:** User, Admin

### **Scenario:**

* Users can view the login page.
* Admin can view the login page.

### **Exception:**

* Handling unregistered users & redirecting them to the registration page.

### **Precondition:**

* Users have a device with internet connectivity.
* Admin have a device with internet connectivity.
* Users are registered.
* Admin is registered.

### **Post-condition:**

* Successful: Users, Admin login to the app.
* Unsuccessful: Due to network error or internet connectivity, users are unable to log in.
* Exception: Redirect the unregistered users to the register page.

-------------------------------------------------------------------------------------------------------------------------------

### Title: Profile Handling 

**Actor: User**

### Scenario:

* Users can edit their profile information.
* Users can upload an image.

### Exception:

* If there is any problem with the database (Firebase), the page will be stuck.
* If the image is larger than the required size then an error message will appear. 

### Precondition:

* Users have to have devices that support internet service.
* Users have an internet connection.
* Users have to register on the application.
* Users have to log into the application


### Post-condition:

* Successful: User update profile or upload image complete
* Unsuccessful: Due to network error or internet connectivity, users are unable to update or upload a picture.
* Exception: Stay on the same page if possible.

------------------------------------------------------------------------------------------------------------------------------

### Title: Search Study Mates

**Actor: User**

### Scenario:
* User selects the option “Search Study Mates”.
* User selects in search page by department/course/batch to specify search
* User selects the desired profile.

### Precondition:
* User opens the application. 
* Users have to log in first. 

### Post-condition:
* Successful: Find desired study mates.
* Unsuccessful: User can’t find desired one and showing message to try again. 
* Exception: Stay on the same page if possible.  
-------------------------------------------------------------------------------------------------------------------------------

### Title: Add Study mates

**Actor: User**

### Scenario:
* Users have to just click on “ADD MATES” while the application shows some suggestions.
* Users can manually add study mates by searching. 

### Exception:
* If there is any problem with the database (Firebase), the page will be stuck.

### Precondition:
* Users have to register on the application.
* Users have to log into the application.

### Post-condition:
* Successful: Users add anyone to study mates
* Unsuccessful: Due to network error or internet connectivity, users are unable to complete the process. 
* Exception: Stay on the same page if possible.

-------------------------------------------------------------------------------------------------------------------------------

### Title: Chat with Study mates

**Actor: User**

### Scenario:
* Users can click “CHAT”.
* User can find a list of his study mates.
* Users select any one to chat with.
* Users can send text messages to the study partner.

### Exception: 
* Too many users at the same time can cause server traffic.
* User input error.

### Precondition:
* Users need to open the application.
* Users must log in first.
* Users have to add other users as study mates. 

### Post-condition:
* Successful: Users send text messages to study mates.
* Unsuccessful: Users messages are not sent.
* Exception: Stay on the same page if possible. 

-------------------------------------------------------------------------------------------------------------------------------
### Title: Join as tutor

**Actor: User**

### Scenario:
* Users can click “Join as tutor”.
* Users can add themselves as a tutor.
* Users can provide the details to become a tutor.

### Exception: 
* Too many users at the same time can cause server traffic.
* User detail fields  error.

### Precondition:
* Users need to open the application.
* Users must log in first.

### Post-condition:
* Successful: Adding as a tutor .
* Unsuccessful: Can not add him/herself as a tutor.
* Exception: Stay on the same page if possible. 

-------------------------------------------------------------------------------------------------------------------------------

### Title: Find a tutor

**Actor: User**

### Scenario:
* User selects the option “Find a tutor”.
* User selects the search page by department/course/batch to specify search.
* User selects the desired profile.

### Exception: 
* The desired tutor is not found.

### Precondition:
* Users need to open the application.
* Users must log in first.

### Post-condition:
* Successful: Find a tutor.
* Unsuccessful: Due to database error users can’t find the tutor. Users can see an error message and the system is asking to try again.
* Exception: Stay on the same page if possible. 

-------------------------------------------------------------------------------------------------------------------------------
### Title: Shop

**Actor: User**

### Scenario:
* Users can click “Sell” to sell a product.
* Users can upload a picture of a product and listed that for selling
* Users can click “Buy” to go to buy products.
* Users can see the list of products for buying.

### Exception: 
* If the product is out of stock, there is an error.
* If there is traffic in the database , users can not buy anything.

### Precondition:
* Users need to open the application.
* Users must log in first.

### Post-condition:
* Successful: Buying/Selling product done.
* Unsuccessful: Due to server problems users can’t buy or sell products. Users can see an error message and the system is asking to try again.
* Exception: Stay on the same page if possible. 
-------------------------------------------------------------------------------------------------------------------------------
### Title: Admin.

**Actor: Admin.**

### Scenario:
* Admin can see the order details.
* Admin can view selling product details.
* Admin can view buying product details.

### Exception: 
* Handling unregistered admin & redirecting them to the registration page.
* If no product is listed, the admin will see nothing.

### Precondition:
* Users need to open the application.
* Users must log in first as admin. 

### Post-condition:
* Successful: Admin login to the application.
* Unsuccessful: Due to network error or internet connectivity, admin is unable to log in.
* Exception: Redirect the unregistered admins to the register page. 


