TraceLab has a number of different session configuration options that can be set for a given user when creating a new ID (e.g. `PP-VR-03`). These condition identifiers have three components, and are separated by dashes. Here is an explanation of the different possible options for each.

## Primary Trial Type

The first component specifies the primary trial type for the participant. The different possible options are:


Option | Meaning
--- | ---
`PP` | The primary trial type for the participant will be **physical tracing** trials.
`MI` | The primary trial type for the participant will be **motor imagery** trials.
`CC` | The primary trial type for the participant will be **control** (button response) trials.

If the value of the `final_condition` parameter in the project's `params.py` file is set to something different from this value, the final block (for single-session participants) or final session (for multi-session participants) will consist of trials of that type instead.

## Feedback Type

The second component of the condition identifier specifies the type of feedback to be given to participants on physical tracing trials. The value of this component has no effect on motor imagery or control trials.

There are two types of feedback given for tracings in TraceLab: *drawing feedback*, which means that participants can see the line of their tracing while they trace, and *results feedback*, which means that at the end of each trial, participants are shown how accurate their tracing was by overlaying tt on top of the actual shape they were asked to trace. The condition identifier specifies which types of feedback (if any) you want a given participant to have:

Option | Meaning
--- | -----------
`VR	` | Participant is given both drawing feedback and results feedback.
`V`/`VX` | Participant is only given drawing feedback, with no comparison of tracings to target shapes post-trial.
`R`/`RX` | Participant is only given results feedback, with tracing lines not being visible until after the trial.
`X`/`XX` | Participant is given no feedback about their tracings.


## Session Count

The third and final component of the condition identifier specifies the number of total sessions that the participant will complete. This is important for two reasons:

1. It lets you know during analysis whether a participant completed all the sessions they were expected to
2. For experiments where the final session is different from others (e.g. consists of physical tracing trials instead of motor imagery trials), it lets TraceLab know when a participant has reached the final session so it can modify its behavour accordingly

The only restriction on this number is that it must be a non-zero integer (e.g. 1, 2, 5).


## Putting It Together

To illustrate the information above, here are some example condifition identifiers, along with a quick explanation of what they mean.

&nbsp;&nbsp;Example&nbsp;&nbsp; | Explanation
--- | ---
`PP-VR-03` | Specifies that the participant will complete three sessions of physical trials (unless an alternate trial type for the last session is chosen) and receive both types of feedback.
`MI-VX-02` | Specifies that the participant will complete two sessions of motor imagery trials, and that any physical trials the participant completes will give only immediate drawing feedback.
`CC-XX-01` | Specifies that the participant will complete a single sessions of control trials, and that any physical trials the participant completes will give neither type of feedback.