---
title: LimeSurvey
sidebar_label: LimeSurvey
sidebar_position: 8
description: Create surveys in LimeSurvey, add them to your Open edX® course and analyze the results.
---

# LimeSurvey

**The best way to find out what people think? Ask them.**

LimeSurvey is an open-source survey tool that works inside your Open edX® courses. Use it to hear what your learners liked, where they struggled and what they'd wish for. Asking shows that you care. Acting on the answers shows that you mean it.

:::note
LimeSurvey is optional and may not be available on your platform at the moment. [Contact support](mailto:support@abstract-technology.de) to check.
:::

## Do I need LimeSurvey?

Maybe not! For small questions, Studio has simpler tools.

| You want to | Use |
|---|---|
| Ask one quick question | **Poll** in Studio |
| Ask a few simple questions with the same answer options | **Survey** in Studio |
| Test knowledge and give points | **Problem** in Studio |
| Use different question types, conditions or several languages | **LimeSurvey** |
| Compare answers before and after a course | **LimeSurvey** |

## Step 1: Create your survey

1. Sign in to the LimeSurvey admin area. You get the address and your login from your administrator.
2. Select **Create survey**, enter a title and select **Create survey** again.

   ![Form to create a survey in LimeSurvey](images/limesurvey/create-survey.png)

3. Open the **Structure** tab. Add a question group with **Add group**, then your questions with **Add question**.

   ![Survey structure in LimeSurvey with the Add question button highlighted](images/limesurvey/add-questions.png)

4. Open the **Settings** tab. Add a welcome text under **Text elements** and a privacy notice under **Privacy policy**.
5. Select **Preview survey** and test it yourself.
6. Note the **survey ID**. You find it in the list of surveys and next to the survey title.

   ![List of surveys with the survey ID highlighted](images/limesurvey/survey-id.png)

## Step 2: Choose the mode and activate your survey

Before you activate your survey, decide who can answer it:

| | Open-access mode | Closed-access mode |
|---|---|---|
| **Who can answer** | Anyone with the link | Only participants on the survey's list |
| **Good for** | Anonymous feedback | Knowing who has answered, or comparing answers |
| **Can responses be linked to learners?** | No | Yes |
| **Sent to LimeSurvey** | No learner data | Each learner's name, email address and an ID |
| **Extra setup** | None | Participants list, see below |

We recommend **open-access mode** unless you need to know who answered.

### Activate the survey

1. Check your questions again. After activation, you can't add or delete questions.
2. Open your survey and select **Activate survey**.
3. If your survey is anonymous, turn on **Anonymized responses** and leave **Save IP address** off.
4. Choose **Open-access mode** or **Closed-access mode**.
5. Select **Save and activate**.

![Activate survey window with open-access and closed-access mode highlighted](images/limesurvey/activate-survey.png)

### Extra setup for closed-access mode

Do this before learners open the unit:

1. In your survey, go to **Settings > Participants**. If you are asked, create the participants list.
2. Select **Manage attributes**.

   ![Survey participants page with the Manage attributes button highlighted](images/limesurvey/participant-attributes.png)

3. Add **one** attribute field. LimeSurvey names it `attribute_1`. It stores the learner's ID.

You don't need to add the learners. They are added when they open the survey.

:::warning
People answer more honestly when they know what happens with their data. Closed-access mode transfers personal data, so tell learners about it and check with your data protection officer first.
:::

## Step 3: Add the survey to your course

### Turn on LimeSurvey in your course (once per course)

1. In Studio, go to **Settings > Advanced Settings**.

   ![Settings menu in Studio with Advanced Settings highlighted](images/limesurvey/advanced-settings.png)

2. Find **Advanced Module List** and add `"limesurvey"`. If there are other entries, separate them with commas, for example `["h5pxblock", "limesurvey"]`.
3. Save your changes.

### Add the component

1. Open a unit and go to **Add a new component > Advanced > LimeSurvey**.

   ![Add a new component panel with Advanced highlighted](images/limesurvey/add-advanced-component.png)

2. Select **Edit** and fill in the fields:

   | Field | What to enter |
   |---|---|
   | **Display name** | A title for your survey |
   | **Survey ID** | The number from step 1 |
   | **Survey mode** | Open-access or closed-access, as in your survey |
   | **LimeSurvey URL, API username and password** | Leave empty, unless your administrator tells you otherwise |

3. Save and publish the unit.

:::warning
Never enter your personal LimeSurvey login in the component. Other members of your course team could see it.
:::

## Step 4: Test the survey

1. Open the unit in the LMS. The survey doesn't appear in Studio.
2. Complete and submit the survey.

   ![Example survey as learners see it](images/limesurvey/learner-view.png)

3. In LimeSurvey, open your survey and go to **Responses**. Your answer should be listed there.
4. Delete your test response before learners start.

## Step 5: Analyze the results

In LimeSurvey, open your survey and go to the responses and statistics.

**Responses** shows individual answers, which you can also export:

![Survey responses in LimeSurvey with three full responses](images/limesurvey/responses.png)

**Statistics** gives you a summary with charts:

![Statistics in LimeSurvey with a chart for each question](images/limesurvey/statistics.png)

## Make it worth their time

Every answer is a small gift from someone busy. Here's how to honor that:

- Keep it short: five minutes or less.
- Explain why you ask, and say thank you.
- Tell learners afterwards what you changed because of them.
- Place the survey before the end of the course, while learners are still active.
- Only ask for personal data you really need.

## For learners: finish a survey later

If your survey offers it, select **Resume later** and choose a name and password. To continue, open the survey again and select **Load unfinished survey**.

## Troubleshooting

| Problem | What to check |
|---|---|
| **LimeSurvey** is missing under **Advanced** | Is `"limesurvey"` in the Advanced Module List? If so, the plugin may not be installed. [Contact support](mailto:support@abstract-technology.de). |
| *"The survey is only visible from the LMS"* | This is normal in Studio. Open the unit in the LMS. |
| *"No survey participants table"* | The component is in closed-access mode, but the survey has no participants list. Create the list or switch to open-access mode. |
| Learners can't open a closed-access survey | Is the extra attribute (`attribute_1`) set up? |
| The survey is not available | Is the survey activated, and is today between its start and end dates? Is the survey ID correct? |
| The area is empty, or the page refuses to connect | [Contact support](mailto:support@abstract-technology.de). |

## Common questions

### Can the survey count towards the grade?

No. Survey answers aren't graded. Use a **Problem** component for graded questions.

### Can I use the same survey in several courses?

Yes, but all answers are collected together. Copy the survey in LimeSurvey if you want separate results.

## We're all ears, too

Is something unclear or missing here? [Tell us](mailto:support@abstract-technology.de). We take feedback as seriously as you do.

*Your Abstract-Technology team*
