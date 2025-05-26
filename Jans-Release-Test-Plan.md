# Test Plan Document <!-- omit in toc -->


- [Introduction](#Introduction)
-  [Purpose of The Test Plan Document](#Purpose-of-The-Test-Plan-Document)
-  [CONFIGURATION/COMPATIBILITY Testing](#CONFIGURATION/COMPATIBILITY_Testing)
   -	[Test Risks / Issues](#Test_Risks/Issues)
   -    [Items to be Tested / Not Tested](#Items-to-be-Tested/Not-Tested)
   -	[Test Approach(s)](#Test-Approach(s))
   -	[Test Regulatory / Mandate Criteria](#Test-Regulatory/Mandate-Criteria)
   -	[Test Pass / Fail Criteria](#Test-Pass/Fail-Criteria)	
   -	[Test Entry / Exit Criteria](#Test-Entry/Exit-Criteria)
   -	[Test Deliverables](#Test-Deliverables)
   -	[Test Suspension / Resumption Criteria](#Test-Suspension/Resumption-Criteria)
   -	[Test Environmental](#Test-Environment)
-  [SYSTEM AND INTEGRATION TESTING](#SYSTEM-AND-INTEGRATION-TESTING)
   -	[Test Risks / Issues](#Test_Risks/Issues)	
   -	[Items to be Tested / Not Tested](#Items-to-be-Tested/Not-Tested)	
   -  	[Test Approach(s)](#Test-Approach(s))
   -	[Test Regulatory / Mandate Criteria](#Test-Regulatory/Mandate-Criteria)	
   -	[Test Pass / Fail Criteria](#est-Pass/Fail-Criteria)	
   -	[Test Entry / Exit Criteria](#Test-Entry/Exit-Criteria)	
   -    [Test Deliverables](#Test-Deliverables)	
   -	[Test Suspension / Resumption Criteria](#Test-Suspension/Resumption-Criteria)
   -	[Test Environmental](#Test-Environment)	
- [Test Plan Approval](#Test_Plan_Approval)
- [Appendix A](#appendix_A)
- [Appendix B](#appendix_B)


## Product Name: JANS-CLI
- **Product Line Portfolio:** Identity and Access Management Platform

## Introduction

## Purpose of The Test Plan Document
	Purpose of test plan document is to provide details on how testing process
	will be conducted for a given project.Its intended audience is the project manager,
	project team, and testing team.

## SMOKE/CONFIGURATION/COMPATIBILITY Testing
	Compatibility test is an assessment used to ensure a software application is 
	properly working across different databases,operating systems (OS), networks and 
	hardware.Compatibility testing is carried out to check the applications compatibility
	with different operating systems such as EL8,Ubuntu,Suse etc  using VM’s ,K8s.
	
------------------------------------------------------------------------------
| \#  | Item to Test | Test Description                     | Responsibility |
| --- | ------------ | ----------------------------------   | ---------------|
| 1   |  RHEL8       | install/configure JANSSEN on RHEL8   |           |
| 2   |  SUSE 15     | Install/configure JANSSEN on SUSE    |           |
| 3   |  UBUNTU(20,22,24)      | Install/configure JANSSEN on UBUNTU  |           |
| 4   |  Installation Verification| Installation Verification|           |
------------------------------------------------------------------------------

###  FUNCTIONAL TESTS

1) JANS-CLI-TUI
---------------------------------------------------------------------------------------------------------------------------
| \#  | Item to Test                      |        Test Description                                                        |
| --- | --------------------------------  | -------------------------------------------------------------------------------|
| 1   |  Attribute                        |     1 Gets a list of attributes	                                           | 
|     |                                   |	2 Add/update/delete/partially modify a new attribute                       |
| 2   |  Default Authentication Method    |     1 Gets default authentication method                                       |
|     |                                   |     2 Updates default authentication method                                    |
|3    | Configuration - Properties 	  |     1 Gets all Jans authorization server configuration properties              |
|     |                                   |     2 Partially modifies Jans authorization  server Application  configuration properties|
|     |                                   |     3 Returns persistence type configured for  Jans authorization server       |
|4    | Configuration - Fido2             |	1 Gets Jans Authorization Server Fido2 configuration properties            |
|     |                                   |	 2 Updates Fido2 configuration properties                                  |
|5   | Configuration - SMTP              |	1 Returns SMTP server configuration                                        |
|     |                                   |   2 Adds SMTP server configuration                                             |
|     |                                   |		3 Updates SMTP server configuration                                |
|     |                                   |		4 Deletes SMTP server configuration                                |
|     |                                   |		5 Test SMTP server configuration                                   |
|6   | Configuration - Logging           |	1 Returns Jans Authorization Server logging settings                       |
|     |                                   |	2 Updates Jans Authorization Server logging settings                       |
|7    | Custom Scripts		          |   1 Gets a list of custom scripts                                              |
|     |                                   |	2 Adds a new custom script                                                 |
|     |                                   |	3 Updates a custom script                                                  |
|     |                                   |	4 Deletes a custom script                                                  |
|8    | OAuth - OpenID Connect - Clients  |	1 Gets list of OpenID Connect clients                                      |
|     |                                   |	2 Create new OpenId connect client                                         |
|     |                                   |	3 Update OpenId Connect client                                             |
|     |                                   |	4 Get OpenId Connect Client by Inum                                        |
|     |                                   |	5 Delete OpenId Connect client                                             |
|     |                                   |	6 Update modified properties of OpenId Connect client by Inum              |
|9    |  OAuth - Scopes	                  |     1 Gets list of Scopes                                                      |                                     |     |                                   |     2 Create Scope                                                             |
|     |                                   |	3 Updates existing Scope                                                   |                                                |     |                                   |     4 Get Scope by Inum                                                        |
|     |                                   |	5 Delete Scope                                                             |
|10   |  User Management	          |	1 Gets list of  users                                                      |
|     |                                   |	2 Create a  user                                                           |
|     |                                   |	3 Retrieves  user by Id                                                    |
|     |                                   |	4 Updates an  user                                                         |
|     |                                   |	5 Deletes a user                                                           |
|     |                                   |	6 Search  user                                                             |
| 11  | service                           |     start/stop/restart all the services and container                          |
----------------------------------------------------------------------------------------------------------------------------

 2) JANS-CLI testing

```
Test JANS-CLI with All command line options for all products

```
3) API testing

```
Test API's with curl command
API test cases will be updated soon

```
4)jans-casa testing 
   ---------------------------------------------------------------------------------------------------------------------------
| \#  | Item to Test                      |        Test Description                                                        |
| --- | --------------------------------  | -------------------------------------------------------------------------------|
|  1   | Enable scripts                    |     enable otp/fido scripts                                                   |
|  2   | enable 2FA                       |     enable 2 scripts and enable 2FA                                            |
|  3   |  chang preferred method          |   change preferred method in 2FA and try to login and test                     |
|  4   | change passwd                    | change casa user passwd                                                        | 
|  5   |  upload plugins                   |      upload casa plugins  and test it                                         |
----------------------------------------------------------------------------------------------------------------------------
              
###  Test Approach(s)
	Follow instructions given on wiki page to install and configuration
	of JANSSEN application on different operating system.
        Install application on VM server with given hardware size.

###  Test Regulatory / Mandate Criteria

###  Test Pass / Fail Criteria	
	test passed without any error.

###  Test Entry / Exit Criteria
	Installation and configuration is Successful

###  Test Deliverables
	Test case PASS/FAIL
	
###  Test Suspension / Resumption Criteria
	Installation and configuration successful.

###  Test Environmental

##   SYSTEM / E2E TESTING

###  Test Risks / Issues
	It ensures that internal modules and components communicate properly.
	It performs regression testing on important connection points.
	
###  Items to be Tested / Not Tested
		
	ITEMS TO BE TESTED: JANS-CLI, JANS-CLI-TUI, JANS-CONFIG-API, JANS-CASA
	
###  Test Approach(s)
	Install JANS on different OS.
	Configure setup.
	Run above all Test scenarios manually.
	Run above Test scenarios using TUI mode.
        Run JANS-CLI commands on terminal
###  SYSTEM / E2E testing Flows:

----------------------------------------------------------------------------------------------------------------------------
| \#  | Flows to Test                      |        Test Description                                                       |
| --- | --------------------------------  | -------------------------------------------------------------------------------|
| 1   |  enable fido2                     |  enable fido2 and test using jans-tarp                                         | 
| 2   | enable otp                        |   enable fido2 and test using jans-tarp                                        |
| 3   | enable  2FA                       |    enable 2FA and test in jans-casa                                            |
| 4   | auth server  client  test         |           test device auth server  flow                                        |
| 5   | deploy agama                      | deploy agama flow and test it using jans-tarp                                  |                      
--------------------------------------------------------------------------------------------------------------------------
###  Test Regulatory / Mandate Criteria

###  Test Pass / Fail Criteria
	Test case PASS

###  Test Entry / Exit Criteria
	Entry: New Jenkins build passed
	Exit: test case pass

###  Test Deliverables

	TEST case PASS/FAIL report
	
###  Test Suspension / Resumption Criteria
	Errors occurred during testing
###  Test Environmental	
	VM machine with different OS ( ubuntu20,ubuntu 22,ubuntu 24, suse 15, RHEL8).
	K8s/Minikube.

##  Test Plan Approval
	The undersigned acknowledge they have reviewed the document and agree with
	the approach it presents. Any changes to this Requirements Definition will be
	coordinated with and approved by the undersigned or their designated
	representatives.
	Signature:
	Date:
	Print Name:
	Title:
	Role:
##  Appendix A: References
	The following table summarizes the documents referenced in this document.
	
	| \#  | DocumentName andVersion | Description | Location         | 
	| --- | ----------------------- | ----------- | ---------------- |
	| 1   |                         |             |                  |

##  Appendix B : Key Terms
	The following table provides definitions for terms relevant to this document.
	
	| \#  | Term       | Definition | 
	| --- | ---------  | ----- -----|
	| 1   |            |            | 

