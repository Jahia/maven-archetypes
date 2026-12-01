---
page:
  '$path': /sites/academy/home/documentation/jahia/8_2/developer/extending-and-customizing-jahia-ui/extending-jahia-ui
  'jcr:title': 'First steps'
  'j:templateName': 'documentation'
content:
  $subpath: document-area/content
---

This page shows how to create your first UI extension module, and how to build it and deploy it to Jahia. The module adds a page to the Jahia Administration, and you create it from the Jahia React archetype with one Maven command.

At the end of this page, your Jahia Administration shows this new page:

![The Administration sample page, with the header "Hello root!", in the Server accordion of the Jahia Administration](images/first-steps/administration-sample.png)

You do these five steps:

1. [Create the module](#create-the-module) with one Maven command.
2. [Build the module](#build-the-module) into a JAR file.
3. [Deploy the module](#deploy-the-module) to Jahia.
4. [Open the new page](#open-the-new-page) in the Administration.
5. [Change the page](#change-the-page), then build and deploy it again.

This page focuses on the steps. For the concepts behind a UI extension, read [Jahia UI under the hood](/cms/{mode}/{lang}/sites/academy/home/documentation/jahia/8_2/developer/extending-and-customizing-jahia-ui/jahia-ui-under-the-hood.html) and [Understanding UI extension projects](/cms/{mode}/{lang}/sites/academy/home/documentation/jahia/8_2/developer/extending-and-customizing-jahia-ui/understanding-ui-extension-projects.html).

## Requirements

The module is built with [Vite](https://vite.dev/). It needs app-shell 4.0 or later, because app-shell 3 cannot load a module built with Vite.

### Tools on your machine

| Tool    | Minimum version | Command that shows the version |
| ------- | --------------- | ------------------------------ |
| Java    | 17              | `java -version`                |
| Maven   | 3               | `mvn -v`                       |
| Node.js | 20.19 or 22.12  | `node -v`                      |
| Yarn    | 4               | `yarn -v`                      |

:::info
The generated project contains a `mise.toml` file. If you use [mise](https://mise.jdx.dev/), run `mise install` in the project folder to install these tools.
:::

### A Jahia instance

Your Jahia instance needs:

- Jahia 8.2.2.0 or later.
- app-shell 4.0 or later. Jahia 8.2.2 and 8.2.3 include app-shell 3, so install app-shell 4 from the [Jahia Store](https://store.jahia.com/) before you deploy the module.

To see the version of app-shell, go to **Administration** > **Server** > **Modules and Extensions** > **Modules**, and type `app-shell` in the search field. The **Status** column shows the version that is started.

![The Modules page, filtered on app-shell. Version 3.3.0 is installed, and version 4.0.0 is started.](images/first-steps/app-shell-version.png)

### A local Jahia instance with Docker

If you do not have a Jahia instance, you can start one on your machine with [Docker](https://www.docker.com/). This instance runs the [Jahia Discovery image](https://hub.docker.com/r/jahia/jahia-discovery), and it includes app-shell 3.

1. Start Jahia on port 8080:

   ```bash
   docker run --name jahia-discovery -dp 8080:8080 jahia/jahia-discovery:latest
   ```

2. Download app-shell 4.0.0 from the Jahia public Maven repository, and copy it to the container:

   ```bash
   curl -O https://devtools.jahia.com/nexus/content/groups/public/org/jahia/modules/app-shell/4.0.0/app-shell-4.0.0.jar
   docker cp app-shell-4.0.0.jar jahia-discovery:/var/jahia/modules
   ```

3. Open <http://localhost:8080/start>, and log in with the user `root` and the password `root1234`.

The first `docker run` command downloads the image, so it can take a few minutes. The login page shows when Jahia is ready.

## Create the module

Run this command in the folder where you keep your projects:

```bash
mvn archetype:generate -DarchetypeGroupId=org.jahia.archetypes -DarchetypeArtifactId=jahia-reactjs-admin-module-archetype -DarchetypeVersion=5.0.0
```

Maven asks for three properties, then it shows all the properties and asks you to confirm them. This example uses `org.example` and `myJahiaModule`:

```text
Define value for property 'groupId': org.example
Define value for property 'artifactId': myJahiaModule
Define value for property 'package' org.example:
Confirm properties configuration:
jahiaVersion: 8.2.3.0
version: 0.1.0-SNAPSHOT
groupId: org.example
artifactId: myJahiaModule
package: org.example
 Y:
```

Press Enter to accept the configuration. Maven creates the project in a new folder with the name of the `artifactId`, here `myJahiaModule`.

The archetype uses these properties:

| Property       | What it sets                                                                                                        | Value                                                                        |
| -------------- | ------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `groupId`      | The Maven group of the module.                                                                                      | For example `org.example`.                                                   |
| `artifactId`   | The name of the module. The generated code also uses this name for the registry keys and the translation namespace. | For example `myJahiaModule`.                                                 |
| `package`      | Maven asks for a Java package, but the archetype contains no Java code.                                             | Keep the default value.                                                      |
| `version`      | The version of the module.                                                                                          | The default value is `0.1.0-SNAPSHOT`.                                       |
| `jahiaVersion` | The version of the `jahia-modules` parent POM. Use the version of your Jahia instance.                              | The default value is `8.2.3.0`, and the oldest supported value is `8.2.2.0`. |

To change `version` or `jahiaVersion`, answer `N` to the confirmation. Maven then asks for each property again.

To skip the questions, add `-B` to the command and give each property with `-D`, for example `-DgroupId=org.example -DartifactId=myJahiaModule`.

## Project structure

The archetype creates these files:

```text
myJahiaModule/
├── pom.xml                       # Maven project of the module
├── package.json                  # JavaScript dependencies and build scripts
├── vite.config.ts                # Vite configuration
├── tsconfig.json                 # TypeScript configuration
├── mise.toml                     # Versions of the tools, for mise
└── src/
    ├── javascript/
    │   ├── init.ts               # Entry point of the module
    │   └── AdminPanel/
    │       ├── routes.tsx        # Adds the page to the Administration
    │       └── AdminPanel.tsx    # React component of the page
    └── main/resources/javascript/locales/
        ├── en.json               # English translations
        └── fr.json               # French translations
```

Two files connect the module to Jahia:

- `pom.xml` runs `yarn install` and `yarn build` during the build. It declares `app-shell=4.0` in `<jahia-depends>`, so Jahia does not start the module on an older app-shell.
- `vite.config.ts` uses the `@jahia/vite-federation-plugin` plugin. This plugin exposes `src/javascript/init.ts` to the app-shell as the `./init` entry.

### Dependencies

The `@jahia/vite-federation-plugin` plugin reads the three dependency sections of `package.json`:

- `peerDependencies`: the libraries that the app-shell provides, such as `react`, `i18next` and `@jahia/ui-extender`. The build does not bundle them, and the module uses the copy of the app-shell.
- `dependencies`: the other libraries that the module uses at runtime, such as `@jahia/moonstone`. The build bundles them, and shares them with the other modules.
- `devDependencies`: the build tools, the types, and one fixed version of each peer dependency. The module builds against these versions.

When you add a library, choose the section from where the module uses the library:

- If the code of the module uses the library in the browser, add it to `dependencies`:

  ```bash
  yarn add <library>
  ```

- If only the build uses the library, such as a Vite plugin or a package of types, add it to `devDependencies`:

  ```bash
  yarn add --dev <library>
  ```

A misplaced dependency makes the build fail with a clear error message. For example, if a library that the app-shell provides is in `dependencies`, the build names the library to move:

```text
Error: The following libraries are provided by the host as singletons, move them from `dependencies` to `peerDependencies`: react
```

## Build the module

In the project folder, run:

```bash
mvn clean install
```

Maven runs `yarn install`, then `yarn build`. The `yarn build` script checks the types with `tsc`, then Vite builds the JavaScript into `src/main/resources/javascript/apps/`. Maven packages the module as `target/<artifactId>-<version>.jar`, for example `target/myJahiaModule-0.1.0-SNAPSHOT.jar`.

The first build downloads the Maven and JavaScript dependencies, so it can take a few minutes. The next builds take a few seconds.

:::info
During the build, Maven can show lines that start with `[ERROR] Error resolving dependencies`. If the build ends with `BUILD SUCCESS`, the JAR file is correct and you can deploy it.
:::

## Deploy the module

:::warning
Before you deploy the module, make sure that app-shell 4.0 or later is started on your Jahia instance. On an older app-shell, Jahia does not start the module.
:::

To deploy the module, use one of these methods.

### Deploy to a Docker container

If Jahia runs in a Docker container, the `jahia:deploy` goal of the Jahia Maven plugin builds the module and copies it to the container. In the project folder, run:

```bash
mvn clean install jahia:deploy -Djahia.deploy.targetServerType=docker -Djahia.deploy.targetContainerName=jahia-discovery
```

If your container has a different name, replace `jahia-discovery` with the name of your container.

:::info
On macOS with Docker Desktop, the Docker socket is not at `/var/run/docker.sock`. The command then fails with `LastErrorException: [2] No such file or directory`. Set `DOCKER_HOST` to the socket of Docker Desktop, then run the command again:

```bash
export DOCKER_HOST=unix://$HOME/.docker/run/docker.sock
```

:::

### Deploy from the Administration

In Jahia, go to **Administration** > **Server** > **Modules and Extensions** > **Modules**. Click **Select module**, and select the JAR file in the `target` folder.

## Open the new page

1. In Jahia, go to **Administration**.
2. In the **Server** accordion, select **Administration sample**.

The page shows the header "Hello root!", with the name of the current user, and a paragraph of sample text.

![The Administration sample page, with the header "Hello root!" and a paragraph of sample text](images/first-steps/administration-sample.png)

## Change the page

The React component of the page is in `src/javascript/AdminPanel/AdminPanel.tsx`. The page uses the components of [Moonstone](https://jahia.github.io/moonstone/), the design system of the Jahia UI.

For example, replace the content of `AdminPanel.tsx` with this component. It adds a title, a counter and a button:

```tsx
import { Button, Header, LayoutContent, Paper, Typography } from '@jahia/moonstone';
import { useState } from 'react';
import { useTranslation } from 'react-i18next';

export const AdminPanel = () => {
  const { t } = useTranslation();
  const [count, setCount] = useState(0);

  return (
    <LayoutContent
      header={<Header title={t('hello', { name: window.contextJsParameters.currentUser })} />}
    >
      <Paper>
        <Typography variant="heading">My first Jahia UI extension</Typography>
        <Typography>You clicked {count} times.</Typography>
        <Button color="accent" label="Click me" onClick={() => setCount(count + 1)} />
      </Paper>
    </LayoutContent>
  );
};
```

Build and deploy the module again, then reload the page in your browser:

```bash
mvn clean install jahia:deploy -Djahia.deploy.targetServerType=docker -Djahia.deploy.targetContainerName=jahia-discovery
```

![The changed page, with the title "My first Jahia UI extension", the text "You clicked 3 times." and a "Click me" button](images/first-steps/administration-sample-edited.png)

To change the name of the entry in the **Server** accordion, change the `label` key in `src/main/resources/javascript/locales/en.json`. The `hello` key in the same file sets the text of the header.

## How the module connects to Jahia

The app-shell loads the module, then the module adds its page to the registry of the Jahia UI:

![The four steps from remoteEntry.js to the page in the Server accordion](images/first-steps/how-the-module-connects.svg)

1. Vite writes `remoteEntry.js` and a `package.json` file to `src/main/resources/javascript/apps/`. The app-shell reads this `package.json` file to find `remoteEntry.js`, and loads the module from it.
2. The app-shell runs the default export of `init.ts`. This function adds a `callback` item to the registry, with the target `jahiaApp-init:2`.
3. When the Jahia UI starts, it runs the `registerRoutes` callback. This callback loads the translations, then adds an `adminRoute` item with the target `administration-server:10`.
4. The `administration-server` target puts the page in the **Server** accordion of the Administration. The number after the colon sets the order of the item in the accordion.

For more about the registry and its targets, read [Understanding Jahia's component registry](/cms/{mode}/{lang}/sites/academy/home/documentation/jahia/8_2/developer/extending-and-customizing-jahia-ui/understanding-jahia-s-component-registry.html) and [Adding settings pages](/cms/{mode}/{lang}/sites/academy/home/documentation/jahia/8_2/developer/extending-and-customizing-jahia-ui/settings-pages.html).

## Troubleshooting

### The page is not in the Server accordion

If the app-shell of your Jahia instance is older than 4.0, Jahia does not start the module. The **Modules** page shows the module as **Inactive**, with the message "Depends on: app-shell=4.0":

![The Modules page. The myJahiaModule module is Inactive, with the message "Depends on: app-shell=4.0".](images/first-steps/module-inactive.png)

The Jahia log shows the same cause:

```text
ERROR [BundleStarter] - Bundle myJahiaModule [169] has unresolved dependency app-shell=4.0 and won't be started
```

Install app-shell 4.0 or later, as the [Requirements](#requirements) section shows. Jahia starts the module when app-shell 4 starts, so you do not deploy the module again.

### The page does not change after you deploy the module again

Reload the page in your browser.

## Modules built with webpack

Versions 4.x of the archetypes generate a module built with webpack, for app-shell 3. If your Jahia instance must keep app-shell 3, use `-DarchetypeVersion=4.8` in the command of [Create the module](#create-the-module).
