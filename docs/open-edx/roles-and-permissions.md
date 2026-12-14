---
title: Roles and permissions matrix
sidebar_label: Roles and permissions
sidebar_position: 4
description: See who can do what on your Open edX® platform, and choose the right role for learners, authors, support staff and administrators.
---

# Roles and permissions matrix

**Every course is a team effort.** There are people who write, people who teach, people who help and people who keep an eye on everything. Roles make sure everyone has the keys they need, and nobody has to carry more than necessary.

This page helps you find the right role for each person on your Open edX® platform.

It describes the Verawood release. Roles and menus can differ on older releases or customized platforms.

:::tip
Give people the **smallest role** that lets them do their work. It's not about mistrust: it protects them from accidents, too. You can always add more access later.
:::

## Which role should I choose?

Think of the person and what they'd like to do. You'll find their role here:

| This person needs to... | Give them this role |
|---|---|
| Take a course | **Learner** (enroll them) |
| Test a course before it starts | **Beta Tester** |
| Support learners, without editing the course | **Limited Staff** |
| Create and edit course content | **Staff** |
| Run a course and manage its team | **Admin** |
| Download learner data and reports | **Course Data Researcher** |
| Moderate the forum | **Discussion Moderator** |
| Create new courses | **Course creator** |
| Support all courses on the platform | **Platform staff** |
| Manage the whole platform | **Superuser** |

One person can have several roles. For example, an instructor who also moderates the forum needs **Staff** and **Discussion Moderator**.

## Course roles

Course roles apply to one course only.

### Learning and learner support

| Permission | Learner | Beta Tester | Course Data Researcher | Limited Staff | Staff | Admin |
|---|---:|---:|---:|---:|---:|---:|
| Take the course | Yes | Yes | Yes[^1] | Yes | Yes | Yes |
| See content before its release | No | Yes[^2] | No | Yes | Yes | Yes |
| Edit and publish content | No | No | No | No | Yes | Yes |
| Change grading and schedule | No | No | No | No | Yes | Yes |
| Set up certificates | No | No | No | No | Yes | Yes |
| Enroll and unenroll learners | No | No | No | Yes | Yes | Yes |
| View and change one learner's grades | No | No | No | Yes | Yes | Yes |
| Extend deadlines | No | No | No | Yes | Yes | Yes |
| Send course emails | No | No | No | Yes[^3] | Yes[^3] | Yes |
| Change grades for all learners at once | No | No | No | No | No | Yes |

### Data

| Permission | Learner | Beta Tester | Course Data Researcher | Limited Staff | Staff | Admin |
|---|---:|---:|---:|---:|---:|---:|
| Download learner data and reports | No | No | Yes | + | + | + |

`+` means the permission is available only with the additional **Course Data Researcher** role.

### Team

| Permission | Learner | Beta Tester | Course Data Researcher | Limited Staff | Staff | Admin |
|---|---:|---:|---:|---:|---:|---:|
| Add and remove team members | No | No | No | No | No | Yes |
| Add and remove beta testers | No | No | No | No | No | Yes |
| Assign discussion roles | No | No | No | No | No | Yes |

[^1]: If enrolled in the course.
[^2]: If enrolled, and only as early as the beta testing settings of the course allow.
[^3]: If course emails are enabled on your platform.

**Yes** means the role has the permission. **No** means it does not. Some permissions require an additional role, as noted above.

## Discussion roles

A good forum needs good hosts. Being on the course team doesn't make someone a moderator, so assign a discussion role as well. The person must be enrolled in the course.

| Permission | Learner | Group Community TA | Community TA | Discussion Moderator | Discussion Admin |
|---|---|---|---|---|---|
| Write posts and replies | Yes | Yes | Yes | Yes | Yes |
| Edit and delete other people's posts | No | Own group | Yes | Yes | Yes |
| Review reported posts | No | Own group | Yes | Yes | Yes |
| Pin and close posts | No | Own group | Yes | Yes | Yes |
| Label shown on their posts | None | Community TA | Community TA | Staff | Staff |

Use the **Community TA** roles for experienced learners who help in the forum, and the **Discussion** roles for members of your course team.

## Platform roles

Platform roles apply to the whole platform. They are like a master key, so give them to very few people.

| Permission | Course creator | Platform staff | Superuser |
|---|---:|---:|---:|
| Create new courses | Yes | Yes | Yes |
| Full access to courses | Own courses | All courses | All courses |
| Open the admin panel | No | Yes | Yes |
| Change data in the admin panel | No | Only what they have permission for | Everything |
| Make other people superusers | No | No | Yes |

:::warning
Platform staff and superusers can see personal data from all courses. Superusers can also change settings that affect every user.
:::

**Staff** in a course and **platform staff** are different. For a teacher or author, you almost always need **Staff** in their course.

## Roles in the Roles and Permissions console

The Roles and Permissions console offers more detailed roles for Studio. It is not enabled by default. If you don't see **Roles and permissions** on your Studio home page, skip this section or [contact support](mailto:support@abstract-technology.de) to ask about it.

### Course roles in the console

| Permission | Course Auditor | Course Editor | Course Staff | Course Admin |
|---|---:|---:|---:|---:|
| View the course in Studio | Yes | Yes | Yes | Yes |
| Edit content | No | Yes | Yes | Yes |
| Publish content | No | No | Yes | Yes |
| Upload and edit files | No | Yes | Yes | Yes |
| Delete files | No | No | Yes | Yes |
| Post course updates | No | Yes | Yes | Yes |
| Change grading settings | No | Yes | Yes | Yes |
| Change the schedule | No | No | Yes | Yes |
| Manage certificates | No | No | Yes | Yes |
| Change advanced settings | No | No | Yes | Yes |
| Import and export the course | No | No | Yes | Yes |
| Manage the course team | No | No | No | Yes |

**Course Editor** is useful if someone should review all content before it goes live. **Course Auditor** is useful for quality checks.

### Content library roles

| Permission | Library User | Library Contributor | Library Author | Library Admin |
|---|---:|---:|---:|---:|
| View the library and its team | Yes | Yes | Yes | Yes |
| Reuse content in courses | Yes | Yes | Yes | Yes |
| Create and edit content | No | Yes | Yes | Yes |
| Manage collections and tags | No | Yes | Yes | Yes |
| Publish content | No | No | Yes | Yes |
| Manage the library team | No | No | No | Yes |
| Delete the library | No | No | No | Yes |

## Where do I assign each role?

| Role | Where | Who can assign it |
|---|---|---|
| Learner | LMS: **Instructor > Enrollments** | Course team |
| Staff, Admin | Studio: **Settings > Course Team** | Course Admin |
| Limited Staff, Beta Tester, Course Data Researcher and discussion roles | LMS: **Instructor > Course Team** | Course Admin |
| Console roles | Studio home: **Roles and permissions** | Course or Library Admin |
| Course creator | Studio admin panel | Superuser |
| Platform staff, Superuser | LMS admin panel | Superuser |

Platform staff and superusers can also assign course roles. For step-by-step instructions, see [Manage users](/open-edx/admins/manage-users).

## Looking after your team

- **Keep at least two Admins** in each course. People go on vacation, and they should be able to enjoy it.
- **Don't share accounts.** Everyone deserves their own account and role.
- **Remove access** when someone changes jobs or a course ends.
- **Review your roles** at least once a year, especially superusers and people who can download learner data.

## Common questions

### Why can't my colleague open the course in Studio?

They need **Staff** or **Admin** in that course. **Limited Staff** can't use Studio.

### Why can't a Course Admin download reports?

Downloading learner data needs the additional **Course Data Researcher** role.

### Why can't an instructor delete forum posts?

They also need a discussion role, such as **Discussion Moderator**.

## Still not sure?

[Write to us](mailto:support@abstract-technology.de) and tell us what the person would like to do. No technical terms needed. We'll suggest the right role.

*Your Abstract-Technology team*
