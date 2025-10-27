# Welcome to the SampleLibrary wiki



![Doc project ](https://assets.new.siemens.com/siemens/assets/api/uuid:21c08297-4973-4777-9af7-6c7d557d88b2/width:3840/quality:high/TIA-Portal-V19.png "Doc Project image ")




***


## Internal Navigation

[Git - Version Control ](#git_Section) 

[Workflow Diagram ](#Workflow_Section)

[Version Control Interface  ](#VCI_Section)

[GitHub Setup  ](#GitHub_Section)

[TIA Portal Setup  ](#Portal_Section)



***



# Git Repo

Git Used for Local Repo Management and Version Control 

<a name="git_Section"></a>

Git is a free software for Local Version Control and Management, this Git Repo is llinked with the online Github Repo where they push and pull so that they are both synchronized. 




[Git Download Page](https://git-scm.com/downloads
 "Git")


1. Download Git and Install to Program Files 

<img width="632" height="233" alt="image" src="https://github.com/user-attachments/assets/d1f5a149-015e-4fb9-8dd6-b61ce02ea003" />

2. Need to Add Git to Path 


<img width="531" height="134" alt="image" src="https://github.com/user-attachments/assets/19f50975-3826-4e68-8a70-804d4b8f402e" />

This ensures proper communication. 



<img width="671" height="1078" alt="image" src="https://github.com/user-attachments/assets/137c15d7-019b-4208-b2f0-9a4f81ee4fed" />


***


# GitHub Setup

Online Repo Needs to Be Set up and Linked with the Local Git Controlled Repo. 

This can be done from the command line. 
 

<a name="GitHub_Section"></a>




1. Create New GitHub Repository 


<img width="682" height="235" alt="image" src="https://github.com/user-attachments/assets/21c5b5c6-786b-4443-8c10-ad9838928860" />





2. Open Command Window . Create New Local Based Repository for File Sharing between TIA Portal. 


```bash
C:\Users\Current_User>    git init c:\Git_Repository

```
<img width="799" height="85" alt="image" src="https://github.com/user-attachments/assets/d9df7caa-b71a-4b37-9951-fff575918ed6" />


3. Configure GitHub Username and Email of Git instance ( Should be same as GitHub login Details) 

```bash

C:\Users\Current_User>    git config --global user.name  *UserName* 

C:\Users\Current_User>    git config --global user.email  *UserEmail@test.com* 

```



4. Change the current Working Directory to the Git_Repository 

```bash

C:\Users\Current_User>    cd c:\Git_Repository


```

<img width="605" height="83" alt="image" src="https://github.com/user-attachments/assets/db76e6ca-05a4-42b4-8191-4b58d5f635a1" />



5. Link Newly created Git_Repository with the actual web address of the Cloud GitHub Repository created earlier. 

```bash


C:\Git_Repository >    git remote add origin https://github.com/REPO PATH**


```


***



# TIA Portal VCI

Version Control Add-In for TIA Portal 
 

<a name="VCI_Section"></a>

Version Control interface add-in was needed for TIA Portal so that the application can communicate back and fourth with the Local Repo. 

[TIA VCI Connector](https://support.industry.siemens.com/cs/document/109773999/tia-portal-add-ins?lc=en-rs&dti=0
 "VCI")



1. Download VCI from Siemens Website 

<img width="914" height="619" alt="image" src="https://github.com/user-attachments/assets/b1ef4c23-33ef-4b3d-b6f2-f549afe99597" />


2. Extract Add-In and Drag into TIA Portal program Files -> AddIns Folder. 

<img width="822" height="132" alt="image" src="https://github.com/user-attachments/assets/4da7af4f-d5f1-4a77-81e5-fe26392d94b7" />


3. Go to Add-Ins section within TIA Portal application and Activate. 

<img width="393" height="520" alt="image" src="https://github.com/user-attachments/assets/c875c83b-1ccc-44b4-b000-a56e53d0e53e" />







***



# TIA Portal Setup

Required setup from withing the TIA Portal Application
 

<a name="Portal_Section"></a>


1. Open TIA Portal Project 


<img width="505" height="547" alt="image" src="https://github.com/user-attachments/assets/d086cdf3-b527-4fb7-9409-600433c6c8bb" />


2. Navigate to Version Control Interface and Add New


<img width="366" height="100" alt="image" src="https://github.com/user-attachments/assets/25fe5eaf-ea67-4d02-b2a2-87809654fba1" />


3. Hit Configure Workspace. 



<img width="1054" height="207" alt="image" src="https://github.com/user-attachments/assets/e354611c-6fea-4a19-aa87-e1315148d640" />


4. Add Git_Repository as the workspace path , also select Version Control Add-In. 



<img width="685" height="557" alt="image" src="https://github.com/user-attachments/assets/02069f59-1e61-4400-8905-c219cdae51b8" />



5. Can Now Drag and Drop to and From the Local Repository Folder via Workspace. 




6. *IMPORTANT need to ensure UserDocumentation Folder ( Created In Other Steps) is saved withing the Git_Repository folder. 


<img width="904" height="425" alt="image" src="https://github.com/user-attachments/assets/8ec3ded1-46c2-4018-ad84-905d6cf1fb90" />


7. Back in Workspace should be able to Monitor Project and Repository , also will show if they match or not. 


<img width="698" height="452" alt="image" src="https://github.com/user-attachments/assets/c77504b0-65c2-4f7d-9040-bfa46566b604" />

<img width="941" height="287" alt="image" src="https://github.com/user-attachments/assets/e799dedf-b693-44b1-9022-fbee3c63ca22" />




8.  Extra Step - Setting Location of User Defined Documentation. 

Navigate to Settings in TIA portal and Under general select relevant path for User Documentation. 


<img width="855" height="320" alt="image" src="https://github.com/user-attachments/assets/b0fd7232-fa8c-4f7d-9fdb-606088989b4d" />






***

# Example Workflow - Full Project 

A Rough Diagram of the proposed full system workflow is shown below : 

<a name="Workflow_Section"></a>


### Sample Library to Test Functionality of GitHub Linked Repo for TIA Portal. 
![Proposed](https://github.com/user-attachments/assets/26980ffc-5887-43e6-9903-02fc6fb96f36)





