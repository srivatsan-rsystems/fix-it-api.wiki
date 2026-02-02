## Summary
**FixIT** is an application to assist the IT Help Desk Professional to reduce the load of redundant activities to enhance performance. It is integrated into Microsoft Copilot and acts as your first point of contact for IT support. 
*   Reduce the resolution time from days to minutes
*   Productivity Gain
*   Business Advancement

It will be installed and pinned inside Microsoft Copilot on your device. The IT Helpdesk resolution process can be simplified by pompts as below:
* Simply open Copilot and type: **FixIT**, what can you help me with?
* You can also ask specific questions like:
* “**FixIT**, fix my VPN connection.”
* “**FixIT**, install Adobe Reader via Company Portal.”
* “**FixIT**, check my IT ticket status.”

## Modules of the Application
The FixIT Application has two main modules as of now and will be brainstormed to include more as required:
* Helpdesk Module
* FixIT Core Module

These two modules are implemented as Microservices so that we can gain further control while integrating with the Copilot Agent via the MCP Tools. This makes the whole Agentic Service more robust so that the Services could be scaled as and when required.

## The Helpdesk Module

The Helpdesk module performs the operation for creating the Helpdesk tickets for the operations which the user wants to perform. Whenever a User wants to perform an operation, a ticket needs to be created for the same fir future reference. This process is handled by this module. A typical flow would be as follows:

<img width="222" height="532" alt="image" src="https://github.com/user-attachments/assets/77d248f1-c617-4409-8b6e-d6c649872532" />

## The Core Module
The Core Module performs the bulk of the process that does not require manual intervention, such as creating accounts, updating domain passwords etc. This module will have the Apis to perform the operations as well as basic redundant information related to IT, which the user might want to ask for.

## Security Implementation
The whole system is designed to work under the OWASP Security guidelines which recommends the following:
* Clearly define roles and responsibilities. Use policy based access wherever required. 

* Provide development teams with adequate software security training

* Implement a secure software development lifecycle

* Establish secure coding standards

* [OWASP Development Guide](https://owasp.org/www-project-developer-guide/) Project

* Build a re-usable object library
* [OWASP Enterprise Security API](https://owasp.org/www-project-enterprise-security-api/) (ESAPI) Project
* Verify the effectiveness of security controls

* [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) (ASVS) Project
* Establish secure outsourced development practices including defining security requirements and verification methodologies in both the request for proposal (RFP) and contract.