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
### Linting and Testing
The following commands are run every time a pull request is created or when an application is deployed to an environment:
- `npm test`
- `npm run lint`

## Naming Conventions
1. Commit names must be formatted as such: `<type>([optional scope]): <description>`
2. Branch names must be formatted as such: `<type>/<description>`
3. Pull Request names must be formatted as such: `<type>([optional scope]): <summary of commmits>`

For more information, refer to [Angular Commit Conventions](<https://www.conventionalcommits.org/en/v1.0.0-beta.4/>).

### Preview Deployments
Every time a pull request is created from a feature branch, a preview of the branch is deployed to Vercel. If the deployment is successful, a comment including the link to the deployment will be included in a comment on the pull request. You can use this deployment to test the application before merging.

### Other Deployments
Whenever changes are pushed to either **develop** or **main**, an action is triggered to redeploy the applications.

## Other Tools and Conventions
### Pre-commit
Before any staged changes can be committed, a pre-commit script will be run using husky to ensure that the changed adhere to the codebases standards. This script will run the following npm commands that you can find in `package.json`:
- `npm test`
- `npm run lint` 

If any of these commands error out, the commit won't go through.

### Writing Commit Messages
This projects follows the standard set by [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/) for each commit message. Although there are no checks forcing you to adhere to the convention, it's strongly suggested that you do.

There's also an npm tool called [comitizen](https://github.com/commitizen/cz-cli) that you can use to help you when creating a commit message. It includes an interactive command line graphic that let's you choose the structure of your commit message. 

You can use it with the following command:

```bash
npx cz
```