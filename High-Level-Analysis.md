# High-Level Context Diagram
![](https://github.com/gcivil-nyu-org/urban-thirfter/blob/develop/diagrams/urban%20thrifter.jpg)

# User Personas
## Help Seeker
An individual who would like to look up and reserve resources or add resource categories in their wishlist, file complaints regarding specific donation
## Donor
An individual or an organization who would like to post details about the resources and confirm the reservation, file complaints regarding specific donation
## Administrator
An individual who help with account management, send warnings and exercise rule when help seeker/ donor fails to comply with the user agreement

# Epics
## Registration
User Persona: Help Seeker \
Registering includes actions such as creating a unique username, password, and verifying their email/phone number. While registering, a help seeker will also have the ability to add up to 3 resource categories to their watchlist in order to receive notifications when the desired item is available.
### Activity diagram
![](https://github.com/gcivil-nyu-org/urban-thirfter/blob/develop/diagrams/registration_userstory.png)


User Persona: Donor \
Registering includes actions such as creating a unique username, password, and verifying their email/phone number. While registering, a donor will have to provide a drop off location which can be edited later on.
## Edit Profile
User Persona: Help Seeker\
Once a help seeker account is created, the user will have the ability to edit their registration information. This includes changing their password or email/phone number. If a user wishes to change their associated email/phone number, they will have to verify the new email address/phone number.

User Persona: Donor \
Once a donor account is created, the user will have the ability to edit their registration information. This includes changing their password, email/phone number, or drop off location. If a user wishes to change their associated email/phone number, they will have to verify the new email address/phone number. 
## Login
User Persona: Help Seeker and Donor \
Logging in requires a username and password. If the credentials do not match, the login fails.
## Delete Account
User Persona: Help Seeker and Donor \
Each registered user will have the ability to delete their account, removing all data associated with their profile.
## Access Interactive Map
User Persona: Help Seeker \
The help seeker will have access to an interactive map that shows existing resources, donations, and other sources. Each marker will clearly state what is being offered. When a request is accepted by the donor, the map will update with a pickup location for the help seeker.
## Search For Resources Under Different Categories
User Persona: Help Seeker \
Since a help seeker may be looking for a specific need, they have the ability to search the existing resource offerings to narrow down their search (using a search bar).
## Put Categories On Watchlist
User Persona: Help Seeker \
A help seeker can change their watchlist by adding or removing categories (limit 3).
## Receive Notifications
User Persona: Help Seeker \
A help seeker will be notified when a new offer is added to a category on the user’s watchlist.

User Persona: Donor \
Donor will receive notification of the reservation made by the help seeker

## Reserve The Offer
User Persona: Help Seeker \
On the interactive map, a help seeker can click a resource or donation and select to reserve it by choosing an available time slot

## Issue Complaint
User Persona: Help Seeker \
A help seeker is allowed to issue a complaint if there was a problem during an interaction with the donor or with picking up the donation. These issues vary from missing drop off times to potentially dangerous scenarios. If a donor receives too many complaints, they may be banned off the platform. 

User Persona: Donor \
The same goes for the other way around, a donor can review the whole process from the resource reservation stage till the resource is collected by the help seeker; this allows the donor to keep track of the resource they have donated and make sure that their donation was properly received.

## Chat
User Persona: Help Seeker \
Once an offer has been reserved by the help seeker and accepted by the donor, the help seeker and the donor will have the ability to interact with each other via the chat window. Through the chat, the donor and help seeker can interact and coordinate further about the donation process. (For example, the donor and help seeker can agree on a location-based on their comfort level or the help seeker can get to know more about the resource that has been reserved).

User Persona: Donor \
Once an offer has been reserved by the help seeker and accepted by the donor, the help seeker and the donor will have the ability to interact with each other via the chat window. Through the chat, the donor and help seeker can interact and coordinate further about the donation process. (For example, the donor and help seeker can agree on a location-based on their comfort level or the help seeker can get to know more about the resource that has been reserved).

## Post Details About The Donation
User Persona: Donor \
Once an account is created by the donor, if the donor is willing to donate a resource then details of the donation such as the photo, resource name, and quantity can be posted. Also, a dropoff location will be specified where the donor is willing to leave the resource.
## Photo Confirmation Of Dropoff
User Persona: Donor \
After the donor drops off the resource at the specified location, a picture can be taken and posted. This works as a form of confirmation that the resource has been dropped at the specified location and details of the resource can be seen clearly.
## Manage The Infrastructure
User Persona: Admin \
Admin have the responsibility to maintain the app’s functioning. If something breaks, the administrator is responsible for correcting things up.
## Issue Warning
User Persona: Admin \
If users do not show up for the donation for three times, the administrator sends a warning (automatic if possible) that the user’s account may be deactivated or deleted.
## Deactivate Or Delete User
User Persona: Admin \
If users do not comply with any of our policies (say do not show up for a donation trade(?) frequently) after a warning has been sent, the administrator deletes the user’s account.
## Address Complaints
User Persona: Admin \
If complaints of users (donors or help seekers) arrive in the form of posts, administrators notice the new posts and communicate with the users to solve the problem (via messaging within the app or email)