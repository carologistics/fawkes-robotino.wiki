We have some checks and conventions in place to keep our git a peaceful place. Here are some basic things you should probably be aware of if you have access to this wiki.

## Git Setup

1. Speak to any of the administrators to get added to the committers list and buildkite
2. Configure your git name and mail according to the infos in the committers list

### Branches
Branch names follow a simple structure of `<scope>/<branch-name>`, where `<scope>` is typically your abbreviated name in lower-case (first letter of your name followed by your surname, e.g., tviehmann vor Tarik Viehmann) or `common` in case you plan to collaborate with others in a branch.

### Commit Messages
Commit messages follow a 80 character line limit. Additionally, the first line is expected to be a short description of the form `<prefix>:<description>`, where `<prefix>`typically is the name of the fawkes plugin you are working on. When in doubt about the correct prefix, simply check other commits that changed the files you are working on (e.g., using `git blame`).