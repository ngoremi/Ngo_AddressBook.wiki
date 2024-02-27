# Description

This project displays a functional address book program that is designed to organize and manage contact information provided by the user. The address book can be used to contain the following contact information: full name, address, email, and telephone number. From a main menu, the user can select actions to perform on the address book. These actions include loading an address book from a file, adding entries, removing entries, finding entries, and listing all the entries. 

## State of System

This program is fully functional. All menu actions are working. All user input is validated. Address entries correctly work with the address book. There are very minor, if not no errors, within the program. The program runs smoothly and efficiently. It is ready for public use.

## List of System

The main classes of this program are "Menu", "AddressBookApplication", "AddressEntry", and "AddressBook". 

* Menu
> * This menu class is simple. It focuses on displaying and collecting user input. User input is collected through the provided "Scanner" class and then validated and converted to a String. The class has a constant time complexity due to the loops to validate input. 

* AddressBookApplication
> * This class relies on the AddressEntry, AddressBook, and Menu classes. It implements the ArrayList structure from AddressBook and uses AddressEntry objects. This class also includes the code for the functionality of the actual Menu and implementing its various actions. The time complexity depends on the number of entries and the action requested to perform. 

* AddressEntry
> * Majority of this class is to organize entries for input into the address book. It focuses on set/get methods to input and obtain information. This class also includes a function to format the output of entries for display. The overall time complexity of this class is O(1).

* AddressBook
> * This class implements the majority of the menu actions. It uses a List (ArrayList) data structure to store AddressEntry objects. In the function for adding entries, it uses Collection.sort to sort the list along the way. The function for removing entries uses the remove method and has a time complexity of O(n) where n is the number of entries. The function for loading an address book from a file has the time complexity of O(m) where m is the number of lines that the function must parse through. The overall time complexity of this class is O(n) where n is dependent on the number of entries. 

# JavaDoc URL

[https://ngoremi.github.io/Ngo_AddressBook/](https://ngoremi.github.io/Ngo_AddressBook/)

# UML Design

![Menu](https://github.com/ngoremi/Ngo_AddressBook/assets/144382760/8fb25136-dbc0-41d6-9612-1c996519c0a3)


# Working Screenshots

## Work Instance 1: 

![image](https://github.com/ngoremi/Ngo_AddressBook/assets/144382760/5d1cfe83-fc4d-4eb9-b465-e34c49670292)

![image](https://github.com/ngoremi/Ngo_AddressBook/assets/144382760/64ad74ed-d6e8-4ce4-b80f-465623b7ebc5)
![image](https://github.com/ngoremi/Ngo_AddressBook/assets/144382760/8763a879-c453-446f-813d-145b58fccf80)


## Work Instance 2: 

![image](https://github.com/ngoremi/Ngo_AddressBook/assets/144382760/8e573915-c43b-4f21-80b2-5e08a70dd343)
![image](https://github.com/ngoremi/Ngo_AddressBook/assets/144382760/c0e210c5-61c5-46d0-8fcc-320d307cb338)


## Work Instance 3: 

![image](https://github.com/ngoremi/Ngo_AddressBook/assets/144382760/ea5557cf-74d6-40c4-a653-d3d66f3ff1ce)
![image](https://github.com/ngoremi/Ngo_AddressBook/assets/144382760/5de50dee-bb7f-45aa-9a51-d53272d6f496)


## Work Instance 4: 

![image](https://github.com/ngoremi/Ngo_AddressBook/assets/144382760/cd5132a7-6cff-4bf2-9a45-aa49b0cddc1e)


# Commit History

![image](https://github.com/ngoremi/Ngo_AddressBook/assets/144382760/a25ace28-2a6e-4111-91d9-c10dd04df764)
![image](https://github.com/ngoremi/Ngo_AddressBook/assets/144382760/63b2becf-5658-496a-b6a1-255ce089d853)


# Demonstration

https://youtu.be/aVPWlGiUcgI 

