## Background
SAFETAG is a community resource built by many contributors and we welcome edits, updates, new content, and constructive dialogue from all members of the community of organizational security practitioners. This documentation is provided to guide you on the steps to take in order to contribute to SAFETAG. 

## General Guidelines on Contribution
Safetag.org is built on the Gatsby static-site framework and uses Netlify CMS as a back-end to manage the guide's text directly in the browser. This is the preferred way to submit edits and new content as it will handle the git magic and build tests and be submitted to repository maintainers for review. If you do prefer to edit directly in repository source files, you can edit site markdown files in [/content/](https://github.com/SAFETAG/SAFETAG/tree/main/content) and submit pull requests.

To discuss proposed changes, review previous suggestions and discussions, or just leave a request or point out an issue, you can use the GitHub [Issues queue](https://github.com/SAFETAG/SAFETAG/issues). Alternatively, reach out to info@safetag.org to reach the project maintainers. You can also request an invite to the SAFETAG Slack, a space for practitioners and contributers to discuss organizational security work and the guide itself.


## Accessing the CMS 
You can access the Netlify CMS backend through the following steps:

1. Go to [guide.safetag.org/admin](https://guide.safetag.org/admin)
2. Log in with a GitHub account
3. Grant permissions to the SAFETAG app (authorizing via api.netlifyCMS)
4. Click 'Fork the Repo'
5. You will now have access to the Netlify CMS backend at [https://guide.safetag.org/admin](https://guide.safetag.org/admin). This gives you a graphical user interface to edit, update, and add SAFETAG content.

## Understanding the CMS and Content Types
When you log in, you will see a sidebar with various content types under the heading 'Collections':

![SAFETAG Collections screenshot](https://safetag.org/img/st-doc-collections.png)

Some of these are basically taxonomies and you can generally ignore them unless you have a need to add/edit to these. However, the collections which contain the main SAFETAG guide content are as follows:

1. **Methods** are the bigger phases/objectives of SAFETAG audits (such as Preparation, or User Device Asessment)
2. **Activities** are a menu of approaches which can be performed to collect and analyse data to achieve the objectives of the Methods. Activities exist in a hierarchy below Methods.
3. **Tools** are added when multiple software packages or strategies have walkthroughs to support an activity. Tools are hierarchically below Activities.
4. **References** are links to external resources, tools, and guides which may be useful to the auditor. They are grouped into categories and are displayed on relevant Methods pages.
5. **Guide Sections** contain opening/introductory and closing/appendix content for SAFETAG as well as various independent site pages.
6. **Blog posts** contain blog posts - great if you want to submit a guest post!

By navigating into these Collections you will see the list of contents of SAFETAG. You can also use the search box to find the content you wish to edit. 

To add a new piece of content, navigate into the Collection in which you wish to create a new item and click the **New (e.g: Tool)** button.

## Submitting new and edited content

### Required & Optional Fields

After opening the piece of content you wish to edit or create, you will see a set of sub-sections which you can edit using Markdown or using the Rich Text editor. Some of these sections are required, whereas others are optional. Most of the sections are self-explanatory and vary by content type. Find below guidance on fields across various content types which may require additional explanation.

Note that relational fields link to existing pieces of content. To add new content, first create the content in the relevant Collection type (e.g. Author, Skills Required, Tools), then link to it from the appropriate field.

__Method Fields__

- **Method Icon**: The SAFETAG brand contains icons to be used in different contexts. Select an appropriate icon from the media library.
- **Position**: Numerical ranking between 1-100 to determine order of display of Methods on the homepage.
- **Activities/References** - These are relational fields which link to another piece of content already existing on SAFETAG. 
- **Short Summary**: This field displays on the content cards which link to the page on other pages. This content field has a 160 character limit thus should be a succinct summary.

__Activity Fields__

- **Position**: Numerical ranking between 1-100 to determine order of display of Activities on each Methods page.
- **Authors**:  Relational field indicating author(s) of the activity. Add yourself to the Authors if you would like to be listed here.
- **Approaches**: Select one or multiple from Technical/Inteprersonal/Research approaches as relevant to the Activity.
- **Skills Required**: Select requied skills to perform the Activity.
- **Skills Trained**: Select skills which will be developed by the organization through conducting the Activity.
- **Remote Options**: Indicate whether the Activity can be completed remotely. Options include None (not possible), Partial (not all elements possible), With-Support (can be done if an on-site counterpart supports), and Complete (can be done totally remotely).
- **Time Required**: Estimation of the number of minutes it will take to complete the Activity, on average.
- **Organization Size Under**: Estimation of the maximum size of an organization for which the Activity is appropriate.

### Adding Images and Tables

To add an image, first upload the image using the Media menu item, which will add the image to the /img directory. For instance, if you upload a file named `newdiagram.png` it will be found at `https://www.safetag.org/img/newdiagram.png`.  You can then add the image into the content using markdown: `![Descriptive Text][URL]`. 

Tables can be added in Markdown format, see [specifications for instance from GitHub](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/organizing-information-with-tables) for examples.

### Submitting/saving your content
When you finish making your edits (or to return to it later) click '**Save'** on the top menu bar. On the back-end, this will make a git commit on a micro-branch of your personal fork of SAFETAG. If you are ready to submit your changes for review, click **'Set Status'** and change the document status from **'Draft' to 'In Review'.** This will open a pull request from your Github account containing your changes to be reviewed by the main SAFETAG repository maintainers.

You can review your edits which are in draft or submitted by clicking on the '**Workflow'** menu item from the main Admin page.

# Advanced - Plain ol' Git

If you prefer to contribute without using the Netlify CMS, you can clone the SAFETAG repository at [https://github.com/SAFETAG/SAFEETAG](https://github.com/SAFETAG/SAFEETAG) and use the workflow of your choice to create pull requests with your changes. The branch containing the text source is **guide-source** and you can find guide content within markdown files in the /content/ directory (see above for references to the sections contained in the folders). Note that the Netlify CMS approach is preferred as it is ‘on rails’ and less likely to produce errors.



