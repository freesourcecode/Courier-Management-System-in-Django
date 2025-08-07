# Courier Management System Project in Django with Source Code

The **Courier Management System Project in Django** is a Python-based project. 

Using Python, Django, and SQLite3 Database, we built a **Courier Management System** web application which can be used by an organization to track packages received.

A **Courier Management System** where the admin can enter receiver information such as name and id number.

After admin enters all the information, it will be stored in the database. 

The user can enter his/her above information and determine whether or not the package has arrived.

>[!NOTE]
> To start creating a Courier Management System Project in Python Django, makes sure that you have PyCharm Professional IDE Installed in your computer.

## Courier Management System Project in Django: Admin Features

* **Manage User**

For the user, The admin admin can view, add, edit and delete user information.

* **Manage Courier**

For the courier, The admin can add, edit and delete courier information.

* **Login**

By default the student need to login first to enable to access the system.

* **Change Password**

For the change password, The admin can change a password for better security.


## How to Create a Courier Management System Project in Django?

Here are the steps on how to create a Courier Management System Project in Django.

1. **Open file**.

Open “pycharm professional” after that click “file” and click “new project”.

<img width="484" height="453" alt="image" src="https://github.com/user-attachments/assets/cba97f97-f294-486b-ab8e-1fa6ef90ebab" />

2. **Choose Django**.

Next, after click “new project“, choose “Django” and click.

3. **Select file location**.

Then, select a file location wherever you want.

4. **Create application name**.

After that, name your application.

5. **Click create**.

Lastly, finish creating project by clicking “create” button.

6. **Start Coding**.

Finally, we will now start adding functionality to our Django Framework by adding some functional codes.

## Functionality and Codes of the Courier Management System Project in Django

* **Create template for the login in form**

In this section, we will learn on how create a templates for the login form. 
To begin with, add the following code in your home.html under the folder of couriermanage/templates/.

```
<!DOCTYPE html>
<html>
<head>
	<meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
	{% if title %}
		<title>ITSOURCECODE-CMS - {{ title }}</title>
	{% else %}
		<title>ITSOURCECODE-CMS</title>
	{% endif %}
</head>
<link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.4.1/css/bootstrap.min.css" integrity="sha384-Vkoo8x4CGsO3+Hhxv8T/Q5PaXtkKtu6ug5TOeNV6gBiFeWPGFN9MuhOf23Q9Ifjh" crossorigin="anonymous">
<style type="text/css">
	fieldset {
		margin-right: 700px;
		margin-left: 700px;
	}
	h1	{
		font-family: "amrita";
	}
</style>
<body class="bg-info">
	{% if messages %}
		{% for message in messages %}
			<div>
				{{ message }}
			</div>
		{% endfor %}
	{% endif %}
	<h1 style="margin-top: 60px; background-color: darkblue;"><b class="text-white"><center>Itsourcecode Courier Management System</b><a href="{% url 'about' %}"></a></center></h1><br>
	<div style="margin-top: 110px";>
		<p><center>Login Using Your Id Number.</center></p><br>
		<div>
			<center>
			<div>
				<legend>
				<form method="POST">
					{% csrf_token %}
					<fieldset>
						{{ form.as_p }}
					</fieldset>
					<div>
						<button class="btn btn-success pull-left" type="submit">Login</button>
					</div>
				</form>
				</legend>
			</div><br><br>
			<p>Not yet Registered? <a href="{% url 'register' %}">Register now!</a></p>
			<p>Are you an admin? <a href="{% url 'admin:login' %}">click here</a></p><br>
			</center>
		</div>
	</div>
</body>
</html>
```

### 📌 Here's the full documentation for the [Online Jewelry Shop System in Django](https://itsourcecode.com/free-projects/python-projects/courier-management-system-project-in-django-with-source-code/)


**Check out the related articles below for more tutorials, tips, and insights that complement this topic. 
They’re perfect for deepening your understanding and expanding your skills.**

* **[Courier Management System Project In PHP With Source Code](https://itsourcecode.com/free-projects/php-project/courier-management-system-project-in-php-with-source-code/)**
* **[Courier Management System Project In CodeIgniter With Source Code](https://itsourcecode.com/free-projects/php-project/courier-management-system-project-in-codeigniter-with-source-code/)**
* **[Courier Management System Project In Python With Source Code](https://itsourcecode.com/free-projects/python-projects/courier-management-system-project-in-python-with-source-code/)**
* **[Database Design for Ordering and Delivery Management System](https://itsourcecode.com/free-projects/database-design-projects/database-design-for-ordering-and-delivery-management-system/)**
* **[Order Management System Project in Django with Source Code](https://itsourcecode.com/free-projects/python-projects/order-management-system-project-in-django-with-source-code/)**
