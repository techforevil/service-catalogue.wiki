You can modify or add a service in two ways : 
* by directly messaging @techforevil
* by creating a new JSON file 

All the files live in this directory: 
https://github.com/techforevil/service-catalogue/tree/master/lib/projects

They can contain all manner of fields but ideally they'd have all the following:   

`"id":0,`  
`"name":"Name of Project",`  
`"description": "Description of project",`  
`"theme": "for example Childcare and parenting",`  
`"organisation": "for example Home Office",`  
`"sub-organisation": "for example Passport Office",`  
`"phase":"backlog, alpha, beta, live - always from small letter!",`  
`"alpha-assessment":"alpha report link",`  
`"alpha-date":"alpha assessment date",`  
`"beta-assessment":"beta report link",`  
`"beta-date":"beta assessment date",`  
`"live-assessment":"live report link",`  
`"live-date":"live assessment report",`  
`"liveservice":"link to service.gov.uk or gov.uk start page",`  
`"github":"github repo link"`  

If the service is intended for civil servants, is a platform/component etc also include  

`"facing":"internal"`  

At some point, a smarter or easier way of changing/adding info may happen! 