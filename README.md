# 11.Fragment

Flower Fragment App (Android - Java)

 
 Project Overview

This is a simple Android application developed using Java and Android Fragments.
The application displays a list of flower names using ListView. When a user clicks on a flower name, the corresponding Fragment is dynamically loaded inside the activity.

This project demonstrates how Fragment transactions work in Android.


 
 Features

✔ ListView with flower names
✔ Dynamic Fragment loading
✔ FragmentManager & FragmentTransaction implementation
✔ Clean and simple UI
✔ Edge-to-Edge layout support


 
 
 Technologies Used

Java

Android Studio

Fragment

ListView

ArrayAdapter

FragmentManager

FragmentTransaction


 
 
 Application Flow

The app displays a list of flower names:

Rose

Sunflower

Lily

Jasmine

Tulip

Marigold

Lotus

Daisy

When a user clicks on a flower:

A Fragment object is created

FragmentTransaction.replace() method is called

The fragment is displayed in the container

Example Code:
fragmentTransaction.replace(R.id.mainFragmentId, fragment);
fragmentTransaction.commit();



Project Structure
MainActivity.java

Fragments:
 ├── Rose.java
 ├── Sunflower.java
 ├── Lily.java
 ├── Jasmine.java
 ├── Tulip.java
 ├── Marigold.java
 ├── Lotus.java
 └── Daisy.java


 
 Learning Objectives

This project helps to understand:

How to work with Android Fragments

How to dynamically replace fragments

Handling ListView click events

Fragment lifecycle basics

Managing UI components in Activity



Future Improvements

Replace ListView with RecyclerView

Add Fragment animation

Implement BackStack navigation

Apply ViewBinding

Improve UI Design


 
 Author

Md. Motiur Rahman
Android Developer (Java)
