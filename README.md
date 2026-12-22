# Job application skills for Claude

Two skills for applying for jobs with Claude. They’re general versions of the setup I use for my own applications. These versions are new and haven’t had much use yet, so check what they save and write.

- **career-library** interviews you about your work and saves the answers as text files: your roles, projects, results and the figures you’ve checked. It also helps you keep the library up to date.
- **job-application** uses that library to draft company research, interview prep, a resume and a cover letter for a job ad. It stops for you to read the drafts before it makes the final files, and it never sends anything.

Do the library first. The drafts can only use what’s in it and what you tell Claude along the way. You don’t have to finish it before you apply for something. Each application will show you what’s missing, and the skill saves what you add for next time.

## How an application works

```mermaid
flowchart TD
    library[("Your career library")] --> drafts
    ad["You paste in a job ad"] --> research["Claude researches<br/>the company"]
    research --> prep["Claude writes your prep<br/>and asks about any gaps"]
    prep --> drafts["Claude drafts your resume<br/>and cover letter"]
    drafts --> review{"You read both.<br/>Happy with the wording?"}
    review -->|"Not yet: comment or edit"| changes["Claude changes only<br/>what you asked for"]
    changes --> review
    review -->|Yes| final["Claude makes the final files"]
    final --> send["You check them and apply"]
    send --> interview["If you get an interview,<br/>reread what you sent"]
    review -.->|"New facts and corrections"| library
    interview -.->|"Hard questions"| library
```

1. **Paste in the ad.** Claude saves a copy, because ads often disappear once they close.
2. **Fill the gaps.** Claude compares the ad with your library and asks about anything it can’t find. If you don’t have the experience, the prep says so and suggests an honest way to talk about it.
3. **Review the drafts.** Claude stops here until you approve the wording. Most of your time should go into this step.
4. **Apply.** You send the application yourself.
5. **Save what came up.** Anything you added or corrected goes back into the library for the next application. Do the same after an interview.

## Keeping your library up to date

Each application adds to the library, but work you’ve done since the last one is easy to forget. Say “let’s do a resume check-in” or “update my career library”, about once a month while you’re applying and every few months when you’re not.

Claude asks what’s new at work and what happened to your open applications. Then it goes through unanswered questions, facts that disagree and anything out of date. It shows you the changes before it saves them.

## How I keep track of applications

I use a board in [Linear](https://linear.app), with one ticket per job. My own version of the skill creates the ticket and saves its four documents there: company research, interview prep, cover letter and resume changes. I review the drafts by highlighting a passage and leaving a comment, and Claude replies once it has made the change.

```mermaid
flowchart LR
    researching["Researching"] --> todo["Todo"]
    todo --> applied["Applied"]
    applied --> screening["Screening"]
    applied --> interview["Interview"]
    screening --> interview
    interview --> offer["Offer"]
    offer --> accepted["Accepted"]
    applied -.-> closed["Rejected, Withdrawn or<br/>No reply after 30 days"]
    screening -.-> closed
    interview -.-> closed
```

| Status | What it means |
|---|---|
| Researching | I’m considering it but haven’t decided to apply |
| Todo | I’m going to apply, and the drafts are being written or reviewed |
| Applied | I’ve sent it |
| Screening | A first call, usually before the formal interviews |
| Interview | Any interview round or take-home task |
| Offer | They’ve made an offer |
| Accepted | I’ve said yes |
| Rejected, Withdrawn or No reply after 30 days | It’s closed |

Each ticket has the closing date as its due date, and labels for the type of role and whether it’s remote, hybrid or onsite. Claude creates the ticket, and I move it along the board myself.

The board also looks after passwords. Some of the work on [my site](https://www.joncoates.com.au) is locked, so each application gets its own password. Moving a ticket to a later stage keeps its password working for longer, and closing the ticket switches it off.

**The skills in this repo don’t need Linear and won’t set up a board for you.** They save each application in its own folder inside your library, and keep a simple list of how far each one got. If you’d like a board as well, you can copy these columns into Linear, Trello or a spreadsheet.

## Install in Claude Code

```bash
claude plugin marketplace add jon-coates/job-application-skills
```

```bash
claude plugin install job-skills@jon-coates-skills
```

Then start Claude in the folder where you want to keep your library, and say “help me start a career library”.

## Install in the Claude app

1. Download this repo as a ZIP (Code, then Download ZIP) and unzip it.
2. In `plugins/job-skills/skills`, zip the `career-library` and `job-application` folders separately.
3. In Claude, turn on code execution in Settings, under Capabilities.
4. Open Plugins, choose Add, then Upload plugin, and upload each ZIP.

The app may not keep your files between conversations. Download your library at the end of each one and attach it to the next.

## Before you start

- **Keep your library private.** It will hold details about your past employers. Don’t put it in a public repo or a shared drive, and leave out anything confidential.
- **Read everything before you send it.** Cut any line you couldn’t explain in an interview.
- **Reread what you sent before each interview,** especially if you have a few applications on the go.

## Licence

[MIT](LICENSE). You can use, change and share these skills, as long as you keep the copyright notice.
