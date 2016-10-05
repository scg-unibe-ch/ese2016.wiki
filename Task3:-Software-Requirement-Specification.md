## 1. Write: SRS

For this assignment you are asked to write a [Software requirements specification](http://en.wikipedia.org/wiki/Software_requirements_specification) (SRS) document. 

This document contains an exhaustive description of the system that you will maintain. 
In this phase you need to focus on the needs expressed by your customer, ignoring any detail regarding how you will implement them.
First, write the SRS for the system-as-is. Then read the [requirement document](/scg-unibe-ch/ese2016/wiki/Project-Description) provided by the customer and incorporate the new requirements in the SRS. Note that the requirements are high level and vague. You need to talk to your customer and clarify things out. Get as much details as possible to remove any 

There are many templates that you can use. 
You are free to choose your favorite one or to define your own. 

The document that you will write is meant to work as a contract between you and your customer. 
The customer must be able to read it and understand if your vision of the project is aligned with his. 
Agreement on the content of the document is fundamental to the success of the project. 

Requirements are likely to change. Your customer might change his mind or come up with new requirements. <br>
The SRS <u>**must be kept up-to-date**</u> and will be graded at the end of the project.   

### Suggested template

This is a possible outline of an SRS document: 
- 1. Introduction
    - Purpose
    - Stakeholders
    - Definitions
    - System overview
    - References
- 2. Overall description
    - Use cases
    - Actor characteristics
- 3. Specific requirements
    - Functional requirements
    - Non-functional requirements (external, performance, etc.)

 
In section 1 you describe the system in general terms focusing on user goals, project stakeholders and terminology. 

in section 2 you define the system from the user perspective. 
This is typically done by writing use cases and describing typical user scenarios. 
Try to characterize your user, understand his needs and specify his interactions with the application. 

In section 3 you define all the [functionalities](http://en.wikipedia.org/wiki/Functional_requirement) that your application needs in order to fulfill the scenarios described in section 2. These are the features that your application must be able to provide in order to fulfill the expectations of your customer. In this section you also specify additional requirements (related to performance, interactions with other systems, etc..). 


### Use cases 

We strongly encourage you to use our [MS Word Template](https://docs.google.com/file/d/0B81H0dK9-m2JZkIwUjNhWC14azQ/edit?usp=sharing). 

This template contains two sections: 
* Diagram: contains a UML use case diagram providing an overview of all the use cases described in the document. This is useful to show the relationships existing between different use cases. 
* Use cases: contains all defined use cases. Each use case is specified in 9 points (see example). All these points are optional and should be filled out according to your needs. 

We recommend to start designing use cases starting from the user stories agreed with your customer. 
Start writing down a list containing the use cases you need. Use meaningful and active verbs to name the use cases. 

Remember: You are not limited to the user stories we gave to you.
Feel free to split and rearrange stories in order to obtain a more clear separation of the different actions that your user is allowed to execute. If a user story is complex, break it in more parts ! 

After writing the list, figure out the relationships drawing the UML diagram. 
As last step, write a detailed description of each use case using our example as a reference. 
An optional UML sequence diagram can be added for clarification if the use case is complicated. 

The Final use case document must be saved in your repository at the following location:  /Documentation/SRS <br>
Accepted file types: doc/docx/odt/pdf


### Resources

For more information on how to write good use cases: 
- ch. 6 Use cases - Applying UML and patterns, Larman, 3rd. edition 
- https://www.draw.io
- http://www.gatherspace.com/static/use_case_example.html
- http://www.readysetpro.com/whitepapers/usecasetut.html
- http://www.bredemeyer.com/pdf_files/functreq.pdf
- [J. Spolsky, Functional Specifications](http://www.joelonsoftware.com/articles/fog0000000036.html)