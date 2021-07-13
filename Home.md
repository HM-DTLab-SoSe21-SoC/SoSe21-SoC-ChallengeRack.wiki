Last updated 11.7.2021

# Idea

The [Digital Transformation Lab](https://hm.edu/sites/dt_lab/) (DTLab)
currently works with a PDF based [intake
form](https://w3-mediapool.hm.edu/mediapool/media/baukasten/img_2/dtlab_1/dtl_dokumente_1/2020-11_DTLab_Challenge_Intake_Form.pdf)
to capture the most relevant information from a challenge sponsor and
with different Excel files (challenge pipeline, challenge overview per
semester) to manage the lifecycle. This approach is laborious,
error-prone and intransparent. Therefore, the idea is to capture
challenge proposals via an online form and store all relevant data in a
central database. This allows an easier management of challenges and
closer collaboration with all personas involved (challenge sponsor,
coordinator, and professor).

As [Cloud Innovation
Centers](https://aws.amazon.com/government-education/cloud-innovation-centers/)
(CICs) globally are facing a similar challenge, the goal is to develop a
solution that can be reused or at least adapted

# Challenge Lifecycle

![Challenge life cycle](https://w3-mediapool.hm.edu/mediapool/media/dachmarke/dm_lokal/dualesstudium_1/bilder_und_logos_dual/Innovationsprozess_Grid_Two_Third.png)

# Persona

**Challenge sponsor** -- the representative of a public sector
organization submitting a challenge to the DTLab.

**DTLab coordinator** -- an assigned coordinator at the DTLab who
manages a challenge along its lifecycle (qualification, matching etc.)

**Challenge taker** -- a person representing a team that takes on a
challenge, e.g. a teacher or a startup lead.

# Backlog

See Challenge Metadata for details on the data actually used to describe
a challenge along its lifecycle.

+-----+------+-----------------------------------+--------------------+
| **N | **Pr | **User Story**                    | **Comment**        |
| o** | io** |                                   |                    |
+=====+======+===================================+====================+
| 1   | High | As a challenge sponsor I want to  |                    |
|     |      | submit a challenge proposal to    |                    |
|     |      | the DTLab.                        |                    |
+-----+------+-----------------------------------+--------------------+
| 2   | High | As a DTLab coordinator I want to  | Use filters for    |
|     |      | get an overview of all current    | phase,             |
|     |      | challenge proposals.              | organization, tag, |
|     |      |                                   | date range etc.    |
+-----+------+-----------------------------------+--------------------+
| 3   | High | As a DTLab coordinator I want to  |                    |
|     |      | review a proposal, give it a      |                    |
|     |      | title and flag it with tags       |                    |
+-----+------+-----------------------------------+--------------------+
| 4   | High | As a DTLab coordinator I want to  |                    |
|     |      | qualify a challenge proposal.     |                    |
+-----+------+-----------------------------------+--------------------+
| 5   | High | As a DTLab coordinator I want to  |                    |
|     |      | score a challenge proposal        |                    |
+-----+------+-----------------------------------+--------------------+
| 6   | High | As a DTLab coordinator I want to  | We have predefined |
|     |      | set the type of a challenge       | types of           |
|     |      |                                   | challenges. This   |
|     |      |                                   | decision is key    |
|     |      |                                   | for the next       |
|     |      |                                   | steps.             |
+-----+------+-----------------------------------+--------------------+
| 7   | High | As a DTLab coordinator I want to  |                    |
|     |      | match a challenge proposal to a   |                    |
|     |      | challenge taker.                  |                    |
+-----+------+-----------------------------------+--------------------+
| 7a  | High | As a DTLab coordinator I want to  | Challenge status   |
|     |      | assign a challenge proposal to a  | is marked as       |
|     |      | challenge taker.                  | 'assigned',        |
|     |      |                                   | potential          |
|     |      |                                   | co-takers can      |
|     |      |                                   | still express      |
|     |      |                                   | interest to        |
|     |      |                                   | contribute         |
+-----+------+-----------------------------------+--------------------+
| 8   | High | As a DTLab coordinator I want to  | Replaces challenge |
|     |      | get an overview of all            | overview           |
|     |      | challenges/of a cohort            |                    |
+-----+------+-----------------------------------+--------------------+
| 9   | Me   | As a DTLab coordinator I want to  | Predefined set of  |
|     | dium | plan the key milestones for a     | milestone types,   |
|     |      | challenge.                        | e.g.               |
+-----+------+-----------------------------------+--------------------+
| 10  | Me   | As a CIC coordinator I want to    |                    |
|     | dium | update the phase and the          |                    |
|     |      | milestones of a challenge         |                    |
+-----+------+-----------------------------------+--------------------+
| 11  | Me   | As a challenge taker I want to    | Similar to 2, just |
|     | dium | get an overview of all current    | for a different    |
|     |      | challenge proposals.              | role and with      |
|     |      |                                   | fewer details.     |
+-----+------+-----------------------------------+--------------------+
| 12  | Me   | As a challenge taker I want to    | Metadata missing   |
|     | dium | express my interest to take on a  |                    |
|     |      | challenge or project.             | May be a           |
|     |      |                                   | 'like'/'favorites' |
+-----+------+-----------------------------------+--------------------+

# Requirements

-   Challenge intake needs to be integrated into DTLab website (embedded
    or link)

-   Support for multiple languages (at least German and English)

-   User management

-   Results will be published under an Open Source license

-   Prepare for reuse by other CICs

# Dialogs

  -----------------------------------------------------------------------
  Challenge Sponsor    Challenge intake
  -------------------- --------------------------------------------------
                       

  CIC Coordinator      Challenge overview (by cohort, overall)

                       Challenge details

                       

  Challenge Taker      Challenge overview (with limited information)

                       Challenge interest

                       Challenge plan
  -----------------------------------------------------------------------

# Flow of a challenge

# Challenge Metadata

The following list contains the necessary metadata to manage a challenge
along its lifecycle. Please note: The sections reflect a logical, but
not necessarily a chronological order.

  ------------------------------------------------------------------------------
  **Section**     **Title**        **Type**   **Description**
  --------------- ---------------- ---------- ----------------------------------
  |General         ID               Text       Unique identifier for challenge.
                                              Should be self-speaking, we need
                                              to define a syntax

  Lifecycle       Phase            Text       Phase of the challenge, e.g.
                                              Identify or Engage, see Challenge
                                              Lifecycle

                  Status           Text       Status of the challenge, e.g.
                                              qualified, matched, planned,
                                              assigned, started and published

  Sponsor POC     POC Name         Text       Name of the central POC.

                  POC Title        Text       

                  PoC Email        Text       

                  POC Phone        Text       

                  Opt-In           Boolean    Opt-in for further communication,
                                              e.g. DTLab newsletter

  Sponsor         Organization     Text       An Organization might have
  Organization    Title                       multiple POCs and challenges

                  Organization     Text       
                  City                        

                  Organization     Text       
                  Mission                     

                  Organization     Text       
                  Website                     

                  Submission Date  Date       The date the challenge proposal
                                              was submitted

  Challenge       Title            Text       To be filled out by CIC
                                              coordinator

                  Challenge        Text       In the format "Howe might we ...
                  Statement                   for ... so that ..."

                  Challenge        Text       
                  Description                 

                  Key Stakeholders Text       Who are the key stakeholders? Do
                                              the support the challenge?

                  Problem History  Text       What has the challenge sponsor
                                              already done to solve the
                                              challenge?

                  Challenge        Text       How does the challenge sponsor
                  Support                     plan to support the challenge
                                              (people, knowledge, data etc.)?

                  Leadership       Text       Does the challenge have leadership
                  Support                     support?

                  Criteria of      Text       When would a challenge be
                  Success                     successful for the sponsor?

                  Next Steps       Text       How does the challenge sponsor
                                              intend to turn results to life?

                  Tags             Text       List of tags, e.g. healthcare,
                                              sustainability. To be filled out
                                              by CIC coordinator. We should work
                                              with a taxonomy

  Qualification   Real-World       Boolean    
                  Problem                     

                  Cloud Potential  Boolean    

                  Co-Creation      Boolean    

                  Open-Source      Boolean    
                  Publication                 

  Scoring         Societal Impact  Integer    0-5 with 0 being the lowest and 5
                                              being the highest score. 0 is a
                                              blocker and disqualifies the

                  Level of         Integer    
                  Innovation                  

                  Feasibility      Integer    

                  Scalability      Integer    

                  Executive        Integer    
                  Support                     

                  Strategic        Integer    
                  Alignment                   

                  Digital          Integer    
                  Prototype                   

                  Score            Integer    

  Format          CIC Format       Text       

  Matching        Faculty          Text       Note that multiple professors
                                              might collaborate with their
                                              students. In that case we need a
                                              primary POC but also want to
                                              capture the other students

                  Professor        Text       

                  Email            Text       

                  Number of Teams  Integer,   
                                   optional   

                  Number of        Integer,   
                  Students         optional   

  Plan            Start Date       Date       

                  End Date         Date       

                  Cohort           Text       Eg. Winter Semester 21/22

                  Milestones       List       List of key milestones, e.g.
                                              workshops or final presentation

  Publication     Publication URL  Text       

                  GitHub URL       Text       

                  Publication Date Date       
  ------------------------------------------------------------------------------

# Questions

1.  How do we inform challenge takers?

Challenge takers without challenge 'like' challenge and input Email
Address when liking

2.  Do we give all professors access to the project rack?

Professors = Challenge takers without challenge can read and like all
challenges

3.  How do challenge takers inform the CIC about a challenge they want
    to take on?

Challenge takers without challenge 'like' challenge

4.  What roles (logins) do we want?

Roles:

DTLab coordinator -- login & rights to create, read, update, delete all
challenges

Challenge sponsor -- register & login, rights to create, read, update,
delete own challenges

Challenge taker without challenge - without login: read and like all
challenges (use persistent cookies for favorites list)

Challenge taker with challenge assigned -- login assigned by DTLab
coordinator; update challenge metadata contributing challenges

