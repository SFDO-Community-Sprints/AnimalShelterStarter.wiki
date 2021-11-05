## 360 View for Animal Shelter
1. Adoption
1. Fostering
1. Donations (NPSP?)
1. Animal
> 1. Assessments
> 1. Movements
1. Inventory
> 1. Locations
> 1. Medicine
> 1. Reporting
1. Contacts (Personas)
> 1. Volunteer
> 1. Adopter
> 1. Foster
> 1. Advocates
1. Employees’ (internal staff) 
> 1. Director
> 1. Transporting
> 1. Animal Care
1. Programs (PMM?) or Cases
> 1. Cruelty Investigations
> 1. Domestic Abuse
> 1. Vet services provided
> 1. Trainings
1. Marketing (MC for NPSP?)
> 1. Social Media engagement

## Suggested Priorities:

1. Continue to gather needs/use-cases from organizations/shelters
1. Multi-Site Support
> 1. Risk not being accessible to larger organizations without this support
> 1. Could the sites be entered as Accounts the animals look up to? Internal Organizations vs. External Organizations. Could have account hierarchy with out of box functionality. 
1. Foster Functionality Enhancements
> 1. Create a separate object or identifier on Contact/Lead record? 
>> 1. Would allow proactive automation/matching. Match fosters to available animals or even programs/trainings based on foster/contact’s information
> 1. Foster Process - external user journey flow
> 1. Allow foster to update information online
1. Adoption Flow Enhancements
> 1. Allow external users to start adoption, submit application, upload files, etc
> 1. Setting criteria for a given animal based on external user info to flag  (ex. Animal A needs no children in the house).
1. Document how other existing products can be used with animal shelter pack to get a full 360 suite of functionality
> 1. Programs, Services delivered - PMM (free)
> 1. Donations, Grants, etc - NPSP (free)
> 1. Call Centres, Chat Bots - Service Cloud (paid)
> 1. External User Flows - Experience Cloud
1. Digital Experience Framework
> 1. LWC Components to support external user flows
>> 1. Customer can drag and drop to build own sites
>>> 1. Adoption application progress/process
>>> 1. Available animals (images and details)
>>> 1. Fostering application progress/process
>>> 1. Donate page
>>> 1. Can provide interests, experience, availability, locations, etc

## Technical Considerations
1. Convert Process Builders to Record-Triggered Flows
> 1. Consider using before apex trigger for same-record updates (ex. Location trigger - sublow of Animal - Block Capacity Calculations)
1. Consider replacing custom aura components (lightning datatable) with single related lists in page builder for Animal record page when Intelligent Related Lists is delivered (currently scheduled for Spring 22).
1. Make decisions on global picklist vs. separate objects with regards to Animal Types and Animal Breed (high volume of options). 
1. Remove references to “%%%NAMESPACED_ORG%%%” in apex. Code in a managed package does not need to use the namespace to refer to other packaged components (fields, objects). 
1. “Animal Actions” object - what’s the benefit of having its own object vs. just using tasks and/or events with custom fields added to them?