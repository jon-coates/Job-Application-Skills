# Job application skills for Claude

Two skills for applying for jobs with Claude. They’re general versions of the setup I use for my own applications. These versions are new and haven’t had much use yet, so check what they save and write.

- **career-library** interviews you about your work and saves the answers as text files: your roles, projects, results and the figures you’ve checked.
- **job-application** uses that library to draft company research, interview prep, a resume and a cover letter for a job ad. It stops for you to read the drafts before it makes the final files, and it never sends anything.

Do the library first. The drafts can only use what’s in it and what you tell Claude along the way. You don’t have to finish it before you apply for something. Each application will show you what’s missing, and the skill saves what you add for next time.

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
