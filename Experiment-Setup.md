## Experiment Wizard
The experiment setup process can be broken down into six parts: 
* [General Settings](#general-settings)
* [HTML Templates](#html-templates)
* [CDI Administration](#cdi-administration)
* [Consent Form](#consent-form)
* [Participant Form](#participant-form)
* [Experimental Task](#experimental-task)

*Experiment Wizard*
![Experiment wizard](https://i.ibb.co/K0tRn2S/4addexperiment.png)

### General Settings
_Fields in boldface are mandatory._
* **Experiment name** 
* **Sharing options** allow an experiment, including its 
participants and results to be made accessible to:
  * owner only (private), 
  * everyone (all registered users), or 
  * group members only.
* **Sharing groups** 
* **List selection strategy** determines how lists (different versions of an experiment) are distributed among participants. The options include:
  * least played (select the list with the least participants),
  * sequential (select lists according to the order they are added to an experiment), and 
  * random.
* **Wait to enable key/click response (ms)** defines the duration from the onset of each trial for which key presses/click responses should be disabled.
* **Recording option** defines the type of responses to be captured in each trial. The options include: 
  * key presses or clicks only, 
  * audio and key presses or clicks, or 
  * video and key presses or clicks.
* **Loading image** is an optional field, for specifying the image to be shown before the end page of an experiment, while media uploads are still in progress. This can be an image with a message asking participants to keep their browser windows open while the captured media are still being uploaded. 
* **Include pause page** provides the option to redirect participants to a pause page 
when they fail to complete an experiment within a given time or when the exit button is clicked during an experiment, instead of ending an experiment immediately. Pause events are recorded in the results.

### HTML Templates

![Templates](https://i.ibb.co/MphyBVD/4template.png)

The "Templates" section provides WYSIWYG (and source code - accessed via the "<>" icon on the toolbar) editors for customising the looks and text (e.g. language) of the experiment webpages, including the welcome page, browser compatibility check page, consent, participant, and CDI forms, webcam and microphone check pages, experimental task page, pause page, error page, and end pages. These fields are pre-populated with default HTML code that works as is. Alternatively, users can change the text (or button labels) as needed.  

### CDI Administration

![cdi](https://i.ibb.co/9nSyHKB/4cdi.png)

The "CDI Administration" section allows users to administer short-form CDIs ([Chai et al., 2020](https://doi.org/10.1044/2020_JSLHR-20-00361); [Mayor & Mani, 2019](https://doi.org/10.3758/s13428-018-1146-0)) as a part of the experiment. 

_Note:_ It is necessary to obtain information on the participant's age and sex in the participant form (configured in Demographic Information) as this is required to compute CDI estimates for the participant. The accepted age range must also match what is in the data files of the selected Instrument. 

### Consent Form

![Consent form](https://i.ibb.co/wzM7WRF/4consentform.png)

The "Consent Questions" section allows users to add consent questions in the consent form. These consent questions will appear on the consent form as mandatory yes-no questions, according to the order specified in the "position" field. There is no need to fill the "position" fields as these are automatically updated upon saving. To reorder the questions, users can simply drag and drop the questions without needing to manually update the "position" fields. 

_Note:_ Participants are only allowed to proceed with an experiment when all consent questions are responded with yeses, otherwise they will be redirected to the "Failed to obtain consent" page, which serves to provide an explanation to why they are unable to proceed with the experiment as well as the option to return to the consent form to make any changes.

### Participant Form

![Participant form](https://i.ibb.co/5LtT5f5/4participantform.png)

The "Demographic Information" section allows users to add items to the participant form.
* **Text** 
* **Required**: questions must be answered before the participant form can be submitted. 
* **Question type** and **Choices**
  * **text field** 
  * **integer field** 
  * **radio buttons**: options must be specified in choices as a comma-separated list
  * **drop-down list**: options must be specified in choices as a comma-separated list
  * **checkboxes**: options must be specified in choices as a comma-separated list
  * **number range**: requires min and max allowed values to be specified in choices as a comma-separated list and min must precede max in this list; appears on the participant form as an integer field but checks that the response falls within the specified range
  * **age (months)**: requires min and max allowed values to be specified in choices as a comma-separated list and min must precede max in this list; must be included and marked as a required question for experiments that administer CDIs; appears on the participant form as a Date field with an automatic check that ensures the participant falls within the required age range
  * **sex**: must be included and marked as a required question for experiments that administer CDIs; requires female and male values to be specified in choices as a comma-separated list and female must precede male in this list; see also description for "radio buttons"
* **Position** fields determine the order in which the form fields or questions appear on the participant form and are automatically updated. Items can be reordered using drag and drop as well.

### Experimental Task

An experimental task design is made up of four layers:
* lists,
* outer-blocks,
* inner-blocks,
* and trials.

In general, experiments have lists, lists have outer-blocks, outer-blocks have inner-blocks, and inner-blocks have trials.

#### Lists

![List](https://i.ibb.co/WgD5Dwb/4listitem.png)

Each list may represent different versions of the experiment or different conditions of a between-subjects experiment. As each experiment has its own unique URL, an added benefit of having multiple lists instead of having multiple experiments is that only a single URL needs to be sent to all participants or parents of participants and e-Babylab automates the distribution of participants among different versions of an experiment.
* **List name**
* **Global timeout** is the maximum duration allowed for participants to complete the entire 
experimental task. If no time limit is required, this can simply be a very large number. 
* **Do not include this list** temporarily "deactivates" a list (i.e. to stop a list from being distributed to future participants) 

#### Outer-Blocks

![Outer block](https://i.ibb.co/zFbphRt/4outerblock.png)

Outer-blocks are presented in a fixed order according to the "Position" field (automatically updated; use drag and drop to reorder). Having outer-blocks allow inner-blocks to either be randomised or presented in a fixed order, thereby increasing the flexibility in designing experimental tasks.

#### Inner-Blocks

![Inner block](https://i.ibb.co/LCJYxT0/4innerblock.png)

Inner-blocks allow users to organise different phases of an experimental task into different blocks, such as training, familiarisation, and test. 
* **Label**
* **Comment**
* **Background colour** sets the background colour of all trials within the inner-block; use either hex colour codes or the colour picker provided
* **Randomise trials** determines whether trials within the inner-block should be presented in a random order
* **Position** determines the order in which the inner block is presented within its outer-block, unless inner-blocks are set to be randomised. Users can also drag and drop to reorder inner-blocks.

#### Trials

![Trial](https://i.ibb.co/VmP4m0g/4trial.png)

* **Label**
* **Code** 
* **Visual onset (ms)** determines the onset of the visual stimulus during a trial; when set at 0, the stimulus will be presented as soon as a trial begins.
* **Visual file**
* **Audio onset (ms)** determines the onset of the audio stimulus during a trial; when set at 0, the stimulus will be presented as soon as a trial begins.
* **Audio file**
* **User input** determines whether a participant's response is required to proceed to the next trial.
* **Response key(s)** define as a comma-separated list, the types of responses or specific keys that are accepted if a response is required (e.g. click, up, down, left, right, a, b, c, space, enter).
* **Maximum duration (ms)** is the time limit given to participants to respond in a trial or if a response is not required, the duration of a trial. If the visual stimulus is a video, this value is disregarded. If there is no time limit to respond, this can simply be a very large number.
* **Record media** determines whether media (and depending on the experiment-level _recording option_) should be recorded for a trial. 
* **Rows** and **Columns** values are only considered when "click" is defined in "response key(s)". These allow users to set an invisible grid layout with _x_ rows and _y_ columns so that the position of a click/touch on the screen (row, col) can be determined in addition to the click coordinates.  
* **Position** determines the order in which a trial is presented within its inner-block, except when trials are set to be randomised; trials can be reordered by using drag-and-drop.