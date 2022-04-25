The goal of this tutorial is to explain the life cycle of an object `User` in the  IFB catalogue.

# What is a User

A `User` object, represent a person. It has an email address, first and last name. This object allows to indicate who are the members of a team for example. A user with no specific permission can be removed if the object is not used anywhere.

Whoever have access to the email box of a `User` object can go to https://catalogue.france-bioinformatique.fr/admin/password_reset/ and change the password. Nevertheless, this personne will not yet be able to connect to the admin interface, this user need to be granted (see hereafter)

# Adding a user

You can add a user from multiple location. When editing a team, you can click on the green plus, and add new `User`.

![add-user-from-team-1](https://user-images.githubusercontent.com/11556772/165054444-232855a7-3da5-4141-a76b-e6a64c7d8ae9.png)

You can also add a User from https://catalogue.france-bioinformatique.fr/admin/ifbcat_api/userprofile/

# Removing a user

A `User` object can be deleted from the database only if the object is not linked to any other instance (not member of any `Team` for example). To do so, go to https://catalogue.france-bioinformatique.fr/admin/ifbcat_api/userprofile/ select the user, and use the action `Delete selected Users`. You also can open the user, and click on `Delete`.

![delete-user-1](https://user-images.githubusercontent.com/11556772/165054548-81c47147-8633-4545-ab52-4724008d7412.png)
![delete-user-2](https://user-images.githubusercontent.com/11556772/165054555-ed36acc1-ff2f-4600-a000-d2dac9c42acd.png)


# Granting permissions to a User

A `User` cannot access to https://catalogue.france-bioinformatique.fr/admin/ by default, even after a password reset. To allow a user to connect to the catalogue, go to https://catalogue.france-bioinformatique.fr/admin/ifbcat_api/userprofile/ select the `Users` you want to give new permission, and use the action created for this purpose.
![grant-user-1](https://user-images.githubusercontent.com/11556772/165054638-5e2ce7bf-9cd4-4792-a512-76e58a4dd517.png)

<strong> Use the `Grant permissions "Basic permissions for all admin"` to allow in one clic a user to connect the admin interface, to see objects in the catalogue, and to create instance of shared class such as DOI, Edam terms, ...</strong>

Once the action applied, you get a summary of what have been done

![grant-user-2](https://user-images.githubusercontent.com/11556772/165054724-31930eb7-e6ff-486c-a8df-3d5aa736c003.png)


# Revoking permissions to a User

To revoke permission, select the user and use the action.

<strong> The action `Revoke permissions "Basic permissions for all admin"` removing the permissions, but also remove the access to https://catalogue.france-bioinformatique.fr/admin/
</strong>

![revoke-user-1](https://user-images.githubusercontent.com/11556772/165054788-2763fdc6-687e-4e41-a8d3-2c4cbd3f0c4a.png)

