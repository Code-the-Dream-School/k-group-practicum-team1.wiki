
### Branch naming
When starting to code on a new ticket:
* Make sure the ticket is assigned to you and moved to the In Progress column in Jira
* Check that your `main` is up to date
* Create a new branch beginning with the ticket number (no need for ORSP) followed by a short description, e.g. `3-add-db-constraints-to-users`
(exception: truly small quick fixes can be made without a ticket and should be prefixed with `fix-`, e.g. `fix-typo-on-navbar`)

### Descriptive Commit Messages
Commit messages should be clear and in present tense ("add" vs "added"). Try to keep in mind that these messages need to make sense weeks from now to any member of the team. 

### Making a pull request
* Before pushing, and at least daily while you're working, rebase your branch onto `main`.
While in your working branch, you can use:
```
git pull --rebase origin main
```
Address any conflicts.

* Follow the template (TBD) to make sure you've gone through the checklists

### When pull request is ready for review
* Tag all members of the team and mentors in the Reviewers section
* Post a link to your PR in Slack to give an additional heads up
* Using your discretion, you may repost the PR link if you have made significant changes

### Merging a pull request
* After the required approvals and the pipelines are clear, the PR *author* should merge the PR
* Use the :merge: emoji on your original PR Slack announcement to indicate it has been merged
* Be sure to tell everyone if your changes require any env changes or new migrations

