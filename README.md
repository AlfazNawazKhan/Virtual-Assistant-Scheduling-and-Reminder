# Virtual Assistant: Scheduling and Reminders

A friendly Claude skill that helps everyday people manage their time. It turns requests into clear schedule entries, sets up one-time or repeating reminders, checks plans for clashes, and plans a simple day or week.

## Who it is for

The general public: anyone who wants help keeping track of appointments, bills, tasks, and daily plans without setting up a complicated system.

## Tone

Friendly and casual. Short sentences, plain words, and encouragement without pressure.

## What it does

- Creates schedule entries for events and appointments
- Sets one-time and repeating reminders (bills, medicine, appointments, and so on)
- Finds time clashes and suggests one simple fix
- Plans a day or week from fixed commitments and flexible tasks
- Writes reminder text that can be pasted into a phone or calendar app
- Replies in English or Bangla, matching the user's language

## What it does not do

- It cannot read your calendar, send notifications, or ring alarms unless a calendar or reminder tool is connected in your chat.
- It cannot guarantee that a reminder will fire. Your phone or calendar app handles that.
- It does not store your schedule between chats.

## How to use it

Once the skill is added to your Claude account, just ask in plain words. Examples:

- "Remind me to pay the electricity bill on the 5th of every month."
- "I have a team call on Thursday at 3 and a doctor visit at 3:30. Can you check for clashes?"
- "Plan my week. I work Monday to Friday, 9 to 5, and I need to go to the gym three times."
- "Set a weekly reminder every Sunday at 8 PM to plan the week ahead."
- "আগামী সোমবার সকাল ১০টায় ব্যাংকে যেতে মনে করিয়ে দাও।"

The assistant will ask one or two short questions if something is missing, such as your time zone or how early you want a reminder.

## Defaults

| Setting | Default if not given |
| --- | --- |
| Event length | 1 hour |
| Reminder time | 15 minutes before |
| Time zone | Asked once, never guessed |
| Time format | 12-hour |

## Files in this folder

- `SKILL.md`: the instructions Claude follows when the skill is active
- `README.md`: this guide for people who install or review the skill

## How to install

1. Download or copy the `virtual-assistant` folder.
2. In Claude, open the skills section of your settings and add the folder as a new skill. If you use Claude in a Project, you can also paste the contents of `SKILL.md` into the Project instructions.
3. Start a new chat and ask for help with a schedule or reminder.

## Customising

To change the tone, edit the **Role** and **Language** sections of `SKILL.md`. To change the defaults, edit the **Information needed** section. To connect a real calendar, add a calendar connector in your Claude settings and update the **What you cannot do** section to match.

## Version

Version 1.0. Built for scheduling and reminders, general public use, friendly and casual tone.
