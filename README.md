# Basic Employee Onboarding (AD)(RBAC)

## Problem Statement
Jane Cooper reported that she was unable to access HR shared network resources. Her mapped network drives and desktop policies were different from those of her HR teammates. After investigating the issue in Active Directory, it was discovered that her user account was assigned to the wrong Organizational Unit (OU) and security group. As a result, she was receiving incorrect Group Policy settings and access permissions. The issue required correcting her OU placement and security group membership to restore the appropriate HR access.

## Solution Overview
I accessed Active Directory Users and Computers (ADUC) to investigate and correct Jane Cooper's account configuration. I moved her user account into the correct HR Organizational Unit (OU) and updated her security group membership from the incorrect group to HR-Users. I then reviewed her account settings and verified that she was assigned to the appropriate OU and security group. Finally, I captured screenshots to document the changes and confirm the successful resolution.

## Video Walkthrough
[Add your video walkthrough link placeholder here. You will record this tomorrow and update this link so visitors can see a live demonstration of your lab environment.]

## Tools Used
* Windows Server
* Active Directory Domain Services
* VirtualBox
* UTM
* RBAC
* GitHub

## Project Timeline
* Day 1: Domain creation and domain controller promotion
* Day 2: Organizational unit and security group design
* Day 3: User provisioning and RBAC implementation
* Day 4: Incident response and resolution (NMG-0047)
* Day 5: Documentation and case study packaging

## Key Accomplishments
* Built NMG.com domain from scratch
* Solved a mock ticket where a user was given the incorrect access 
* I fully documented my steps end to end
