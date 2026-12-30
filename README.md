# Creating IAM Groups

## Objective
This project shows how to put IAM users into a group and give the group permissions, instead of attaching policies to each user one at a time. The lab creates an administrative group, adds an existing IAM user to it, and then signs in as that user to confirm the permissions work. It also creates a second user to prove the access is real. Managing access through groups makes permissions easier to review and change as a team grows.

## Skills Learned
- Creating a user group in the AWS Identity and Access Management (IAM) console
- Adding an existing IAM user to a group
- Attaching a managed policy to a group instead of to an individual user
- Checking group membership and the permissions that come with it
- Testing access by signing in as the IAM user and performing an administrative action
- Explaining why group-based permissions are easier to manage than per-user policies

## Tools Used
- AWS Management Console
- AWS Identity and Access Management (IAM)
- AdministratorAccess, an AWS managed job-function policy

## Steps

### Part 1: Logging In and Opening IAM
I signed in to the AWS Management Console with the root account, as the lab instructions asked. I searched for IAM in the top search bar and opened the IAM dashboard. From the left menu, I opened User groups, which showed that no groups existed yet.

![Ref 1: Console home after signing in as root](images/ref1.png)
*Ref 1: Console home page after signing in with the root account, with IAM in the recently visited list.*

![Ref 2: IAM dashboard](images/ref2.png)
*Ref 2: IAM dashboard showing the account ID and the resource counts.*

![Ref 3: Empty user groups page](images/ref3.png)
*Ref 3: IAM user groups page showing zero groups.*

### Part 2: Creating the Group and Attaching AdministratorAccess
I clicked Create group and named it IT481-Admin-Group. I added the IAM user IT481-Sid, which I created in the previous lab, to the group. I searched for AdministratorAccess, selected it, and attached it to the group rather than to the user. After I reviewed the settings, the group was created with the user as its only member.

![Ref 4: Empty Create user group form](images/ref4.png)
*Ref 4: Create user group form before any details were entered.*

![Ref 5: Group name entered](images/ref5.png)
*Ref 5: Group name IT481-Admin-Group entered, with the user not yet selected.*

![Ref 6: IAM user added to the group](images/ref6.png)
*Ref 6: IT481-Sid selected in the Add users to the group section.*

![Ref 7: AdministratorAccess selected](images/ref7.png)
*Ref 7: AdministratorAccess selected from the policy list, with the group set to be created.*

![Ref 8: Group created](images/ref8.png)
*Ref 8: Confirmation that IT481-Admin-Group was created, with the group listed on the User groups page.*

![Ref 9: Group details showing the user](images/ref9.png)
*Ref 9: Group details page showing IT481-Sid as the one user in the group.*

### Part 3: Signing Out of Root and Signing In as the IAM User
I signed out of the root account before testing the new permissions. I then opened the IAM user sign-in page, entered the account ID and the username IT481-Sid, and signed in with that user's password. The console showed that I was signed in as IT481-Sid.

![Ref 10: Signed out of root](images/ref10.png)
*Ref 10: AWS page shown after signing out of the root account.*

![Ref 11: IAM user sign-in details entered](images/ref11.png)
*Ref 11: IAM user sign-in page with the account ID, username, and masked password entered.*

![Ref 12: Signed in as the IAM user](images/ref12.png)
*Ref 12: Console home page signed in as IT481-Sid, with the account panel open.*

### Part 4: Verifying Administrative Access
While signed in as IT481-Sid, I checked the IAM dashboard and the user list. Then I created a new test user named IT481-Test-User-LAB4. AWS allowed the action and confirmed that the user was created, which showed that the permissions from the group were working. I then checked the new user's permissions page, which showed no policies attached to that user.

![Ref 13: IAM dashboard as IT481-Sid](images/ref13.png)
*Ref 13: IAM dashboard showing one user group and one user in the account.*

![Ref 14: IAM users list](images/ref14.png)
*Ref 14: IAM users page listing IT481-Sid and its group membership.*

![Ref 15: Test user name entered](images/ref15.png)
*Ref 15: Create user form with the test user name IT481-Test-User-LAB4 entered.*

![Ref 16: Review before creating the test user](images/ref16.png)
*Ref 16: Review and create page for the test user.*

![Ref 17: Test user created](images/ref17.png)
*Ref 17: Confirmation that the test user was created successfully.*

![Ref 18: Test user permissions](images/ref18.png)
*Ref 18: Test user's permissions page showing zero attached policies and console access disabled.*

### Part 5: Confirming the Permission Came From the Group
After the test, I opened the user details for IT481-Sid and checked its Groups tab. The tab showed that IT481-Sid is a member of IT481-Admin-Group, and that the group has AdministratorAccess attached. This confirmed that the permission came from the group membership.

![Ref 19: IT481-Sid group membership](images/ref19.png)
*Ref 19: Groups tab for IT481-Sid showing membership in IT481-Admin-Group and its attached AdministratorAccess policy.*
