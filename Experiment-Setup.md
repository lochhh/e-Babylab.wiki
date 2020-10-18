## Experiment Wizard
The experiment setup process can be broken down into five parts: 
* [General Settings](#general-settings)
* [HTML Templates](#html-templates)
* [Consent Form](#consent-form)
* [Participant Form](#participant-form)
* [Experimental Task](#experimental-task)

The following figure shows the Experiment Wizard with enclosed alphanumeric labels added for reference purpose;
**1a – 1f** are the general settings of an experiment, while the collapsible sections **2 – 5** are settings relevant to
the four remaining parts of the experiment setup process respectively.

![Experiment wizard](https://i.ibb.co/J5h9sj0/2exp2.png)

### General Settings

The enclosed alphanumerics in the following description correspond to those in the figure above.

**1a** is a mandatory field, requiring an experiment to be named. 

**1b** allows an experiment, including its 
participants and results to be made accessible to: owner only (private), everyone (all registered users), or group 
members only. 

When multiple lists exist, **1c** determines how lists are distributed among participants. The options 
include: least played, which automatically selects the list with the least participants; sequential, which selects lists
according to the order they are added to an experiment; and random. 

**1d** defines the type of responses to be captured in every trial and the options include: key presses or clicks only, 
audio and key presses or clicks, or video and key presses or clicks. 

**1e** is an optional field, for specifying an image to be shown before the end page of an experiment, while media 
uploads are still in progress. This can be an image with a message asking participants to keep their browser windows 
open while the media captured are being uploaded. 

Instead of ending an experiment immediately, **1f** provides users the option to redirect participants to a pause page 
when they fail to complete an experiment within a given time or when the exit button is clicked during an experiment. 
This gives participants a chance to resume with an experiment and if they choose to do so, it will be indicated in the 
results.

### HTML Templates

The figure below shows the expanded "Templates" section after clicking on **2**. This section allows for customisation of the 
looks and text (e.g. language) of the experiment webpages, from the welcome page, to the consent and participant forms, 
error pages, the experimental task, until the end page. These fields are pre-populated with default HTML files provided 
by the tool. Alternatively, users can provide their own HTML files modified based on the defaults.

![Templates](https://i.ibb.co/4dq1fcR/2templates.png)

### Consent Form

The figure below shows the expanded "Consent questions" section after clicking on **3**, which provides users the option to 
include a consent form. Any consent questions added in this section will appear on the consent form as mandatory yes-no 
questions, according to the order specified in the "position" field. 

To reorder the questions, users can simply drag and drop the questions without needing to manually change the "position"
fields as these fields are automatically updated upon saving. An important point to note here is that participants may
only proceed with an experiment when all consent questions are responded with yeses, otherwise they will be redirected 
to the "Failed to obtain consent" page, which by default provides an explanation to why they are unable to proceed with
the experiment as well as the option to return to the consent form to make any changes, in case they have a change of 
mind.

![Consent form](https://i.ibb.co/HVyXLP5/2consent.png)

### Participant Form

The figure below shows the expanded "Demographic information" section after clicking on **4**, which provides users the option
to include a participant form. Unlike "Consent questions", different types of form fields or questions, including text 
fields, radio buttons, drop-down lists, checkboxes, and integer fields are allowed. 

By setting fields as "required" or "optional", users can also decide whether the form fields or questions must be 
answered before the participant form can be submitted. As with "Consent questions", the automatically updated "position"
fields determine the order in which the form fields or questions appear on the participant form.

![Participant form](https://i.ibb.co/18Vh48v/2demo-info.png)

### Experimental Task

An experimental task design is made up of four layers:
* lists,
* outer-blocks,
* inner-blocks,
* and trials.

In general, experiments have lists, lists have outer-blocks, outer-blocks have inner-blocks, and inner-blocks have trials.

#### Lists
The figure below shows the expanded "Lists" section view after clicking on **5**. Lists, being the outermost layer, allow 
users to have different versions of an experiment. 

As each experiment has its own unique URL, an added benefit of having multiple lists instead of having multiple 
experiments is that only a single URL needs to be sent to all participants or parents of participants and the tool 
automates the distribution of participants among different versions of an experiment.

The global timeout setting of a list defines the maximum duration allowed for participants to complete the entire 
experimental task. If no time limit is required, this can simply be a very large number. The option to temporarily 
"deactivate" a list (i.e. to stop a list from being distributed to future participants) is also available and is 
particularly useful in cases when a list has had enough participants and future participants are to be distributed to
other lists.

![List](https://i.ibb.co/bBzzfNc/2list.png)

#### Outer-Blocks

The figure below shows the expanded "Outer-blocks" section view. In an experimental task, outer-blocks, the second layer 
(after lists), are presented in a fixed order. Having outer-blocks allow inner-blocks to either be randomised or 
presented in a fixed order, thereby increasing the flexibility in designing experimental tasks. For example, when a 
trial includes the presentation of two visual stimuli, instead of one (a trial can only have a single visual stimulus),
this trial may be represented by an inner-block consisting of two trials, each presenting a visual stimulus. Without 
outer-blocks, all inner-blocks are either presented in a fixed or random order, but not both, which is not ideal since
introduction and/or training, and familiarisation blocks typically precede the test blocks and on the other hand, trials
within test blocks are typically randomised. As with "Consent questions" and "Demographic information", users can drag 
and drop outer-blocks to reorder them and the automatically updated "position" fields determine the order in which these
blocks are presented in an experimental task.

![Outer block](https://i.ibb.co/3pRqXhK/2outerblock.png)

#### Inner-Blocks

The figure below shows the expanded "Inner-blocks" section view. Inner-blocks make up the third layer of an experimental task
design and allow users to organise different phases of an experimental task into different blocks, such as training,
familiarisation, and test. Each inner-block has a label and users may decide whether the trials within an inner-block 
need to be presented in a randomised order. A comment field is provided for users' convenience.

Additionally, users may set the background colour of all trials within an inner-block using either hex colour codes or
the colour picker provided. The "position" field has the same function as that of an outer-block, that is, to determine
the order in which an inner block is presented within its outer-block, except when inner-blocks are set to be 
randomised. Users can also drag and drop to reorder inner-blocks.

![Inner block](https://i.ibb.co/CJLH78M/2innerblock.png)

#### Trials

The following figure shows the expanded "Trials" section view, again with enclosed alphanumeric labels added for 
reference purpose in the description that follows. This is the innermost and most crucial layer of an experimental task
design.
![Trial](https://i.ibb.co/Zc5yfwq/2trial.png)

**5a** ensures that each trial has a label.

**5b** determines the onset of the visual stimulus during a trial; when set at 0, the visual stimulus will be presented
as soon as a trial begins. 

Similarly, **5c** determines the onset of the audio stimulus (if present) during a trial. 

**5d** and **5e** are where users specify the audio and visual stimuli respectively. 

**5f** determines whether participants' response is expected in a trial. 

If expected, **5g** is where users define the types of responses or specific keys that are accepted. 

**5h** is the time limit given to participants to respond in a trial. If no response is to be expected, this value is 
disregarded. If no time limit is required, this can simply be a very large number.

**5i** functions the same as the aforementioned "position" fields, that is, to determine the order in which a trial is
presented within its inner-block, except when trials are set to be randomised. Likewise, trials can be reordered by 
dragging and dropping.