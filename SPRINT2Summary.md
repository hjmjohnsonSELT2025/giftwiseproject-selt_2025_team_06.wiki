[Home](Home)  - [Project Summary](ProjectSummary)  -  [Meeting Minutes](MeetingMinutes)  -  [SPRINT 1 Summary](SPRINT1Summary)  

___

# **Total Points Completed: 12**

Overview 

For this sprint, each of us selected 1-2 features to complete. We focused on some UI enhancements, login/sign up details, new pages for events (home page), user preference selection page for getting what the each user likes / dislikes and user profile page. 

This sprint included implementing the new Account Recovery flow, featuring the Recover Account page, Reset Password page, secure token generation, and controller logic. Database support for password-reset tokens and timestamps was added, along with a RecoveryMailer skeleton for future email delivery. Related Cucumber tests were also updated to align better with new changes. Additional work was also completed behind the scenes, such as organizing shared partials (navbar and footer), and updating the deployment environment so that Heroku correctly reflects database schema changes.

A few challenges were really based around the UI and backend. We had one table with inconsistencies on columns between two different pushes that just needed a quick follow up on. As well as the UI had some annoyances with the Navbar and Footer not aligning properly. This was fixed with adjustments to the html files that changed the view to be in for now, a much better spot.

In the next sprint, we plan to continue implementing more features, fix UI and make it look better. And most importantly, implement the AI model into our site to help pick out the best gifts for the events. The foundation is set for everything. Now is just the final implementations and changes to the UI to help it look more like a finalized product.

# EER Diagram
<img width="1066" height="841" alt="Sprint1_EERDiagram" src="https://github.com/user-attachments/assets/d45af0d6-3e96-40f1-b8a0-7cdff922b8be" />

# UI/storyboard sketches

## Landing Page
![IMG_3560](https://github.com/user-attachments/assets/8f7a915d-a146-4335-9b11-f7750e835b9d)

## Login Page
<img width="1526" height="1206" alt="PaperProto_Login" src="https://github.com/user-attachments/assets/5bcae0a8-1fdf-43f8-859a-bfa528c1da78" />

## Create Account Page
<img width="1532" height="1206" alt="PaperProto_CreateAccount" src="https://github.com/user-attachments/assets/e1cf4dad-307b-4ca9-8bd3-1e6d3e694413" />

## Event Creation
![Lo_Fi_Event_Creation](https://github.com/user-attachments/assets/093b35aa-71f8-4f86-bd75-92cd52b8810e)

## User Preferences Selection
![IMG_3684](https://github.com/user-attachments/assets/4edd4f17-1466-476b-902f-0ee7c78d6941)
