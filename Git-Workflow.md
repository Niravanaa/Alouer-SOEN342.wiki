# Understanding Git Flow
This project implores the [git flow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) branching technique.

## Branches
There are 2 permanent branches meaning that are always available:
- **main (default):** Corresponds to the production environment and is where the code for the published site resides. ([url](https://alouer.vercel.app/))
- **develop:** Corresponds to the develop environment and is used to integrate multiple features at once. ([url](https://alouer-develop.vercel.app/))

There are also short lived **feature branches** that are used as isolated environment to develop new features, fixes, and releases. Feature branches are a part of the preview environment.

## Typical Workflow Example
1. Ensure you have your local database instance **running through Docker**. More information found in the README.md file.
2. Start by **creating a feature branch** off of the `develop` branch using `git checkout -b feature/<branch name>`
3. **Implement your feature** on this branch and push the code when done.
4. **Create a pull request** and review the changes on Github.
5. Once the Github actions succeed, **merge the code** into develop.
6. Whenever a new release is ready, **merge the develop branch into main**.

## Github Actions
Github actions are workflows that are run automatically whenever an event occurs. We use them in this project to validate code and automatically deploy the application to various environments.

## Naming Conventions
1. Commit names must be formatted as such: `<type>([optional scope]): <description>`
2. Branch names must be formatted as such: `<type>/<description>`
3. Pull Request names must be formatted as such: `<type>([optional scope]): <summary of commmits>`

For more information, refer to [Commit Conventions](<https://www.conventionalcommits.org/en/v1.0.0-beta.4/>).

## Other Tools and Conventions
### Writing Commit Messages
This projects follows the standard set by [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/) for each commit message. Although there are no checks forcing you to adhere to the convention, it's strongly suggested that you do.