# Wireframes
All Users:
* [Home page screen](#home-page-screen)
* [Main sign up / login screen](#main-sign-up--login-screen)

Service seeker:
* [Sign up screen](#seeker-specific-sign-up-screen)
* [Post a job screen](#post-a-job-screen)
* [Dashboard screen](#dashboard-screen)

Service provider:
* [Place bid screen](#place-bid-screen)
* [Sign up screen](#provider-specific-sign-up-screen)
* [Dashboard screen](#dashboard-screen-1)

Rating System:
* [Rating system](#rating-via-site-private-messages)

System Administrator:
* [Administrator functions](#system-administrator--database-options)

## All Users
### _Home page screen_
![home page screen](https://dl.dropbox.com/s/cvrswc3nazyn89t/Home.png)<br><br>
**Associated User Stories:**
* US7 - Viewing FAQ
* US8 - Account Creation
* US19 - Logging in
* US28 - Logging out

**Associated Feedback/Adjustments:**
* This page should be showing a user as being logged in already, so the login at the top is irrelevant. 
* "Your stories" tab shouldn't be visible unless you're a Service Provider. Also clarify with client the purpose of this tab.

### _Main sign up / login screen_
![main sign up](https://dl.dropbox.com/s/v86t63dqdpil6cl/Sign%20up_Login.png)<br><br>
**Associated User Stories:**
* US8 - Account Creation
* US19 - Logging in
* US28 - Logging out

**Associated Feedback/Adjustments:**
* Has duplicate log-in items on this page, no need for the top bar one.

## Service Seeker
### _Seeker specific sign up screen_
![seeker sign up](https://dl.dropbox.com/s/o1wvaj97i4lzace/S_S%20Sign%20up.png)<br><br>
**Associated User Stories:**
* US8 - Account Creation

**Associated Feedback/Adjustments:**
* Single user account with two profiles. Only have to sign up with one, but can add the other profile to your account should you decide to become both seeker and provider. 

### _Post a job screen_
![seeker post a job](https://dl.dropbox.com/s/gt1xig6v1ik7wr9/Post%20a%20job.png)<br><br>
**Associated User Stories:**
* US12 - Job selection
* US21 - Service request
* US23 - New tag

**Associated Feedback/Adjustments:**
* Rating applies a filter to auto sort bids based on rating desired, pushing below-threshold ratings to the bottom. 
* Timeframe should be a calendar view instead of drop-down
* Differentiate/combine When & timeframe

### _Dashboard screen_
![seeker dash](https://dl.dropbox.com/s/rtzc3mxowdlte63/S_S%20Dash.png)<br><br>
**Associated User Stories:**
* US1 - Search based on location
* US2 - Search based on experience
* US3 - Search based on entity
* US4 - View recent postings
* US6 - View service providers rankings
* US12 - Selecting type of service
* US13 - View providers bids
* US14 - Selecting a provider
* US15 - Communicating with a provider
* US24 - Sorting bids
* US26 - Switch between service seeker/provider

## Service Provider
### _Place bid screen_
![place bid](https://dl.dropbox.com/s/rkxvtgdgnp7dmr8/Place%20bid.png)<br><br>
**Associated User Stories:**
* US16 - Service description
* US20 - Bidding on service requests

**Associated Feedback/Adjustments:**
* Name shouldn't need to be specified. Clarify idea with client before removing. 
* Timeframe again should be a calendar selection. Estimated date range that the job can be completed in.

### _Provider specific sign up screen_
![provider sign up](https://dl.dropbox.com/s/7hct608vjdxpjva/S_P%20Sign%20up.png)<br><br>
**Associated User Stories:**
* US9 - Skill selection
* US10 - Indicate experience level
* US16 - Service description

**Associated Feedback/Adjustments:**
* Change layout of the profession tab to allow multiple professions/skills. Can create a list at the top of entered professions/skills/services, with a button to add the entered details in. Can simply edit/remove already added ones. 

### _Dashboard screen_
![provider dash](https://dl.dropbox.com/s/hp5j478jbi3791e/S_P%20Dash.png)<br><br>
**Associated User Stories:**
* US11 - Browse available service requests
* US20 - Bidding on service requests
* US26 - Switch between service seeker/provider

### _Rating via site private messages_
**Associated User Stories:**
* US5 - Rating a service provider
* US27 - Rating a service seeker

**Associated Feedback/Adjustments:**
* Private messages are the way people will submit ratings or reviews on a provider after a job is completed. It will be sent to the system to add in the review. Combined since private message capability will be restricted somewhat to reviews and communication between seekers and selected provider. Client wants limited private messaging between people

### _System Administrator / Database Options_
**Associated User Stories:**
* US17 - Add/Remove user accounts
* US18 - Add/Remove descriptions/tags
* US22 - Review all posts before going live
* US25 - Follow up on seekers/providers