# Template of a Node.js Application

## Applying the template

Clone the repository and point `origin` at the repository for the new project:

```bash
git clone https://github.com/native-typescript/template-of-node-js-application.git <project-name>
cd <project-name>
git remote set-url origin <new-project-repository-url>
```

Remove the template's tags:

```bash
git tag -l | xargs -r git tag -d
```

Start an interactive rebase of the entire history:

```bash
git rebase -i --root
```

During the rebase, edit the following commits:

- `b5e483b` `chore: Add a stub README`: in `README.md`, rename `Template of a Node.js Application` to `<Project Name>`.
- `d0c46d3` `chore: Add a stub CONTRIBUTING`: in `CONTRIBUTING.md`, rename `Template of a Node.js Application` to `<Project Name>`.
- `a77d2c4` `chore: Add a Development Containers setup`: in `.devcontainer/Dockerfile`, `.devcontainer/devcontainer.json`, and `.devcontainer/docker-compose.yaml`, rename `template-of-node-js-application` to `<project-name>` and `template_of_node_js_application` to `<project_name>`.
- `d815eb6` `chore!: Initialize an npm project`: in `package.json`, set `version` to `0.0.0`, rename `name` from `@native-typescript/template-of-node-js-application` to `@native-typescript/<project-name>`, and rename `template-of-node-js-application` to `<project-name>` in `bugs.url`, `homepage`, and `repository.url`; in `package-lock.json`, set both `version` fields to `0.0.0` and rename both `name` fields from `@native-typescript/template-of-node-js-application` to `@native-typescript/<project-name>`.
- `7292675` `chore!: Add support for Docker`: in `Dockerfile`, rename `template-of-node-js-application` to `<project-name>`; in `README.md`, rename `template-of-node-js-application` in the `--tag` argument to `<project-name>`.
- `575f79c` `chore: Add support for Docker Compose`: in `docker-compose.yaml`, rename `template_of_node_js_application` to `<project_name>` and `template-of-node-js-application` to `<project-name>`.
- `bd75099` `chore: Add a description`: in `package.json`, replace `"description": "A template of a Node.js application."` with the description of the project.

Dependabot is configured to run daily. If you want a different schedule, adjust the `interval` (and `day` when using `weekly`) of the `github-actions`, `devcontainers`, and `npm` entries in `.github/dependabot.yaml` during the rebase: `b1dfd12` `chore: Add support for GitHub workflows` (`github-actions`), `a77d2c4` `chore: Add a Development Containers setup` (`devcontainers`), and `d815eb6` `chore!: Initialize an npm project` (`npm`).

Rename the template name to the project name, preserving the style of each occurrence: kebab-case (`<project-name>`), snake_case (`<project_name>`), lowerCamelCase (`<projectName>`), or Title Case (`<Project Name>`). Preserve the surrounding syntax (for example `@native-typescript/`, paths, and trailing underscores). Do not rename generic uses of "template" (for example in `eslint.config.ts` or `@conventional-changelog/template`). If the project is not in the `native-typescript` organization, also replace that owner in GitHub URLs.

Drop the commit that adds this section (`chore: Document how to apply the template`) and every commit whose message starts with `release:`.

### Repository variables and secrets

Configure the following in GitHub under "Settings" → "Secrets and variables" → "Actions":

Variables:

- `RELEASING__GIT__USER__EMAIL`: The email used for release commits.
- `RELEASING__GIT__USER__NAME`: The name used for release commits.
- `DOCKER_REGISTRY__HOST_NAME`: The host name of the Docker registry.
- `DOCKER_REGISTRY__REPOSITORY__NAME`: The name of the Docker image repository.
- `DOCKER_REGISTRY__USER__NAME`: The user name for the Docker registry.

Secrets:

- `NPM__REGISTRY__ACCESS_TOKEN`: The access token for the npm registry. Also add it as a Dependabot secret under "Settings" → "Secrets and variables" → "Dependabot", because `.github/dependabot.yaml` uses it.
- `RELEASING__GIT__SSH_SIGNING_KEY`: The SSH private key used to sign release commits.
- `DOCKER_REGISTRY__USER__PASSWORD`: The password or access token for the Docker registry.

`GITHUB_TOKEN` is provided automatically by GitHub Actions and does not need to be configured.

## Environment variables

The application can be configured via [environment variables](https://en.wikipedia.org/wiki/Environment_variable). You can create a [.env](https://nodejs.org/api/environment_variables.html#env-files) file in the root of the project to set the environment variables.

### List

## Starting

Run

```
npm run start
```

to start the application.

## Production setup

For production, you can use Docker to containerize and run the application.

1. Prepare the Docker image's build arguments:
   - `DEBIAN__DOCKER_IMAGE__TAG__DATE`: A part of the Debian Docker image tag to use. This is a date in the format of `YYYYMMDD`. You can find the available tags on the [Debian Docker Hub page](https://hub.docker.com/_/debian).
   - `NODE_JS__VERSION`: The version of Node.js to install in the Docker image.
2. Build the Docker image using the provided `./Dockerfile` while being in the project's root directory:
   ```bash
   docker build \
    --build-arg DEBIAN__DOCKER_IMAGE__TAG__DATE=${DEBIAN__DOCKER_IMAGE__TAG__DATE} \
    --build-arg NODE_JS__VERSION=${NODE_JS__VERSION} \
    --tag template-of-node-js-application:$(npm pkg get version | tr -d '"') \
    .
   ```
3. Run the built Docker image.
