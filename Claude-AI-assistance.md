Instructions for Claude for developers

- All test unitest should be save in: tests


# create-pr

Create new PR with gh command for current branch

use `gh auth status` to check if logged in, abort if not logged in

use `gh pr create` to create PR
`--body` use content of @.github/PULL_REQUEST_TEMPLATE.md


# fill-upload-form

use browser to fill in the form https://127.0.0.1:5000/uploads/new                                                     │

login in with                                                                                                          │
email: admina@dev.dev                                                                                                  │
password: notify 


- only fill in the fields that are required
- Scheme choice `Other` to avoid validation errors
- create a tmp text file in /tmp to upload as a file
- submit the form with `Publish` button
- fix all validation errors
