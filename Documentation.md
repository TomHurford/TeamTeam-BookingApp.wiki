# Proposal: Ticket selling platform for university societies

## Project Brief
At KCL and other universities, societies typically host events that require the purchase of tickets. This allows the society to make sure their event can facilitate a certain number of people, or they can limit the capacity. There are various external ticket selling services, but these typically take a large cut of the ticket sale price (sometimes as high as 40%). The proposed software should be a free alternative that societies can use in order to easily sell tickets to students without having to loose a lot of money. The software should allow different societies to setup an account and create events they want to sell tickets for. Students should be able to use the software to view events and buy tickets. Payments can be made via third party payment gateways such as PayPal.

# Implementation

## Software Development Model 
- We are adopting an Iterative model approach to developing this application.

## Technology Stack
- React.js
- Node.js
- PostgreSQL
- Express.js

### Versions
- Node 18.13.0
- npm 9.3.1
- postgreSQL v15
- pgAdmin 4 v6.19

### Side Notes for Tech Stack
- Node Package Manager (NPM)
- Parcel Bundler
- Babel Compiler
- Jest JavaScript Testing
- Swagger API Documentation
- ES6 Linting (To be decided)

## Recommended Tools/Platforms
- Docker
- PgAdmin
- GitKraken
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
  - Users have access to sign-up, login, societies, contact and basket pages
2. **Sign up page**
  - Users are be able to sign up
3. **Login page**
  - Users are be able to log in
4. **Societies page**
  - Users can view the societies on offer 
  - The societies are organised into different categories (eg. sport, social...etc) 
5. **Contact page**
  - Users are able to contact administrators for help
6. **Basket page**
  - Users are able to view their basket of orders
  - Users can see their total payment amount 
7. **Event Description page** 
  - Users can click on an event on the home page to view an event's description
  - Here, users are able to buy multiple tickets of different types(eg. free tickets, £10 tickets...etc) for that event 
8. **Purchase page**
  - Users can view their past and upcoming orders
9. **PayPal page**
  - Location for the PayPal payment system 

## Testing
- We are employing Test-Driven Development when developing and testing our code.