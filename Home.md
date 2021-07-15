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

<table>
<colgroup>
<col style="width: 9%" />
<col style="width: 10%" />
<col style="width: 50%" />
<col style="width: 29%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>No</strong></th>
<th><strong>Prio</strong></th>
<th><strong>User Story</strong></th>
<th><strong>Comment</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>1</td>
<td>High</td>
<td>As a challenge sponsor I want to submit a challenge proposal to the DTLab.</td>
<td></td>
</tr>
<tr class="even">
<td>1a</td>
<td>Low</td>
<td>As a challenge sponsor I want to update a challenge proposal to the DTLab.</td>
<td></td>
</tr>
<tr class="odd">
<td>2</td>
<td>High</td>
<td>As a DTLab coordinator I want to get an overview of all current challenge proposals.</td>
<td>Use filters for phase, organization, tag, date range etc.</td>
</tr>
<tr class="even">
<td>3</td>
<td>High</td>
<td>As a DTLab coordinator I want to review a proposal, give it a title and flag it with tags</td>
<td></td>
</tr>
<tr class="odd">
<td>4</td>
<td>High</td>
<td>As a DTLab coordinator I want to qualify a challenge proposal.</td>
<td></td>
</tr>
<tr class="even">
<td>5</td>
<td>High</td>
<td>As a DTLab coordinator I want to score a challenge proposal</td>
<td></td>
</tr>
<tr class="odd">
<td>6</td>
<td>High</td>
<td>As a DTLab coordinator I want to set the type of a challenge</td>
<td>We have predefined types of challenges. This decision is key for the next steps.</td>
</tr>
<tr class="even">
<td>7</td>
<td>High</td>
<td>As a DTLab coordinator I want to match a challenge proposal to a challenge taker.</td>
<td></td>
</tr>
<tr class="odd">
<td><span style="background:#00FF00">7a</span></td>
<td>High</td>
<td>As a DTLab coordinator I want to assign a challenge proposal to a challenge taker.</td>
<td>Challenge status is marked as ‘assigned’, potential co-takers can still express interest to contribute</td>
</tr>
<tr class="even">
<td>8</td>
<td>High</td>
<td>As a DTLab coordinator I want to get an overview of all challenges/of a cohort</td>
<td>Replaces challenge overview</td>
</tr>
<tr class="odd">
<td>9</td>
<td>Medium</td>
<td>As a DTLab coordinator I want to plan the key milestones for a challenge.</td>
<td>Predefined set of milestone types, e.g.</td>
</tr>
<tr class="even">
<td>10</td>
<td>Medium</td>
<td>As a CIC coordinator I want to update the phase and the milestones of a challenge</td>
<td></td>
</tr>
<tr class="odd">
<td>11</td>
<td>Medium</td>
<td>As a challenge taker I want to get an overview of all current challenge proposals.</td>
<td>Similar to 2, just for a different role and with fewer details.</td>
</tr>
<tr class="even">
<td>12</td>
<td>Medium</td>
<td>As a challenge taker I want to express my interest to take on a challenge or project.</td>
<td><p>Metadata missing</p>
<p>May be a ‘like’/’favorites’</p></td>
</tr>
</tbody>
</table>

# Requirements

-   Challenge intake needs to be integrated into DTLab website (embedded
    or link)

-   Support for multiple languages (at least German and English)

-   User management

-   Results will be published under an Open Source license

-   Prepare for reuse by other CICs

# Dialogs

<table>
<colgroup>
<col style="width: 28%" />
<col style="width: 71%" />
</colgroup>
<thead>
<tr class="header">
<th>Challenge Sponsor</th>
<th>Challenge intake – <strong>Step-by-step Survey</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td></td>
<td></td>
</tr>
<tr class="even">
<td>DTLab/CIC Coordinator</td>
<td>Challenges overview (by cohort, overall), scoring, deleting unwanted information</td>
</tr>
<tr class="odd">
<td></td>
<td>Challenge details</td>
</tr>
<tr class="even">
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>Challenge Taker</td>
<td>Challenge overview (with limited information) – Challenge gallery, easy to browse</td>
</tr>
<tr class="even">
<td></td>
<td>Challenge expression of interest ‘add to favorites’ with Name, Email address, Level of interest, potential student group, and more (?)</td>
</tr>
<tr class="odd">
<td></td>
<td>Challenge plan – Favorites list</td>
</tr>
</tbody>
</table>

# Flow of a challenge

![Challenge flow chart](https://github.com/HM-DTLab-SoSe21-SoC/SoSe21-SoC-ChallengeRack/blob/main/Flow_of_a_challenge.PNG)

# Challenge Metadata

The following list contains the necessary metadata to manage a challenge
along its lifecycle. Please note: The sections reflect a logical, but
not necessarily a chronological order.

  <table>
<colgroup>
<col style="width: 14%" />
<col style="width: 22%" />
<col style="width: 14%" />
<col style="width: 48%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Section</strong></th>
<th><strong>Title</strong></th>
<th><strong>Type</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>General</td>
<td>ID</td>
<td>Text</td>
<td>Unique identifier for challenge. Should be self-speaking, we need to define a syntax</td>
</tr>
<tr class="even">
<td>Lifecycle</td>
<td>Phase</td>
<td>Text</td>
<td>Phase of the challenge, e.g. Identify or Engage, see Challenge Lifecycle</td>
</tr>
<tr class="odd">
<td></td>
<td>Status</td>
<td>Text</td>
<td>Status of the challenge, e.g. qualified, matched, planned, assigned, started and published</td>
</tr>
<tr class="even">
<td>Visibility</td>
<td>Visibility status</td>
<td>Int</td>
<td>Is this proposal visible in the challenge gallery? What parts are visible</td>
</tr>
<tr class="odd">
<td>Sponsor POC</td>
<td>POC Name</td>
<td>Text</td>
<td>Name of the central POC.</td>
</tr>
<tr class="even">
<td></td>
<td>POC Title</td>
<td>Text</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td>PoC Email</td>
<td>Text</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td>POC Phone</td>
<td>Text</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td>Opt-In</td>
<td>Boolean</td>
<td>Opt-in for further communication, e.g. DTLab newsletter</td>
</tr>
<tr class="even">
<td>Sponsor Organization</td>
<td>Organization Title</td>
<td>Text</td>
<td>An Organization might have multiple POCs and challenges</td>
</tr>
<tr class="odd">
<td></td>
<td>Organization City</td>
<td>Text</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td>Organization Mission</td>
<td>Text</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td>Organization Website</td>
<td>Text</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td>Submission Date</td>
<td>Date</td>
<td>The date the challenge proposal was submitted</td>
</tr>
<tr class="odd">
<td>Challenge</td>
<td>Title</td>
<td>Text</td>
<td>To be filled out by CIC coordinator</td>
</tr>
<tr class="even">
<td></td>
<td>Challenge Statement</td>
<td>Text</td>
<td>In the format “Howe might we … for … so that …”</td>
</tr>
<tr class="odd">
<td></td>
<td>Challenge Description</td>
<td>Text</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td>Key Stakeholders</td>
<td>Text</td>
<td>Who are the key stakeholders? Do the support the challenge?</td>
</tr>
<tr class="odd">
<td></td>
<td>Problem History</td>
<td>Text</td>
<td>What has the challenge sponsor already done to solve the challenge?</td>
</tr>
<tr class="even">
<td></td>
<td>Challenge Support</td>
<td>Text</td>
<td>How does the challenge sponsor plan to support the challenge (people, knowledge, data etc.)?</td>
</tr>
<tr class="odd">
<td></td>
<td>Leadership Support</td>
<td>Text</td>
<td>Does the challenge have leadership support?</td>
</tr>
<tr class="even">
<td></td>
<td>Criteria of Success</td>
<td>Text</td>
<td>When would a challenge be successful for the sponsor?</td>
</tr>
<tr class="odd">
<td></td>
<td>Next Steps</td>
<td>Text</td>
<td>How does the challenge sponsor intend to turn results to life?</td>
</tr>
<tr class="even">
<td></td>
<td>Tags</td>
<td>Text</td>
<td>List of tags, e.g. healthcare, sustainability. To be filled out by CIC coordinator. We should work with a taxonomy</td>
</tr>
<tr class="odd">
<td>Qualification</td>
<td>Real-World Problem</td>
<td>Boolean</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td>Cloud Potential</td>
<td>Boolean</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td>Co-Creation</td>
<td>Boolean</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td>Open-Source Publication</td>
<td>Boolean</td>
<td></td>
</tr>
<tr class="odd">
<td>Scoring</td>
<td>Societal Impact</td>
<td>Integer</td>
<td>0-5 with 0 being the lowest and 5 being the highest score. 0 is a blocker and disqualifies the</td>
</tr>
<tr class="even">
<td></td>
<td>Level of Innovation</td>
<td>Integer</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td>Feasibility</td>
<td>Integer</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td>Scalability</td>
<td>Integer</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td>Executive Support</td>
<td>Integer</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td>Strategic Alignment</td>
<td>Integer</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td>Digital Prototype</td>
<td>Integer</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td>Score</td>
<td>Integer</td>
<td></td>
</tr>
<tr class="odd">
<td>Format</td>
<td>CIC Format</td>
<td>Text</td>
<td></td>
</tr>
<tr class="even">
<td>Matching</td>
<td>Faculty</td>
<td>Text</td>
<td>Note that multiple professors might collaborate with their students. In that case we need a primary POC but also want to capture the other students</td>
</tr>
<tr class="odd">
<td></td>
<td>Professor</td>
<td>Text</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td>Email</td>
<td>Text</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td>Number of Teams</td>
<td>Integer, optional</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td>Number of Students</td>
<td>Integer, optional</td>
<td></td>
</tr>
<tr class="odd">
<td>Plan</td>
<td>Start Date</td>
<td>Date</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td>End Date</td>
<td>Date</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td>Cohort</td>
<td>Text</td>
<td>Eg. Winter Semester 21/22</td>
</tr>
<tr class="even">
<td></td>
<td>Milestones</td>
<td>List</td>
<td>List of key milestones, e.g. workshops or final presentation</td>
</tr>
<tr class="odd">
<td>Publication</td>
<td>Publication URL</td>
<td>Text</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td>GitHub URL</td>
<td>Text</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td>Publication Date</td>
<td>Date</td>
<td></td>
</tr>
</tbody>
</table>

# Questions

1.  How do we inform challenge takers?

Challenge takers without challenge 'like/add to favorites' challenge and input email and other information about themselves
Address when liking

2.  Do we give all professors access to the project rack?

Professors = Challenge takers without challenge can read/browse and like all
challenges

3.  How do challenge takers inform the DTLab(CIC) about a challenge they want
    to take on?

Challenge takers without challenge 'like/add to favorites' challenge

4.  What roles (logins) do we want?

Roles:
---

DTLab coordinator – login & rights to create, read, update, delete all challenges

Challenge sponsor – no login, just create challenge proposal

Challenge taker without challenge - no login: read and like/favor all challenges (use persistent cookies for favorites list)

Challenge taker with challenge assigned – login assigned by DTLab coordinator; update challenge metadata of challenges contributing to

