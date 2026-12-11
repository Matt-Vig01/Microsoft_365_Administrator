<h1 align="center">
 The Microsoft 365 Admin Center portal
</h1>

Inside Microsoft's cloud interface, we land on the the MS365 Admin Center. This gives us a compact, at a glance yet comprehensive overview of the features & services available in our tentant. This portal allows us to effectively create, manage  & assign licenses to our organisation's cloud based users. A **Student .onmicrosoft tenant** with 100 Entra ID P2 trail licenses was created for the illustrative purposes of this lab. 

<figure>
<img width="926" height="497" alt="Admin Center Home" src="https://github.com/user-attachments/assets/5b5945bb-b487-4133-82a5-33d59314d2d7" />
<figcaption>
   
*Figure 16:* Shown in this exhibit, the landing page of the **MS365 Admin Center**, this gives us an ***overview*** of the users that are in our organisation as well as information about the **Licenses** assigned to them. In the left hand pane, we are able to view the different user states: ***Active users***, ***Guest users*** & ***Deleted users*** (Recoverable for 30 days) By default not all items are visible, to display all of them, click on ***Show all*** at the bottom of the navigation pane. 
</figure>

# Licenses
<figure>
<img width="959" height="413" alt="Licenses " src="https://github.com/user-attachments/assets/686edb36-3de0-40ac-9999-2aabf1dc5d23" />
<figcaption>
   
 *Figure 17:* In the ***'Licenses*** section, we have an overview of all the purchased & currently active licenses. This allows us to keep track of how many licenses we have successfully assigned & how many licenses are available. 
</figure>

# Creating users
<h2>
Single user creation
</h2>

<figure>
<img width="1920" height="1080" alt="Active_users single" src="https://github.com/user-attachments/assets/9f457532-15ca-4f6a-be54-6eadd7885d6b" />
<figcaption>
   
 *Figure 18:* In the ***Active users** section, we click on ***add a user*** to begin the user creation process. 
</figure>

<h3>
Setting up the basics
 </h3>

 <figure>
 <img width="1920" height="1080" alt="Single User creation - Basic setup" src="https://github.com/user-attachments/assets/5bf46616-0efb-49e0-bf47-0d59de11ace0" />
<figcaption>
   
*Figure 19:* On this screen, we set our user's basic information, this includes **First & Last names**, **Display name** as well as their **Username @ the domain name** For the password creation, Microsoft will suggest an automatically generated password, this is optional. It is **recommended** that the user change their password when they first sign in.

<h3>
License assignments
 </h3>

  <figure>
  <img width="1920" height="1080" alt="Single User creation - License assignment" src="https://github.com/user-attachments/assets/0d7f3975-39f3-4a2f-ab2f-606c6ecdaea1" />
  <figcaption>
   
*Figure 20:* Select the appropriate license(s) for your user, certain license combinations may cause conflicts. It is imperative that you select the correct ***usage location*** as some products & services are only available in certain regions.

<h3>
Role assignments (optional) 
 </h3>

<figure>
<img width="1920" height="1080" alt="Optional role assignments" src="https://github.com/user-attachments/assets/e38bc0e0-2421-4ddc-bdf5-d07b7f901eac" />
<figcaption>
   
*Figure 21:* Before you successfully create your new user, you will be prompted to assign a role to them, this step is optional. If the individual is not assigned a role, they will be created as a simple user with **no** access to the Admin Centers.

<h3>
Some common examples of role assignments
 </h3>
 
 - **Global Administrator:** Has broad tenant-wide control, configuring domains & subscriptions. (Highest previledge)
 - **User Administrator:** Responsible for creating new user accounts, modifying attributes, assigning licensing licenses, etc. 
 - **Exchange Administrator:** Creation of mailboxes, managing distribution groups, mailflow, forwarding. 
 - **Sharepoint Administrator:** Creating & managing Sharepoint sites, site permissions, storage limits, access & sharing.  
 - **Teams Administrator:** Managing Teams & organisation-wide settings, messaging policies, guest access.
 - **Security Administrator:** Manage security configurations, review security alerts, identity & access. (Security-focused)
 - **Reader roles:** These roles have tenant-wide viewing access, however they are not able to make modifications.

<h2>
Bulk user creation
 </h2>
    
<figure>
<img width="1920" height="1080" alt="Active users_Multiple" src="https://github.com/user-attachments/assets/e52c392c-88d1-4889-ab18-d986ef981e6b" />
 <img width="1920" height="1080" alt="Multiple user creation" src="https://github.com/user-attachments/assets/47495966-ab50-4219-b1bb-868b40c0ebd4" />
<figcaption>
   
*Figure 22 & 23:* In the active users tab, select ***Add multiple users.*** This allows you to fill in the relevant information in the required fields simultaneously.

<h3>
Creation using a CSV file
</h3>

<figure>
<img width="959" height="412" alt="CSV creation " src="https://github.com/user-attachments/assets/6a609f89-a055-4ef7-b9e0-2b043327abe2" />
<figcaption>
   
*Figure 24:* Using the official template offered by Microsoft, it is possible to create over 100 users at once using a CSV file. All the relevant & required fields are already formatted.  

<p>
 Below, the link to the format sample provided by Microsoft (as shown in the exhibit above) 
</p>

[CSV_User_sample](https://1drv.ms/x/c/bcf587b7251101f9/IQDHfFPmGmt0QojnP9iZLtasAQh9x4aA7-999slnFelRWSo?e=oObIVJ)

<figure>
<img width="295" height="64" alt="Upload CSV file" src="https://github.com/user-attachments/assets/3d7b5c91-ff51-4e1d-a470-0875f329cb79" />
<figcaption>
   
*Figure 25:* Once you are happy with the input data click on ***'Browse'*** to ***'Upload CSV file with your user information'*** This import the data and allow you to assign their licenses & customise their attributes in the following steps. 

<h2>
Guest users
 </h2>
 
 Creating guest users allows your organisation to collaborate with external users or admin accounts belonging to another organisation, this feature enables the creation of a secure environment in which guest accounts have limited access to your organisations resources, however, just enough to complete the task at hand. These users are natively created in **Entra ID**

<figure>
<img width="308" height="383" alt="Guest_creation 2" src="https://github.com/user-attachments/assets/68b90033-ca1f-4305-8254-929b56e5538b" />
<figcaption>
   
*Figure 26:* 2 templates are available, select ***invite user*** you will then be prompted to fill out information in the relevant fields, remembering to specify the appropriate ***usage location.*** At the end of the creation process, an invite will be sent via email to the recipient, allowing them to securely access the intended resources.  

<h3>
Example of guest invite
</h3>

<figure>
<img width="672" height="460" alt="Guest_invite " src="https://github.com/user-attachments/assets/fc141861-04f8-481b-acdc-19487beb320e" />
<figcaption>
   
*Figure 27:* In the figure above is an illustration of a guest invite, clicking on ***View assignment*** will redirect you to the resources pages where various apps & features will be accessible. 

<h1>
 Groups in the MS365 Admin centre 
</h1>

The ***'Active groups'*** page of the admin centre provides us with an overview of the different group types that we are able to create. This allows us to better manage & organise users in a more time-efficient manner, for example, instead of having to assign a license to each and every user individually, we can add them to the appropriate security group to which the license is assigned. A more detailed look will later be presented in the **Entra ID Admin centre** 

<figure>
<img width="959" height="410" alt="Active_groups page " src="https://github.com/user-attachments/assets/a22300fb-1048-453f-8b73-c712756046a4" />
<figcaption>
   
*Figure 28:* As illustrated in the exhibit, we have an overview of the created groups 
