# Proposal: Ticket selling platform for university societies

## Project Brief
At KCL and other universities, societies typically host events that require the purchase of tickets. This allows the society to make sure their event can facilitate a certain number of people, or they can limit the capacity. There are various external ticket selling services, but these typically take a large cut of the ticket sale price (sometimes as high as 40%). The proposed software should be a free alternative that societies can use in order to easily sell tickets to students without having to loose a lot of money. The software should allow different societies to setup an account and create events they want to sell tickets for. Students should be able to use the software to view events and buy tickets. Payments can be made via third party payment gateways such as PayPal.

# Implementation

## Software Development Model 
- We are adopting a combination between an Incremental and Iterative model approach to developing this application.

## Technology Stack
- React.js
- Node.js
- PostgreSQL
- Express.js

### Versions
- Node 18.13.0
- npm 9.3.1
- postgreSQL v15
- Prisma

### Side Notes for Tech Stack
- Node Package Manager (NPM)
- Jest JavaScript Testing
- Swagger API Documentation
- ES6 Linting (To be decided)

## Recommended Tools/Platforms
- Docker
- VScode
- Postman/Thunderclient
- nodemon
- React Developer Tools: [Chrome](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi?hl=en) [Firefox](https://addons.mozilla.org/en-US/firefox/addon/react-devtools/)

LINK TO BRANCH STRUCTURING
[Team Team.pdf](https://github.com/TomHurford/TeamTeam-BookingApp/files/10546703/Team.Team.pdf)

## Application Design
LINK TO SOFTWARE AND DATABASE DESIGN USED IN APPLICATION
(https://lucid.app/lucidchart/e6e5a32e-14a9-4ca9-a7af-4a53bfaa3f77/edit?viewport_loc=3329%2C-498%2C1891%2C963%2C0_0&invitationId=inv_feff4558-cfff-42ae-ae76-b1bfb0a6eef1)

## Pages on Application
1. **Home page**
  - Welcome message for the user
  - Users can use the search bar for finding an event
  - Users can view the list of events with name, description, date and location specified

2. **Login/Sign up**
  - Users are able to sign up
  - Users are able to log in
  - Users can log out
  - Users can reset password if they choose to or have forgotten


3. **Societies page**
  - Users can view the societies by scrolling across pages  
  - Users can use the search bar for finding societies
  - The societies are organised into different categories (eg. sport, social...etc) 
  - Can see the events listed under each society
  - Contact form for each society

4. **Contact page**
  - Users are able to report queries in a contact form

5. **Basket page**
  - Users are able to view their basket of tickets
  - Users can see the total price of the tickets they look to purchase  

6. **Event Details page** 
  - Users can click on an event on the home page or the view society page to view an event's description
  - Here, users are able to buy multiple tickets of different types(eg. free tickets, £10 tickets...etc) for that event 

7. **Purchase page**
  - Users can view their past and upcoming orders
  - Users will receive a ticket barcode 

9. *About, Privacy and Terms and Conditions pages*

## Testing
- Front-end: Cypress, React Testing Library, Jest 
- Back-end: Jest
