---
title: Superset dashboards
sidebar_label: Superset dashboards
sidebar_position: 4
description: Get to know your learners better with the Superset dashboards on your Open edX® platform. A friendly guide from the Abstract-Technology team.
---

# Superset dashboards

**Behind every number is a person.** Someone who signed up with good intentions, got stuck on question three, or finished your course late on a Sunday evening.

In a classroom, you see when people are lost. Online, you can't look into their faces. Superset gives you a little of that back: it shows you how your learners are doing, so you can be there when they need you.

You don't need to be a data expert. Bring your curiosity, and we'll show you the rest.

:::note
**Can't see any dashboards?** They need to be installed on your platform, and you need a course team or administrator role. [Write to us](mailto:support@abstract-technology.de) and we'll have a look together.
:::

## What happens behind the scenes

Four tools work together, but you only ever meet one of them: Superset. We take care of the others.

| Tool | What it does |
|---|---|
| **Open edX® platform** | Runs your courses and records what learners do |
| **Aspects** | Collects this data and prepares it for reports |
| **ClickHouse** | Stores the data in a fast analytics database |
| **Superset** | Shows the data as charts and dashboards |

Let's say Anna answers a quiz question. The platform records her attempt, Aspects connects it to her and your course, and it then becomes part of a chart about quiz results. What you do with that chart is the part no tool can do for you.

## What would you like to know?

Start with your question, not with the charts. Then pick the dashboard that answers it.

| You want to know | Dashboard | For |
|---|---|---|
| How is my course doing? | [Course Dashboard](#course-dashboard) | Course teams |
| Who may need help to finish? | [At-Risk Learners](#at-risk-learners) | Course teams |
| How is one learner doing? | [Individual Learner](#individual-learner) | Course teams |
| How do several courses compare? | [Course Comparison](#course-comparison) | Course teams, administrators |
| How well does this unit, problem or video work? | In-context analytics in Studio | Course authors |
| Is the analytics system working correctly? | Operator dashboard | Administrators |

Don't see all of them? That depends on your platform, your role and your privacy settings.

### Course Dashboard

Your course at a glance: who has enrolled, how active they are and how well they are doing. If you only have five minutes, start here.

![Course Dashboard with the number of learners and enrollment charts](images/superset/course-dashboard.png)

*Source: [Aspects documentation](https://docs.openedx.org/projects/openedx-aspects/en/latest/), [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)*

### At-Risk Learners

The people who could use a kind word. By default, these are learners who started the course, haven't passed yet and **haven't visited it for seven days or more**.

Please read this list with care. Being "at risk" is not a judgment. Some people are ill, on vacation or just very busy.

![At-Risk Learners dashboard with a list of learners and their last visit](images/superset/at-risk-learners.png)

*Source: [Aspects documentation](https://docs.openedx.org/projects/openedx-aspects/en/latest/), [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)*

### Individual Learner

A closer look at one person's progress, for example before you talk to them. It contains personal data, so please only look at what you need. Some platforms don't offer it for this reason.

![Individual Learner dashboard with a learner summary and page engagement](images/superset/individual-learner.png)

*Source: [Aspects documentation](https://docs.openedx.org/projects/openedx-aspects/en/latest/), [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)*

### Course Comparison

Several courses side by side. Use it to learn from the ones that work well, not to find out who "won".

![Course Comparison Dashboard with two courses](images/superset/course-comparison-dashboard.png)

*Source: [Aspects documentation](https://docs.openedx.org/projects/openedx-aspects/en/latest/), [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)*

## Open the dashboards

**For one course:** open the course in the LMS, then go to **Instructor > Reports**.

**For several courses:** open Superset and sign in with your platform account. The first time, select **Allow** to give Superset access.

For screenshots of these steps, see [Reports and analytics](/open-edx/admins/reports-and-analytics).

## Find what you're looking for

1. Open the **Filters** panel on the left.
2. Choose what you want to see, for example a course or a period.
3. Select **Apply filters**.

![Filters panel with the Apply filters button highlighted](images/superset/apply-filters.png)

*Source: [Aspects documentation](https://docs.openedx.org/projects/openedx-aspects/en/latest/), [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)*

Before you move on, select **Clear all**. A forgotten filter is easily mistaken for missing data, and it can happen to anyone.

### Filter with a chart

In many charts and tables, you can right-click a value and select **Add cross-filter**. Related charts then show only data for this value.

![Table with the Add cross-filter option highlighted](images/superset/cross-filter.png)

*Source: [Aspects documentation](https://docs.openedx.org/projects/openedx-aspects/en/latest/), [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)*

## Take your data with you

1. Open the menu (**⋮**) of a chart and select **Download**.
2. Choose a CSV or Excel file for data, or an image for a presentation.

![Chart menu with Download and the export options highlighted](images/superset/export-data.png)

*Source: [Aspects documentation](https://docs.openedx.org/projects/openedx-aspects/en/latest/), [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)*

:::warning
Your learners trust you with their data. Only download what you need, store it safely and delete it when you no longer need it.
:::

## Before you draw conclusions

Numbers look very sure of themselves. They aren't always right, so here is what we keep in mind:

| Remember | Why |
|---|---|
| **Don't add up daily learners** | Someone who is active on three days counts once each day. Adding the days counts the same person three times. |
| **Check what "completed" means** | It can mean reaching the passing grade, viewing all content or receiving a certificate. |
| **Check what "active" means** | Logging in isn't the same as learning. |
| **Playing isn't watching** | A video that was started wasn't necessarily watched to the end. |
| **Look at attempts** | A question can look easy if you count all attempts, but difficult if you count only the first one. |
| **Be careful with small groups** | With five learners, one person changes the result by 20%. |
| **New data takes time** | What just happened may not appear right away. |

## From a number to a conversation

This is where you come in. A chart can show you that something is wrong, but only a person can put it right.

| What you see | Possible reason | What you can do |
|---|---|---|
| Many enrollments, few active learners | Learners don't know how to start | Send a welcome email, improve the first unit |
| Many learners stop at the same point | The content is too long, difficult or broken | Test that unit, then shorten or explain it |
| Most learners fail the same problem | The question is unclear, or the answer is wrong | Check the problem and its feedback |
| Learners watch only part of a video | The video is too long | Split it into shorter parts |
| Some learners have gone quiet | They lack time, support or motivation | Send them a personal message |

:::tip
Data shows **what** happens, not **why**. The best way to find out why is still to ask.
:::

### A message you can send

Not sure how to start? Feel free to borrow these words and make them your own:

> Hi Anna,
>
> I noticed you haven't been in the course for a little while, and I wanted to ask how you are. Is there anything that's making it difficult to continue?
>
> If you'd like to carry on, Unit 4 is a good place to start and takes about ten minutes. And if now isn't the right time, that's fine too. Just let me know if I can help.
>
> Best wishes,
> *Your name*

## Missing something? Let's build it together

Every organization is different, and so are its questions. If the standard dashboards don't answer yours, talk to us. We can build charts and dashboards that fit the way you work.

These examples show what we'd talk about first:

| Example | What we need to agree on first |
|---|---|
| **From enrollment to first activity:** how many learners really start? | What counts as the first activity? |
| **Weekly return rate:** how many learners come back? | Which group of learners, and what counts as coming back? |
| **Difficult questions:** which problems do learners fail? | First attempt only, or all attempts? |
| **Inactive learners:** who has stopped learning? | After how many days? No login, or no learning activity? |
| **Completions:** how many learners finish? | Passing grade, all content viewed or certificate? |

[Get in touch](mailto:support@abstract-technology.de) and tell us in your own words:

- the **question** you want to answer, and the decision it will help you make
- which **courses and period** it should cover
- how you want to **filter** it, for example by course, date or organization
- **who** should see it, and whether they may see personal data
- **how often** you need it

It doesn't have to be perfect; a rough idea is enough to start a conversation. Not everything on the platform is recorded, so we first check what's possible and tell you honestly if something isn't.

## Who can see what?

- **Course teams** usually see data from their own courses only.
- **Administrators** can see data from all courses.
- **Learners** don't have access.

To give someone access, add them to the course team. See [Roles and permissions](/open-edx/roles-and-permissions).

A word of caution: a filter doesn't protect data. If someone must not see certain courses, change their role or ask us to restrict their access.

## Questions you might have

### Why is a chart empty?

Check your filters first. And if your course has just started, give your learners a little time. There's nothing to show until they get going.

### Why does my dashboard show old data?

Open the menu (**⋮**) of the chart and select **Force refresh**. Still old after a day? Then something may be stuck on our side. [Let us know](mailto:support@abstract-technology.de).

### Why are the numbers different from the Instructor Dashboard?

The two tools can count people differently, for example if they unenrolled, and may update at different times. For official grades, use the Instructor Dashboard.

### Can I see data from before the dashboards were installed?

Sometimes. [Ask us](mailto:support@abstract-technology.de) and we'll check what can be added.

### Can I change a dashboard myself?

Usually not. Course teams can filter and export, but not edit. Changes to standard dashboards can also be lost in an upgrade, so we create a separate version for you.

## We're here for you

Technology should serve people, not the other way round. That's what we work for at Abstract-Technology, with open-source software and a team you can actually talk to.

So if you're stuck, curious or simply not sure what a chart is telling you, [write to us](mailto:support@abstract-technology.de). You'll hear back from a human.

*Your Abstract-Technology team*

## Image sources

All images on this page are from the official [Aspects documentation](https://docs.openedx.org/projects/openedx-aspects/en/latest/) by the Open edX community ([image files on GitHub](https://github.com/openedx/openedx-aspects/tree/main/docs/_static)). They are licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Some images have been resized. They show sample data.
