This user manual provides the guidance for the use of the CIDE application, currently available on this url:

HAOP version:

[https://pproo.azo.hr/cide/app/](https://pproo.azo.hr/cide/app/)

## User role types and rights
There are currently three target users groups (roles) defined within the CIDE application:

### 1. ROLE_CIDE_COORDINATOR
Inspection Coordinator: Providing the possibility to create the Coordinated Inspections and to read the Inspection records filled by the Specific Inspectors. Coordinator can delete an inspection that has no saved records yet.

This role provides the Coordinated inspector with the possibility to:
* Create a new coordinated inspection
* create a new specific inspection 
* delete a coordinated and/or specific inspection that has no saved records

### 2.ROLE_CIDE_SMS
Specific inspector group: This role offers Specific inspector with the possibility to:
Collect defined type of information for the specific inspections created by the Inspection Coordinator, particularly:
* Provide the Score for defined criteria and Note, where relevant
* Provide the information about the Open issues 
* Report: Uploading the report (in PDF, doc and docx format)

### 3.ROLE_CIDE_ADMIN
System administrator: Representing the role with full administration control on top of the system.

This role provides the Administrator with the possibility to:
* Create a new coordinated inspection
* create a new specific inspection 
* delete a coordinated and/or specific inspection that has no saved records

This manual is still a draft version, providing the information for the further testing and operational deployment phase.
Based on the outcomes and feedback received, documentation will be updated.

## Login 
In order to access the application functionality, users have to authorise via Login page, entering their credentials (login and password). The credentials will be provided by the administrator.

Login page url: [http://pproo.azo.hr/cide/app/#/login](http://pproo.azo.hr/cide/app/#/login)

_Snap 1: Login page:_
![Login page](https://github.com/HRSEVESOSK/cide-ionic-app/blob/master/user_manual/20190131_01.PNG) 

Default version of the app is availabe in Croatian language. There is also possibility to switch into the English version of the application, using the Swith button (highligted in yellow on next image)

_Snap 2: EN Login page:_
![Login page English](https://github.com/HRSEVESOSK/cide-ionic-app/blob/master/user_manual/20190131_02.PNG) 

After successfull authorisation, user will access the home page, providing the information relevant to his role.

_Snap 3: Home page:_
![Confirmation page](https://github.com/HRSEVESOSK/cide-ionic-app/blob/master/user_manual/20190202_01.PNG)

## Establishment search
After selecting the magnifier icon,![magnifier icon](https://github.com/HRSEVESOSK/cide-ionic-app/blob/master/user_manual/20181022_05.PNG) user can access the page with the establishements.
 
_Snap 4: Establishements page screeenshot:_
![Establishments page](https://github.com/HRSEVESOSK/cide-ionic-app/blob/master/user_manual/20190131_04.PNG)

Establishements can be searched and filtered by the Name or by OIB. Establishements summary provides an information about the ID, OIB, Name of the establishement, Municipality, Address and access to the tools for specific inspections.

## Coordinated inspection creation
Coordination inspection can be created by the user role Inspection coordinator. After authorisation the role is visible via Home page with relevant role "ROLE_CIDE_COORDINATOR".

_Snap 5:Coordinator home page:_
![Coordinator home page](https://github.com/HRSEVESOSK/cide-ionic-app/blob/master/user_manual/20190131_03.PNG)

After entering into the Establishements section, coordinator can creat the new coordinated inspection via selecting the "+" sign![creating new coordinated inspection](https://github.com/HRSEVESOSK/cide-ionic-app/blob/25097d4649088582da0bff4e39dbb8b8e9281e6b/user_manual/20181023_00.PNG), Inspection coordinator can creat new Coordinated inspection.

_Snap 6: Creating new Coordinated inspection:_
![Creating new CI](https://github.com/HRSEVESOSK/cide-ionic-app/blob/master/user_manual/insert_coord_insp.png)

## Specific inspection creation
After creating the new Coordinated inspection, Coordinated inspector can create the new Specific inspection.

_Snap 7: Creating new Specific inspection:_
![Creating new SI](https://github.com/HRSEVESOSK/cide-ionic-app/blob/master/user_manual/new_coord_insp.png)


In the form for the new specific inspection, Inspection coordinator selects type of inspection (there are 13 different types of specific inspection under the coordinated inspections) and automatically the relevant organisation responsible for the particular Specific inspection is assigned.

_Snap 8: Specific inspection details:_
![SI Details](https://github.com/HRSEVESOSK/cide-ionic-app/blob/master/user_manual/select_spec_insp.png)

After filling up the information for the Specific inspection, summary table already contains the information about the first specific inspection for the particular Coordinated inspection.

Based on the type of the specific inspection selection appropriate organisation will be assigned based on the "[List of specific inspections and the corresponding institutions](https://github.com/HRSEVESOSK/cide-ionic-app/wiki/03-List-of-specific-inspections-and-the-corresponding-institutions)". 

_Snap 9: Example of first Specific inspection under the Coordinated inspection:_
![First SI under CI](https://github.com/HRSEVESOSK/cide-ionic-app/blob/master/user_manual/spec_insp_synt.png)

## Inspection report upload/download
Specific inspection final report can be uploaded by the Specific inspector for particular Specific inspection. Upload function is available under the particular Specific inspection record in the collumn "Report".

_Snap 10: Specific inspection report upload:_
![](https://github.com/HRSEVESOSK/cide-ionic-app/blob/master/user_manual/20181023_10.PNG)


In order to access already uploaded Specific inspection report, user can click download botton and save report on local drive.

_Snap 11: Specific inspection report download screeenshot:_
![](https://github.com/HRSEVESOSK/cide-ionic-app/blob/master/user_manual/20181023_13.PNG)

## Filling score for a specific inspection

In connection to the specific inspections, inspectors shall first select from the tools button with link to the Criteria and score sestion![](https://github.com/HRSEVESOSK/cide-ionic-app/blob/master/user_manual/20181023_16.PNG).
Consequently can select particullar criterium from the available codlist values. Where relevant, for each elementary criterium inspector can insert/update the note.

_Snap 12: Specific inspection score for criteria and note download:_
![](https://github.com/HRSEVESOSK/cide-ionic-app/blob/master/user_manual/20190201_01.png)

## Adding open issues for a specific inspection
In order to document specific issues related to the inspections, user can document these issues via separtate section, which can be launched by the green issue button![](https://github.com/HRSEVESOSK/cide-ionic-app/blob/master/user_manual/20181023_17.PNG).

Inspector can create and update issues realated to the inspectio via set of attributes:
* Issue description
* Accomplished according to the measures/prescriptions on the inspection minutes (Yes/No)
* Inspection conclusions/warnings – Deadline (date)
* Inspection conclusions/warnings – Accomplished (Yes/No)
* Indictment / misdemeanor warrant (text field -2000 characters)

_Snap 13: Open issue section screeenshot:_
![](https://github.com/HRSEVESOSK/cide-ionic-app/blob/master/user_manual/20190201_02.PNG)

## Deleting Specific inspection
If needed, specific inspection can be deleted. This can be done by the delete icon under the particular specific inspection only by the Admin or Coordinator.

_Snap 14: How to delete the specific inspection:_ 
![Deleting SI](https://github.com/HRSEVESOSK/cide-ionic-app/blob/master/user_manual/20190201_03.PNG)
Note: Specific inspection can be deleted only till information about the score and issue is inserted.


