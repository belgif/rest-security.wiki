## Meeting 2022-04-20

* No progress has been made on the guide content since our last meeting. 
* Peter added additional comments on Github.
* A general observation is that the guide focuses primarily on M2M communications and not enough on SPA/mobile applications.
* Do we have people on the WG with knowledge and experience in REST security in the context of web/mobile applications?
* Regarding the dataClassification property (as discussed with the FISP guys): is it useful in practice?
* While on the one hand it forces developers to think about data classification and allows tools to automatically check for policy violations (e.g. at the proxy level), it seems tedious to add it to every request/response as it will probably be ignored by most anyway. If the disadvantages outweigh the advantages, this recommendation should be removed or replaced by something less burdensome (e.g. a mention in the OpenAPI document).
* Regarding the JWS/JWE requirement: perhaps the resource server signing the responses is sufficient (detached JWS) for most scenarios?
* Indeed, given our current maturity level and the technology landscape, MUST seems a bit too severe. Even in SOAP WS, signing and encryption are not always used (2-way SSL most of the time).
* Therefore, unless we get support or additional information from the industry, the recommendation in the guide will be downgraded to a SHOULD.
* Regarding the comment about converting the HTTP method to a URL suffix, Philipp will provide an example on the Github thread to facilitate discussions.
* A guy from the Italian government spontaneously contacted us on GitHub regarding a tool they developed to check OpenAPI documents for policy violations. 
* We will take a look at the tool and Italy's security guidelines, but it probably won't be used because SMALS is also developing a tool based on a different technology (which doesn't mean that we can't learn from it).
* Regarding the transition from the G-Cloud domain to the Belgif domain, the target was the end of April. Peter will check with Bart if this remains the case.

* Regarding the release of the guide, once we reach consensus on the existing rules, we should release it with a big "draft" warning and a call for feedback with a link to the GitHub repo. We hope this will increase activity a bit, as currently few people are contributing.

* BOSA is documenting OAuth vulnerabilities and may include them in a future version of the guide.


## Meeting 2022-03-08

* Validation of agenda
* WG progress since the last meeting
  * Improvements and clarifications have been done by Philipp according to the comments
  * Developer point of view for the security guideline has been requested from BOSA developers
* Overview of issues
  * There are 11 open issues.
  * Issues have been discussed.
* Topics to discuss
  * GCloud REST Guideline will be migrated under the Belgium domain. It won't be a GCloud guideline anymore. Accordingly, we are going to migrate our guideline to the new domain. 
  * A new issue will be created to update the broken references after the migration.
  * Anonymization of IDs in tokens has been brought into the discussion, but currently no one has any experience and use case for this. In the future, we might need to address this as part of our guideline. 
* Next meeting
  * The meeting has been scheduled for the 20th of April.

## Meeting 2022-01-11

* Validation of agenda
* WG progress since the last meeting
  * Reviewing the comments of pull requests
* Overview of issues
* Topics to discuss
* Next meeting: date and issues to discuss

## Meeting 2021-11-16

* Validation of agenda
* WG progress since the last meeting
  * Philipp updated the guideline and created a pull request
* Presentation of the pull request
  * Participants will review the pull request until the next meeting
* Overview of issues
* Topics to discuss
* Next meeting: date and issues to discuss

## Meeting 2021-09-14

* Validation of agenda
* Current WG status
* Review of pull requests
* Overview of new issues
* Issues to discuss:
* Next meeting: date and issues to discuss


## Meeting 2021-07-08

* Governance Tools for the Workgroup
  * Version Control: Git
  * Issue Tracking: Git
  * Documentation Format: AsciiDoc
  * Documentation Tool: IntelliJ IDEA
  * Workgroup Page: Git
* Discussion of the draft Security Guideline
* Open issues/New topics
  * G-Cloud guidelines to define infrastructure specific recommendations for a secure setup
  * The difference between using the Axway embedded IDP and an external specialized IDP
  * There is the question of whether or not it's worth dealing with AuthN/AuthZ concerns at the API level (especially in a zero-trust/cloud environment)
* Next meeting: 2021-14-09
