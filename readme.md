# Registration Form Deployment on AWS EC2 using LEMP Stack




This project demonstrates the deployment of a user registration form using a **LEMP Stack** (Linux, Nginx, MySQL, PHP) on **AWS EC2** instance. The form allows users to submit data, which is securely stored in a **MySQL Database**.





# **Step to Deploy Registration Form**
### Step 1 
```bash
• For launch the EC2 instance 
```
### Step 2
```bash
• when the instance get launch then copy the ssh file then open with git bash
```
### Step 3
```bash
• when the instance get start then type vim lemp.sh
```

![](./images/creating%20the%20file%20lemp.sh.png)

![](./images/s2.png)

### Step 4
```bash
• After this give the permission for lemp.sh
```

![](./images/s3.png)
## Step 5
```bash
• Run the file lemp.sh
```
![](./images/s4.png)


### Step 6
```bash
• use the user as a root
```
![](./images/s5.png)
### Step 7
```bash
• Then Go to the Nginx default configuration file 
```
![](./images/s25.png)
### Step 8
```bash
• Then create the file vim singup.html to paste the html code to host the website
``` 
![](./images/s7.png)
### Step 9
```bash
• Create te file submit.php inside that page code given by the devopler to hosting the website
```
![](./images/s9.png)


### Step 10
```bash
• To make the databases more secure we are giving this command to set the password
```
![](./images/s12.png)
### Step 11
```bash
• create a database myntra
```
![](./images/s14.png)

### Step 12
```bash
• Then use the databaes as myntra
```
### Step 13
```bash
• Create a table
```
![](./images/s18.png)

### Step 14
```bash
• Then exit the Database
```
### Step 15
```bash
• Connect the submit.php to the MySQL database using mysql_connect.
```
![](./images/s19.png)

### Step 16
```bash
• Then restart the all services
  systemctl restart nginx
  systemctl restart php-fpm
  systemctl restart mysqld

```
![](./images/s20.png)

###  Step 17
```bash
• where it is the hosting page from the user side
```
![](./images/s21.png)

### Step 18
```bash
• where the user enters the data
```
![](./images/s22.png)

### Step 20
```bash
• You can the see output of the project
```
![](./images/s23.png)

![](./images/s24.png)

