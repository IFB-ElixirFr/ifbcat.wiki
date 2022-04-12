<p align="center">
  <u>Purpose</u> : explain how to add new bioinformatics tool on the IFB catalogue.
</p>

# Preconditions 

Ensure that you have followed [these steps](https://github.com/IFB-ElixirFr/ifbcat/wiki/Training-tutorial#connecting-to-your-account) :
1. Connecting to your account
2. Access to admin dashboard
3. Make sure your have privileges to perform CRUD operations

# Adding tools

Right now, we use BioTool [api](https://bio.tools/api/tool/) to scrape some datas. For that, ensure that you know the biotoolsID of your tool and follow these steps : 
1. From admin dashboard, find tool menu and click on it
> Or just open this [link](https://catalogue.france-bioinformatique.fr/admin/ifbcat_api/tool/) in another tab of your browser

![image](https://user-images.githubusercontent.com/27360084/162931948-5ddcab44-4d82-418d-b941-500f0b83a535.png "Admin tool page")

2. Click on `Add tool` button, and type your biotoolID (without any space after or before the name) as you see in the screenshot below : 
> Note that if you try to fill a biotoolID which is already in catalogue DB, the system will raise an error.

![image](https://user-images.githubusercontent.com/27360084/162933701-a2ee2c86-fb52-4857-a55c-476d03372719.png "Fill your biotoolID")

3. Click on `Save button` and the system will scrapes data from biotool [api](https://bio.tools/api/tool/).

It is possible that after saving you do not get any informations for your tool. That means two things : 
* Your tool is not in biotool platform
* You made some mistakes when you fill your biotoolID



