---
title: Frequently asked questions
sidebar_label: FAQ
sidebar_position: 6
description: Quick answers for learners, course authors and administrators using the Open edX® platform.
---

# Frequently asked questions

**There are no silly questions here.** Everyone was new once, and if something is puzzling you, someone else has probably wondered about it too.

So have a look around. Your platform may look a little different from ours, as menus and features depend on your version and setup.

**Jump to:** [Learners](#learners) · [Course authors](#course-authors) · [Administrators](#administrators)

## Learners

You're here to learn, not to fight with buttons. Let's get those out of the way.

### How do I reset my password?

1. Open the sign-in page of your platform and select **Forgot password**.

   ![Sign-in form with the Forgot password link highlighted](images/faq/forgot-password.png)
2. Enter the email address of your account and submit the form.

   ![Reset password form with the Email field and Submit button](images/faq/reset-password.png)
3. Open the link in the email you receive and choose a new password.

No email after a few minutes? It may be hiding in your spam folder. Also check that you used the address you registered with.

:::note
If you sign in with your organization's account (single sign-on), your password is managed by your organization. Please contact your IT department.
:::

### Why can't I sign in?

We know how annoying this is, especially when you've finally found time to learn. Let's check these points first:

- **Is your account activated?** Open the activation link in the email you received after registering.
- **Are your details correct?** You can sign in with your email address or your username. Passwords are case-sensitive.
- **Is it your browser?** Try a private window or another browser.

Still no luck? [Write to us](mailto:support@abstract-technology.de), and we'll sort it out together. You can also try our guide to [password and login problems](/open-edx/password-and-login).

### I didn't receive my activation email. What can I do?

Check your spam or junk folder. If the email isn't there, [contact support](mailto:support@abstract-technology.de) with the email address you registered with.

### How do I change my name, email address or language?

Open the menu with your username in the top-right corner and select **Account**. You can't change your username after registering.

![Account menu with Account highlighted](images/faq/account-menu.png)

### How do I enroll in a course?

1. Sign in and select **Discover New** to open the course catalog.

   ![Explore courses page with three course cards](images/faq/course-catalog.png)
2. Select a course to read its description.
3. Select **Enroll now**. The course then appears on your dashboard.

   ![Course page with the Enroll now button highlighted](images/faq/enroll-now.png)

If there is no enroll button, enrollment may be closed or by invitation only. In that case, contact your course organizer.

Read the full guide: [Find and enroll](/open-edx/learners/find-and-enroll)

### How do I leave a course?

On your dashboard, open the menu on the course card (**⋮**) and select **Unenroll**.

### Where do I see my grades and progress?

Open your course and select the **Progress** tab. It shows your scores, your completion and whether you have reached the passing grade.

![Progress tab with course completion and grades](images/faq/progress.png)

Read the full guide: [Track your progress](/open-edx/learners/track-progress)

### Why can't I see some of the course content?

The most common reasons are:

- The content has a later release date. Check the **Dates** tab.
- You need to complete an earlier section first.
- The content is only available to a specific group of learners.

### Where do I find my certificate?

Congratulations, you've earned it! If your course offers certificates and you have met the requirements, you can find your certificate in two places:

- on the course card on your **dashboard**
- in the **Progress** tab of the course

Some courses only release certificates after the course has ended.

Read the full guide: [Certificates](/open-edx/learners/certificates)

### The name on my certificate is wrong. Can I change it?

Yes. It's your achievement, so your name should be right! Certificates use the full name in your account. Correct it under **Account** first. If your existing certificate doesn't update, [contact support](mailto:support@abstract-technology.de).

## Course authors

You have something worth teaching. Here's how to bring it to your learners.

### How do I create my first course?

An empty course can feel a bit daunting. The first step only takes a minute:

1. Sign in to Studio and select **New course**.

   ![Studio home with the New course button highlighted](images/faq/new-course-button.png)
2. Enter the course name, organization, course number and course run.

   ![Form to create a new course](images/faq/new-course-form.png)
3. Select **Create**. Studio opens your new course outline.

Choose the organization, number and run carefully: they form the course URL and can't be changed later.

:::note
Can't see the **New course** button? Your account needs course creator access. Ask your platform administrator.
:::

Read the full guide: [Create a course](/open-edx/course-authors/create-a-course)

### How do I add videos, texts and quizzes?

Open a unit from the course outline and choose a component, such as **Text**, **Video** or **Problem**. Edit it, save it and publish the unit.

![Add a new component panel in the unit editor](images/faq/add-component.png)

Read the full guide: [Add content](/open-edx/course-authors/add-content)

### Why can't learners see my changes?

Don't worry, your work isn't lost. It's usually one of these:

- **Is the unit published?** Saved changes stay in draft until you select **Publish**.
- **Has the release date passed?** Check the dates of the section and subsection, and the course start date.
- **Is the content hidden or restricted?** Check the visibility settings and content groups.

![Unit in Studio with the Unpublished changes label highlighted](images/faq/unpublished-changes.png)

Read the full guide: [Publish a course](/open-edx/course-authors/publish-a-course)

### How do I see my course as a learner?

Open your course in the LMS and use the **View this course as** menu at the top of the page to switch from **Staff** to a learner view, such as **Audit** or a content group. To see the course as one particular person, select **Specific Student**. The options depend on your course.

![View this course as menu with the available views](images/faq/view-as-learner.png)

### How do I set the passing grade?

In Studio, go to **Settings > Grading** and adjust the grade range. The weights of your assignment types must add up to 100%.

![Settings menu in Studio with Grading highlighted](images/faq/settings-grading.png)

Read the full guide: [Grading and assessments](/open-edx/course-authors/grading-and-assessments)

### How do I add a colleague to my course team?

1. In Studio, go to **Settings > Course Team** and select **New team member**.

   ![Settings menu in Studio with Course Team highlighted](images/faq/settings-course-team.png)
2. Enter your colleague's email address. They need an active account first.
3. Choose the role: **Staff** can edit the course, **Admin** can also manage the team.

### How do I issue certificates in my course?

Certificates are set up in Studio under **Settings > Certificates** and may need to be enabled on your platform first.

![Settings menu in Studio with Certificates highlighted](images/faq/settings-certificates.png)

Read the full guide: [Create a certificate](/open-edx/course-authors/create-a-certificate)

### How do I reuse a course for a new group of learners?

On the Studio home page, open the menu of your course (**…**) and select **Re-run course**. This copies the content but not the learners or their results. Remember to check all dates in the new run.

![Course menu on the Studio home page with Re-run course highlighted](images/faq/re-run-course.png)

## Administrators

You keep everything running, often without anyone noticing. These answers should save you some time.

### How do I add users in bulk?

There are three ways:

- **Enroll by email:** Add a list of email addresses to a course with **Auto Enroll** selected. People without an account are enrolled as soon as they register.
- **Upload a CSV file:** This creates the accounts for you. It is only available if enabled on your platform.
- **Ask us:** For large imports or single sign-on, [contact support](mailto:support@abstract-technology.de).

Read the full guide: [Manage users](/open-edx/admins/manage-users)

### How do I enroll or remove learners?

Open the course in the LMS and go to **Instructor > Enrollments**. There you can enroll or unenroll learners by email address or username.

![Instructor Dashboard with the Enrollments tab highlighted](images/faq/enrollments-tab.png)

Read the full guide: [Manage enrollments](/open-edx/admins/manage-enrollments)

### How do I allow someone to create courses?

Give the user course creator access in the Studio admin panel.

Read the full guide: [Manage users](/open-edx/admins/manage-users)

### How do I deactivate or delete a user?

- **Deactivate:** Clear the **Active** checkbox in the user's account in the admin panel. The user can no longer sign in, but their data is kept.
- **Delete permanently:** [Contact support](mailto:support@abstract-technology.de). Abstract-Technology handles the permanent removal of personal data.

### How do I download grades and learner data?

Open the course in the LMS, go to **Instructor > Data Downloads** and generate the report you need as a CSV file. There are real people behind these reports, so store and share them carefully.

![Data Downloads tab of the Instructor Dashboard](images/faq/data-downloads.png)

Read the full guide: [Reports and analytics](/open-edx/admins/reports-and-analytics)

### How do I change our logo, colors or platform name?

You can change the platform name and contact emails yourself in the site configuration. Logo, colors and fonts are part of your theme, which Abstract-Technology updates for you.

Read the full guide: [Platform settings](/open-edx/admins/platform-settings)

## Still need help?

Then let's talk. [Write to us](mailto:support@abstract-technology.de) and include the web address of your platform, a screenshot of the problem and the steps that led to it. And if you can't describe it perfectly, write anyway. We'll figure it out together.

*Your Abstract-Technology team*
