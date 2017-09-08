SAFETAG has currently three main compiled products - an overview guide, the full guide, and a curricula to help  train new auditors.  The overview is the easiest place to start. The full guide is a comprehensive collection of not only the method-based objectives of the audit, but a variety of specific activities an auditor might choose to use and combine to achieve those.  The Curricula is an ADIDS-based approach to training on SAFETAG content (read more about the curricula content here: https://github.com/SAFETAG/SAFETAG/wiki/Curricula-Document-Template)

Within all of these are smaller chunks of content which are used across the full range of SAFETAG "products." The tables below map out what content chunks exist across which products, and what they are.

The Templates folder has sub-folders which provide the default files and indices for methods, exercises, and curricula content as defined below and at https://github.com/SAFETAG/SAFETAG/wiki/Curricula-Document-Template for the Curricula.

## Methods

Method content lives in a folder under the language (e.g. en/methods/method_name/...)

In addition to the content files below, each Method must also have two index files, a method_name.guide.md and a method_name.overview.md . The contents of these index files are generally the same for every method.  To have the method "included" in the SAFETAG build, these index files must be linked into the relevant master index file in the language folder (en/index.guide.md and en/index.overview.md).  See Activities below for how Activities are linked in to the methods.

Methods should operate at header 2 and 3.  The Method title is h2, and the major subheadings (below) are h3.  No additional header levels should be used.

|Section|ADIDS|Guide|Overview|Definition|
|---|---|---|---|---|
|Quote|-|-|-|No longer included in the compiled guides, but an introductory quote for the section|
|Summary|-|+|+|A short - two to three sentence - basic overview of the methodology|
|Information Flow|-|+|+|The "Flow of Information" shows the types of information that an audit activity builds upon (input), and the types of information that an audit activity may reveal (outcomes). As this information is acquired, earlier audit will have to be re-visited based upon this information|
|Guiding Questions|+|+|+|Each audit activity is guided by a small set of core questions. Key questions are included to help an auditor identify when they have acquired enough information and customize their approach while still collecting the correct types of information to support the organization|
|Output|-|+|-|What data or impact is expected from this method|
|Preparation|-|+|-|Any preparation, skills, or materials needed for the method as a whole.  Individual exercises will specify this more exactly.|
|Purpose|+|+|+|The justification for why this methodology is used.|
|Approaches|-|+|+|Many of these audit activities can be completed in multiple ways depending upon auditor skill and the organizational technical setup and capacity. The approach section includes a list of exercises that can be used to carry out parts, or the whole, of the information collection for an audit activity.|
|Activities|-|+|-|Specific activities to conduct in pursuit of this objective. See below|
|Resources|-|+|-|Recommended reading, references, and additional options for conducting this work|



## Activity Contents

Activity contents live in the exercises folder under the language folder, so en/exercise/exercise_name/...). Activity contents also have an index file (within the same folder, not above it as with methods).  The index file needs to be updated with the title of the activity but is otherwise the same across most activities.  To link an activity to a method, please update both the activities.md file in the method folder, and also add it directly to index.guide.md under the method. The current build process uses the index.guide.md link, but for content tracking, it's best to update both.

If adding an activity to multiple methods, select a primary method where it is the most relevant to that method's outputs, and for additional methods, link it in following this format:

```
<div class="boxtext">
#### Activity Title
Covered in full in Primary Method:
!INCLUDE "exercises/activity_title/approach.md"
</div>
```

Activities should operate at header 4 and below, the Activity title is h4, the major subheadings (below) are h5, so any headings within the content (most often used in the instructions/walkthrough file) must only be at h6.

|Section|ADIDS|Guide|Overview|Definition|
|---|---|---|---|---|
|Summary|-|+|-| A concise description of the exercise. This describes the vulnerability of class of vulnerabilities (e.g. "PHP is out of date") and its overall impact|
|Approach|-|+|-|The approach clarifies the more general steps, especially for cases where the walkthrough is very complex or involves multiple / parallel processes.  Also included when only referencing an exercise from a method, instead of including the full exercise.|
|Materials Needed|-|+|-|Optional, list of materials required for this activity|
|Considerations|-|+|-| Notes on safely carrying out the activity and protecting the data collected, as well as other challenges (psycho-social, legal, ethical) to be aware of|
|Walkthrough|-|+|-|A multi-use guide with concise instructions for a skilled technologist to replicate or prove the vulnerability.  This is used in the SAFETAG curricula, by auditors needing to recall that random flag for that one command without going online, and for the organization's technical staff to verify that this vulnerability has been addressed.|
|Recommendations|-|+|-|Sample text of common recommendations for how to address vulnerabilities identified through this activity; e.g. "Work with the webmaster to update PHP and/or migrate to a hosting system which manages this automatically...")|

## Front & Back Matter

These sections operate at header level 1, and for the most part should be included in any custom creation of SAFETAG products.

|Section|ADIDS|Guide|Overview|
|---|---|---|---|
|Title Page|+|+|+|
|License|+|+|+|
|Introduction|-|+|+|
|Overview|||
|The Audit Life-cycle|+|+|+|
|"Metro" Map|+|+|+|
|Risk Assessment||+|+|
|Agency Building||+|+|
|Operational Security|-|+|-|
|Preparation|-|+|+|
|Appendices|-|+|-|
|Glossary|-|+|-|
|Disclaimers|-|+|-|
|How to Read This Guide|+|+|+|
|Footnotes|-|+|+|


## Reporting Contents

|Section|ADIDS|Guide|Overview|
|---|---|---|---|
|Quote|-|+|-|
|Summary|-|+|+|
|Guiding Questions|+|+|+|
|Output|-|+|-|
|Preparation|-|+|-|
|Purpose|-|+|+|
|Resources|-|+|-|
|Approaches|-|+|+||
-> Approach|-|+|-|
|-> Activity||||
|--> Summary|-|+|-|
|--> Instructions|-|-|-|
|--> Recommendations|-|-|-|
|--> Base Line Skills|+|+|-|
|--> Operational Security|-|-|-|