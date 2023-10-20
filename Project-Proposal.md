# Readify

Readify is a new cutting edge social platform aimed at making the user discover new books to read. We inspired our self from Instagram, Facebook, Spotify and Pinterest to give the user a whole new experience. We hope with this that people will stop waste their time on other platform endlessly
scrolling non-pertinent information.

## Part A: Project Requirements

Determine and document the requirements for the business logic of your web application for the group project.
.
### Introduction and Motivation

After browsing through the web, we saw a lot of application aimed at meeting and connecting with new people, application aimed at discovering new DIY projects to do, and application aimed at providing videos to entertain yourself. We unfortunately did not find any application aimed at making the user discover new books to read in order to entertain him or expand his knowledge. That's the goal of Readify! A dedicated platform aimed on discovering new books

- what kind of problem are you trying to solve
  * We are trying to provide people a platform to discover books to expand their knowledge or entertain themself
  * We are trying to stop people from wasting their time binge scrolling on platform such as TikTok or Facebook
- what kind of capability to you want to provide the user
  * We want to provide the user personalized book recommendations
  * We want the user to be able to create list of book and be able to share it with their friends
  * We want to provide the user free access to E-Books and audio books
  * We want to implement reading tracking to allow the user to pickup their reading were they left
    and have the ability to track things such as reading speed
- what kind of experience do you want to give the user.
  * We want a straight froward, easy and intuitive UI
  * We want to give the user an Engaging and Interactive Experience
  * We want to provide users access to multiple book format

### Business Logic Requirements

Identify your data needs, user interface requirements, key required operations and any data dependencies. Highlight any validity constraints on data, user interface, and operations. Describe any “rules” that will apply. For example:

- All Books must have a title, author(s), a description, genre(s), and a unique identifier (ISBN, internal ID, or similar).
- All Users must have a unique username, unique email and password. A user could also have an optional profile image, Bio and reading preferences 
- User must be able to create and manage shareable list of books
- All user must be able to add and view reviews (if times allow to implement)
- Users must be able to access a page to login or register with their username, email and password
- Users should be able to search Books based on Id, name, Author or genre
- Administrators must be able to add and manage books and Authors
- Recommendation engines the platform must be able to recommend books to the reader based on their preference
- The book list should have the following privacy options: public, private or specific users
- Users should only be able to review book they have read
- The data of the users, and the books should be encrypted, or be implemented with the latest security feature (if times allow)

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

**User Sign-Up/Login Page:**
 - Create users database
 - Create user sign up screen
 - Create user login screen
 - Implement a login requirement to access the app.

**User Library:**
 - Allow users to add a book to their library
 - Create a screen for library with search bar which allows users to browse through their saved books

**Discovery Page:**
  - Allow users to browse through the catalogue of books with search bar or by genre
  - When a user selects a book, change the screen to selected book
  - Be able to sort by artist or by genre

**Book Page:**
 - Display the current page of the book

**Selected Book:**
 - Show the book cover and the description, number of pages, rating (possibly), genre, etc.

**Startup Screen (Nice to Have):**
  - Asks user about book preferences in order to show recommended books

**Settings Page:**
 - Allows the user to modify their preferences, including theme, font size (possibly), etc.

**About Us Page:**
 - Describes our team and motivations

### Coding Techniques/technologies: 

This project uses the Jetpack Compose framework in order to develop a large part of the features. Composables are used in order to display the different screens. In order to display a book for example, we utilize the Image() composable and customize it in order to fit our needs. We will also be utilizing the navigation component in order to navigate to the different screens that are present within our application.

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

**User Sign-Up/Login Page** (Aymeric)

**User Library** (Carlos)

**Discovery Page** (Ron)

**Book Page** (Ron)

**Selected Book** (Carlos)

**Startup Screen** (Aymeric)

**Settings Page** (Carlos)

**About Us Page** (Everyone)



### 🤝 Coordination Plan 🤝

**Tools:**
- **GitHub:** For coding coordination and version control.
- **Discord:** For communication.

**Meetings:**
 - **Regular Team Meetings:** Every Tuesday
 If a teammate cannot make it to a meeting then the meeting will be postponed for a day on the weekend or during a common break.

