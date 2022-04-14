<p align="center">
  <u>Purpose</u> : explain how to add new bioinformatics platforms on the IFB catalogue.
</p>

# Preconditions 

Ensure that you have followed [these steps](https://github.com/IFB-ElixirFr/ifbcat/wiki/Training-tutorial#connecting-to-your-account) :
1. Connecting to your account
2. Access to admin dashboard
3. Make sure your have privileges to perform CRUD operations
3. Make sure to be **leader** or **deputy** or **maintainer** 
> CRUD operations can be make only by this type of profil
> However, note that we do not display **maintainer** from api and his privilege is limited to edition

# Adding platform

> You have to know that the meaning of team is platform

1. Find out team menu and open it
2. Click on `Add team`
3. You will get the screen like the one below

![image](https://user-images.githubusercontent.com/27360084/163156382-9df07118-32eb-4e87-8257-b77342aebe99.png "Form to add a platform")

The form has several tabs that you can to fill : 
* Team info
* Location
* Skills
* Results
* Persons
* Organisations

In the tab `Team info`, these fiels are mandatories : 
* Name 
* Description 
* Homepage

In the tab `Persons`, Members field are mandatory. If the member does not exist in catalogue db, you have to add him in clicking on `+` button below the field member.


In the tab `Organisations`, only IfbMembership field is mandatory. By default, the system take **Not a member**
