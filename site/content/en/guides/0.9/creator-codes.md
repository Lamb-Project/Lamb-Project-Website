---
title: "Issue a Creator code for teachers"
description: "Manage instructor access from the course, set limits and write the help message."
translationKey: v09-creator-codes
weight: 140
needs: "Your [organization settings](/en/guides/0.9/org-settings/) and confirmation that teachers can open a LAMB activity on campus."
result: "You have an active code saved privately, can check its uses and know what a teacher without a code will read."
---

A **Creator code** lets instructors join your organization the first time they enter from a course. Each person gets a separate account. One active code can serve several teachers.

**Teaching a course?** Go directly to [where to enter the code](/en/guides/0.9/start-here/#enter-the-code).

## Before you start {#before-you-start}

- Confirm with campus support that LAMB is available in the test course as an activity. The campus system (LMS) identifies the teacher when the activity opens.
- The codes belong to an **organization**. The system organization can have codes too, which suits an installation that has no other organization. An account created with one of its codes is an ordinary user, not an administrator.
- Administrators need the administrator role in that organization. Teachers need the instructor role in the LMS course.

A code works only for a person the LMS presents as an instructor, and only on the page LAMB returns when that person opens an activity. A student cannot use it, and nobody can use it from outside the LMS. Within those limits, every instructor who has the code can join your organization while the code is active: use the expiry date, the use limit and the **Disable** button to stay in control.

## Create a code {#create-a-code}

1. Sign in to LAMB Creator and open **Org Admin → Settings → LTI Creator**. Go down to **Creator codes**.
2. Under **New code**, write a **Label** such as the term or the faculty. The label is for you: teachers never see it. Add an **Expiry date**, a **Use limit**, both or neither.

   {{< capture src="/en/guides/0.9/img/codes-form.png" alt="Creator code form with label Field course and use limit 30." caption="Each instructor gets a separate account. Returning instructors use no further allowance." >}}

3. Select **Create code**. LAMB shows the code once: three groups of four characters. **Copy** it, pass it on to your teachers, then select **I have saved it**.
4. From now on the list shows the code's last four characters, its status, how many teachers have used it and when it expires. LAMB does not keep the code itself, so it cannot show it again. If a code is lost, create another.

   {{< capture src="/images/guides/0.9/creator-codes-admin-list.png" alt="The list of creator codes: Summer school 2027, disabled, 0 of 10 uses; Autumn term 2026, active, 1 of 30 uses; a notice says that the first one was disabled; below, the organization's text" caption="One teacher has used the autumn code. The summer code is disabled until it is needed. Demonstration data." details="#screenshots" >}}

**Disable** stops a code at once, and **Enable** brings it back. Disabling a code does not affect the accounts already created with it. A code that has passed its date shows **Expired**; one that has reached its limit shows **Used up**.

## Write the message teachers will see {#write-the-text}

A teacher who arrives without an account, and perhaps without a code, needs to know whom to ask. On the same screen, **Text for instructors without an account** holds that message: write it under **Text of this organization** and select **Save text**. **Restore the default text** goes back to the default. Give a contact address. Anyone who reaches this screen can read it. Keep the code itself out of the message.

Where the text appears depends on how the LMS is connected:

- **With LTI 1.1**, LAMB does not know the teacher's organization until the code is entered, so the page shows the **default text of the installation**. The system administrator writes it on this same screen, in the system organization. Your organization's text appears below the message when one of your codes is refused because it is disabled, expired or used up.
- **With LTI 1.3**, when the LMS registration is enabled for a single organization, the page shows that organization's text from the start.

## What to send instructors {#enter-the-code}

Send the code privately with the course name, the activity title, the expiry date and [the teacher’s entry instructions](/en/guides/0.9/start-here/#enter-the-code). A returning instructor may see the setup page immediately. Ask for the organization name under their name in Creator to confirm access.

## If the code is refused {#if-refused}

Ask which message the instructor saw. The last column is what you can tell them. Never ask for a screenshot containing the code.

{{< capture src="/images/guides/0.9/creator-codes-teacher-refused.png" alt="The same page with a red message: That code is not valid. Check it and try again. The Creator code field is empty and ready for another attempt" caption="A code that does not exist. Demonstration data." details="#screenshots" >}}

| Message | What it means | What to do |
|---|---|---|
| That code is not valid. Check it and try again. | No code like that exists in this LAMB. | Check the characters. Codes never contain 0, O, 1 or I. |
| This code is no longer active. | An administrator disabled it. | Ask for a current code. The organization's text below the message says whom. |
| This code has expired. | Its date has passed. | Ask for a current code. |
| This code has reached its limit of uses. | As many teachers as it allowed have used it. | Ask for a current code. |
| Too many attempts. Wait a few minutes, then open the activity from your LMS again. | Five refused attempts in fifteen minutes. | Wait fifteen minutes and open the activity again. |
| You already have an account in this organization. Go back and choose it. | The code is for an organization you already belong to. | Go back and choose that organization. |
| An account for this LMS user already exists in this organization, obtained from another LMS. Ask your LAMB administrator. | Someone with the same user number in another LMS has that account. | Ask your administrator. |
| This code belongs to an organization that your LMS is not connected to. | With LTI 1.3, the code must be of an organization enabled for your LMS. | Ask your administrator. |
| Your LAMB account in this organization is disabled. | An administrator disabled your account. | Ask your administrator. |
| Session expired. | The page was open for more than fifteen minutes. | Open the activity from the LMS again. |

## More than one organization {#several-organizations}

Each organization manages its own codes. If someone already works in another school, send [the instructions for adding a second organization](/en/guides/0.9/start-here/#several-organizations). Check the selected organization before the activity is saved. The choice is fixed for that activity.

## If the teacher loses the return link {#activity-and-creator}

The return bar lasts up to four hours after opening the course activity. A setup page expires after two hours. An instructor who already has an account can [reopen the activity](/en/guides/0.9/start-here/#returning) without using a new code. If they report the wrong activity, ask which tab they used.

## Check an existing account {#identity}

LAMB uses the campus identity for course access. Changing the email address does not create a new account. Someone who already used the staff Creator link may have a course-linked account and skip the code screen.

## What a code does not do {#limits}

- It does not make anyone an administrator. A system administrator can promote an account afterwards.
- It does not give a password. An account that signs in to LAMB with an email and a password is a separate account: it is used on LAMB's login page and takes no part in activities opened from the LMS, even when its email is the one the LMS sends.
- It is not the organization's sign-up key, which belongs to the sign-up form on LAMB's login page. Each is refused in the other's place.
- The dedicated Creator link opens a staff workspace. A Team invitation or class code opens a Team instead.

## About the screenshots {#screenshots}

The Field course form was captured on 16 December on `d6c85bdf`. Two test instructors used one code and received separate accounts. The other images show the 15 November 0.9 preview. Some labels have changed. All course data is fictional.
