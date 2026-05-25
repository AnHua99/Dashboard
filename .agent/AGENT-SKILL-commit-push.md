# AGENT SKILL: Commit and Push Code Changes

## Purpose
Automate the process of committing code changes and pushing them to the remote repository.

## Workflow
1. Stage all changes: `git add .`
2. Commit changes with a message: `git commit -m "<your message>"`
3. Push to the current branch: `git push`

## Prerequisites
- Git must be installed and configured.
- The local repository must be linked to the remote (origin).
- You must have write access to the remote repository.
- Authentication (SSH key or HTTPS token) must be set up for push access.

## Usage
1. Make your code changes.
2. Run the following commands in the project root:
   ```sh
   git add .
   git commit -m "<your commit message>"
   git push
   ```
3. Replace `<your commit message>` with a meaningful description of your changes.

## Notes
- Ensure you are on the correct branch before pushing.
- Resolve any merge conflicts before committing.
- For advanced workflows (e.g., feature branches, pull requests), adjust the commands accordingly.
