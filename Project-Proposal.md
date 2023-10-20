# Project Name

Use the following wiki as a *template* for your own wiki -- note: you will need to replace all the information here with your own. Your presentation can share the same content as this wiki for the Oct 20th deadline.

## Part A: Project Requirements

Determine and document the requirements for the business logic of your web application for the group project.

### Introduction and Motivation

Give the motivations for your project — what inspired it and what you hope to achieve. This should be in-line with the README you created in the previous part of the milestone.

- what kind of problem are you trying to solve
- what kind of capability to you want to provide the user
- what kind of experience do you want to give the user.

### Business Logic Requirements

Identify your data needs, user interface requirements, key required operations and any data dependencies. Highlight any validity constraints on data, user interface, and operations. Describe any “rules” that will apply. For example:

- all entries must have a name and title, but optionally an image
- all users must have a profile indicating their name, age and seating preference
- all spells must have a type, title and area of effect, but may belong to multiple schools
- all artist names must be unique; no two items may be placed in the same location

Note: This is not a set of “features”. This is a description of your acceptance critera, that is, what your application needs to be able to do in order to be considered a success.

## Part B: Interface Requirements

Design and document a proposal for a coherent, consistent application that will meet the business logic requirements defined in Part A, as well as the technical, functional and soft requirements of the project

### Interface Design

Describe the inspiration for your interface design. Provide detailed mock-ups of the interface, sufficient to identify the aesthetics and key functionality. This section should clearly inform front-end development.

- A mock-up should be given for each key feature.
- Mockups may be created with computer software or hand-drawn.
<img src="https://media.discordapp.net/attachments/1164701165850742895/1164738884693921792/Screenshot_2023-10-19_213611.png?ex=65444e9d&is=6531d99d&hm=e68c10ddcec9d9737cfd20cbdd26a8c65dea14c401a007bcffd0e66c87fe9ad4&=&width=334&height=676" alt="Home Screen mockup">
<img src="https://media.discordapp.net/attachments/1164701165850742895/1164741384461357066/Screenshot_2023-10-19_214618.png?ex=654450f1&is=6531dbf1&hm=adc4ab3e59a9f42bf32a640f1d1eabd2285b4e7435ca8a01467049cb23a9a082&=&width=344&height=675" alt="Reading Screen mockup">
<img src="https://media.discordapp.net/attachments/1164701165850742895/1164751713622835270/Screenshot_2023-10-19_222717.png?ex=65445a90&is=6531e590&hm=55ca3525be0b8ab582f2b1e428b976c372818026d29c38038c5c11d13ec2f029&=&width=338&height=676" alt="Discovery Screen mockup">

### Application Features

Describe the features of the application. A feature should be discussed in terms of the UI elements, user actions, the back-end functionality and the requirement(s) it is in service of. A feature should be indicated as a “Must-Have” or as a “Nice-to-Have”.

### Coding Techniques/technologies: 

The core coding techniques and technologies that will be used should be documented. Document these even if they are largely in line with what we have done in class (i.e., state explicitly that you are using the Jetpack Compose framework). If you are planning to use methods not covered in class, document them in sufficient detail to inform development. Take a look at the [sample compose apps](https://github.com/android/compose-samples/tree/main) we saw in Milestone 1 for inspiration.

The goal of this design section is to be as comprehensive as possible in specifying what you will implement and how. But, you are allowed to adapt things as appropriate as development proceeds. E.g., a technique turns out to be too hard, a 3rd party tool doesn’t meet the need the way you thought it would, you identify a new technique that could add some interesting functionality, etc.

## Part C: Project Planning

Create a development plan for successfully completing the project. The plan must include a timeline, a tasking plan and a coordination plan


🚀 Project Timeline 🗓

**October**
 - October 23 to October 29: Completion of Home page and about us page
 - October 30 to November 6: Completion of Settings and Book page

**November**
- November 7 to November 13: Start of Discovery page and Sign up/Log in
- November 3: Milestone 3a
- November 14 to November 20: Completion of Discovery page and Sign up/Log in
- November 17: Milestone 3b
 November 21 to 27: Completion of User Library and Selected Book screen

**December**
- November 28 to December 7: Testing and Polishing
- December 1: Milestone 4a
- December 7: Milestone 4b

### 📌 Tasking Plan 📋

**User Sign-Up/Login Page:** (Aymeric)
 - Create users database
 - Create user sign up screen
 - Create user login screen
 - Implement a login requirement to access the app.

**User Library:** (Carlos)
 - Allow users to add a book to their library
 - Create a screen for library with search bar which allows users to browse through their saved books

**Discovery Page:** (Ron)
  - Allow users to browse through the catalogue of books with search bar or by genre
  - When a user selects a book, change the screen to selected book
  - Be able to sort by artist or by genre

**Book Page:** (Ron)
 - Display the current page of the book

**Selected Book:** (Carlos)
 - Show the book cover and the description, number of pages, rating (possibly), genre, etc.

**Startup Screen (Nice to Have):** (Aymeric)
  - Asks user about book preferences in order to show recommended books

**Settings Page:** (Carlos)
 -Allows the user to modify their preferences, including theme, font size (possibly), etc.

**About Us Page:** (Everyone)
 - Describes our team and motivations



### 🤝 Coordination Plan 🤝

**Tools:**
- **GitHub:** For coding coordination and version control.
- **Discord:** For communication.

**Meetings:**
 - **Regular Team Meetings:** Every Tuesday
 If a teammate cannot make it to a meeting then the meeting will be postponed for a day on the weekend or during a common break.

