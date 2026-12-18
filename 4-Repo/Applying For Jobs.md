---
tags:
  - Plate/this
isActive: y
AP: "upload final resumes and cover letter to Drive"
priority: "A"
focusedSource: "updating resumes"
createdDate: 01-03-2026
---
## Description:
We have to make this a regular, weekly thing until we get a new job. And even then, we will make this a regular thing going forward. 

**2026-12-18**
Regarding our career, this is the basic plan: 
```mermaid
flowchart TD
X1[continue working at WebPros]
Branch{Laid off or fired?}
X2[IBEW JATC]
X2.1[continue studying tech and applying]
X3[Continue saving and applying]
    
X1 --> Branch
Branch -->|Yes| X2
X2 --> X2.1
Branch -->|No| X3
```


**2026-12-10**
We failed the Syllogist interview, we were not able to adequately discuss technical details of Playwright and Javascript as well as API-related topics. We got feedback from the interviewer, they suggested we review the following
 -  Javascript fundamentals: Classes, asynchronous 
 -  Typescript fundamentals
 -  API testing: REST, gRPC, & API testing with Playwright
 -  API authentication: reusable sessions and token storage solutions
 -  Playwright Annotations and their role in CI
 -  Performance testing: k6, JMeter, etc

**2026-09-25**
We need to determine a way to present our [[Tech - Software Development Philosophy]] work to employers. 
My initial thought is to simply create a React app that displays our reading progression, as well as the notes we've take so far on the books we've read. 
We can make a separate repo for this so that the GitHub Pages page will be unique. 

**2026-09-09:**
The following tree illustrates the shit we need to look at before we can finally update our resumes in a way that we will be able to discuss in interviews: 
 - [x] Nic-Meridian-work-summary
     - [x] Formbricks/user-flow-description
     - [ ] module-federation-description
     - [x] NVData description 
     - [x] TT2-description
         - [x] W3Schools React tutorial 
         - [x] components
         - [x] class
         - [x] props
         - [x] react.dev props 
         - [x] events
         - [x] Hooks


**7-14-2026:**
instead of applying via the job boards we should do an Internet search for "software companies in <State | region>" and then check the open positions those companies have listed in their careers pages. 


---

# Log
2026-12-18
Note: 
We have been following the procedure outlined in the **7-14-2026:** note above and it feels like a waste of time because we are finding very few jobs posts for jobs we're realistically qualified for. The time we're spending sifting through company careers pages can be better spent learning and improving our skills. 

Instead let's simply focus on the following when we spend time submitting applications:
 - comb LinkedIn job notification emails
 - reply to LinkedIn recruiter messages
 - comb Ziprecruiter job notification emails
The idea here ^ is to be submitting a steady consistent drip of applications, max 5 per session. This will consume minimal time, but allow us to remain actively applying. (We should have been doing this all along)

That said,we should do a could of things first: 
 - make more LinkedIn job post alerts
 - make more Ziprecruiter job post alerts
 - update Dice profile
 - update Robert Half profile




2026-11-14
Done
 - added links to GitHub repos to our resume:
      -  `useful`
      - `sde-agentic-workflow`
      - `software-philosophy`
  - reorganized SDET resume a bit
To Do
- add Work:Test Reliability project work to SDET resume 
    - include heavy mention of Testability 
- update SDE and SDET resumes according to our `learning/` studies 
- start applying 
    - look up tech recruiting firms/services in specific areas/regions 
    - look up tech firms in specific areas/regions

2026-10-31
Done:
 -  applied [[Lessons Learned in Software Testing]] and [[Software Development Philosophy PROJECT]] notes to our `sde-agentic-workflow`, commit `e51325e6f5df5` 
 - created a natural-language repo for our [[Lessons Learned in Software Testing]] and [[Software Development Philosophy PROJECT]] notes: `~/repos/software-philosophy`
To Do
- 

2026-10-30
Done: 
 - copied over stuff related to 
     - the `/label-react-nouns` skill
     - the `useful-config` 
     - the `useful-harness`  
 - implemented the `/label-react-nouns` skill for our Current Events react project
 - added all this ^ to a GitHub repo called `useful`
To Do
  - 

2026-10-03 (updated 2026-10-17)
Done
- reviewed and edited the experience section of SDET resume (updated copy is in Local_Temp)
     - uploaded this `.md` file to Google Drive
 - edited the SDE resume include
     - a summary of how we are going about learning the Meridian system, including the `/label-react-nouns` skill
     - a summary of the `llm-wiki` 
 - created the SDET Google Doc resume
    - copied the refined sections of each Google Doc resume to the other 
- finalized formatting and generated resume PDFs
- updated LinkedIn and Zip Recruiter profiles 
To Do
 - repo(s) to add to our resume
     - the `/label-react-nouns` skill, implemented for our Current Events react project
     - the `useful-config` stuff from work (see email)
     - the `useful-harness` stuff from work (see email)
     - Agentic Workflow (already on Github)
     - our software testing and [[Software Development Philosophy PROJECT]] notes (TDD, LLiST, software testing PDFs + previous software testing philosophy cover letter )


2026-10-02
Done
- made a work GitHub repo containing Vim and Git stuff we use at work
     -  .vimrc from temp_c4
     - bash worktree function + aliases
     - bash dragon prompt 
     - Claude code status bar
 - created SDE Resume Google Doc and fully edited the SDE bulle points
 - updated SDET resume summary and experience section using info from [[Lessons Learned in Software Testing]] and [[Test-Driven Development]] and [[Software Development Philosophy PROJECT]] notes 
 - uploaded updated copy of SDET resume to Google Drive
To Do
- review and edit the experience section of SDET resume (updated copy is in Local_Temp)
 - implement the `/label-react-nouns` skill for our personal React project, to include in our resume
 - edit SDE resume include
     - a summary of how we are going about learning the Meridian system, including the `/label-react-nouns` skill
     - a summary of the `llm-wiki` 
 - apply [[Lessons Learned in Software Testing]] and [[Software Development Philosophy PROJECT]] notes to work Claude


2026-09-26
Done
 - copied updated Meridian work summary over to personal laptop
 - used updated work summary to update resume
 - uploaded copies of SDET and SDE updated resumes from Local_Temp to Google Drive 
To Do
 - edit resumes in Google Drive 
     - use the SOFTWARE DEVELOPER IN TEST I section from SDET resume 
     - use the SOFTWARE DEVELOPMENT ENGINEER I section from SDE resume 
     - tailor the Summary section of each to the corresponding role
     - use the PDFs in Downloads/Software \Testing/ to improve the SDET resume
 - copy over our `/label-react-nouns` skill to include in our resume
 - edit SDE resume include a summary of how we are going about learning the Meridian system 
 - reread [[Lessons Learned in Software Testing]] and [[Test-Driven Development]] and [[Software Development Philosophy PROJECT]] notes 
     - edit resumes to include relevant info 
 - edit SDE resume to include link to Agentic Workflow GitHub repo
 - Make another GitHub repo containing Vim and Git stuff we use at work
     -  .vimrc from temp_c4
     - .bashrc aliases
     - Claude code status bar

2026-09-22
Done
 - read the assigned shit, including Formbricks user flow and flowchart
 - updated Meridian work summary
To Do
 - copy updated Meridian work summary over to personal laptop
 - use updated work summary to update resume to only include mention of the Meridian work we will focus on learning: 
     - the Databases hub work
     - the User Satisfaction and Theme Switch surveys
     - the WordPress install lifecycle 
 - copy over our `/label-react-nouns` skill to include in our resume
 - include a summary of how we are going about learning the Meridian system 
 - reread [[Lessons Learned in Software Testing]] and [[Test-Driven Development]] and [[Software Development Philosophy PROJECT]] notes 
     - use these to update resume
 - Add the SDE Workflow GitHub to our resume
 - Make another GitHub repo containing Vim and Git stuff we use at work

2026-09-19
Done:
 - finished initial survey of basic React (over the course of the last week or so at work)
 - began rereading our curated work summary
 - decided we will only care about studying/learning a few of the stories we've worked on over this year. These are what we will learn for the purposes of our resume: 
     - the Databases hub work
     - the User Satisfaction and Theme Switch surveys
     - the WordPress install lifecycle 
 - reread [[Lessons Learned in Software Testing]] and [[Test-Driven Development]] and [[Software Development Philosophy PROJECT]] notes 
     - use these to update resume
 - Add the SDE Workflow GitHub to our resume
 - Make another GitHub repo containing Vim and Git stuff we use at work
To Do:
 - study the above-mentioned ^ work
 - study the summaries of related topics we've asked Claude for (TT2, NVData, module federation, etc...)
 - update our resumes to only focus on these ^ bits of work 
 - reread [[Lessons Learned in Software Testing]] and [[Test-Driven Development]] and [[Software Development Philosophy PROJECT]] notes 
     - use these to update resume
 - Add the SDE Workflow GitHub to our resume
 - Make another GitHub repo containing Vim and Git stuff we use at work

2026-09-07
**Done:**
 - had Claude update resumes and cover letter using updated work summary I collected from work
 - reviewed updated resumes and cover letter
**To Do:**
 - review the *repos/learning/* work summary notes we have on our work machine
     -  then reword the work description sections in our resumes so that we are able to talk about work stuff in interviews
 - reread [[Lessons Learned in Software Testing]] and [[Test-Driven Development]] and [[Software Development Philosophy PROJECT]] notes 
     - use these to update resume
 - Add the SDE Workflow GitHub to our resume
 - Make another GitHub repo containing Vim and Git stuff we use at work

2026-08-12
**Done:**
Downloaded and reviewed the software testing PDFs we made at work earlier in  the year. 
Consolidated the various notes we have related to software testing in a dataview in [[Software Development Philosophy PROJECT]]
**ToDo:**
Point Claude at the software testing PDFs, our software testing notes, and our cover letter to generate a better SDET resume and cover letter
Continue reviewing and updating `Resume-SDET-UPDATED.md`, see BOOKMARK
Continue reviewing and editing the updated resume docs from Claude, specifically update the description of our AI workflow.

Copy over the newest changes we've made to the work workflow and update the public GitHub with those.


2026-08-10
**Done:**
Started reviewing and updating `Resume-SDET-UPDATED.md`, see BOOKMARK
**ToDo:**
Continue reviewing and editing the updated resume docs from Claude, specifically update the description of our AI workflow. Add the SDE Workflow GitHub to our resume. Copy over the newest changes we've made to the work workflow and update the public GitHub with those. Make another GitHub repo containing Vim and Git stuff we use at work. 


2026-08-03
**Done:**
Had Claude write `Resume-*-UPDATED.md` and `CoverLetter_SDE.md` files. Downloaded the SDE Workflow files and had Claude create a system of commands similar to what we use at work (see `repos/sde-agentic-workflow/`), created a public GitHub repo for this workflow.
**ToDo:**
Review and edit the updated resume docs from Claude. Add the SDE Workflow GitHub to our resume. Copy over the newest changes we've made to the work workflow and update the public GitHub with those. Make another GitHub repo containing Vim and Git stuff we use at work. 