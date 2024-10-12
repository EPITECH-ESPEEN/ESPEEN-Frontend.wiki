# Technical Documentation

<br>
<br>


## 1. **Introduction**

### Project Overview

**Espeen** is an action-reaction based system that allows users to define and automate interactions between different areas of functionality. Users set up specific actions, which trigger corresponding reactions within the system, making it a highly flexible solution for task automation, workflow management, and real-time event handling.

The Espeen project is built using the **MERN stack**:
- **MongoDB** for the database,
- **Express** for the backend framework,
- **React** for the front-end user interface, and
- **Node.js** as the runtime environment for the backend.

<br>

### Documentation Scope

Espeen’s architecture is split across several layers, including the backend (Node.js and Express), database (MongoDB), and the front-end (React). Each of these layers will have its own dedicated technical documentation.

This document is specifically focused on the **front-end web part** of Espeen, which is built using **React**. It will guide developers on how to set up, extend, and contribute to the **web interface** that renders the application, allowing users to interact with the Espeen system.

<details>
<summary>Other Documentation Links</summary>

- [Frontend Mobile Documentation (React Native)](https://github.com/EPITECH-ESPEEN/ESPEEN-Frontend-mobile/wiki)
- [Backend Documentation (Node.js/Express)](https://github.com/EPITECH-ESPEEN/ESPEEN-Backend/wiki)

</details>

<br>
<br>


## 2. **Prerequisites**

### System Requirements

To develop and contribute to the Espeen web front-end, ensure your development environment meets the following requirements:

- **Node.js**: Version 14 or higher (recommended).
- **Package Manager**: npm or Yarn.

<br>

### Technology Stack

The Espeen web front-end is built using the following technologies:
- **React**: A JavaScript library for building user interfaces.
- **TypeScript**: A superset of JavaScript that adds static types, helping to catch errors early and improve code quality.
- **Tailwind CSS**: A utility-first CSS framework that allows for rapid UI development with pre-defined classes.
- **i18next**: A powerful internationalization framework that handles translations and language switching.
- **Redux**: A state management library that helps manage the application's global state.

This combination of technologies provides a robust and flexible environment for developing interactive web applications.

<br>

### Knowledge Requirements

To contribute effectively, you should have:
- A basic understanding of JavaScript and TypeScript.
- Familiarity with React and its component-based architecture.
- Experience with state management concepts, particularly Redux.
- Knowledge of CSS, especially with utility-first frameworks like Tailwind.

<br>

### GitHub Setup

1. **Clone the Repository**: Clone the repository to your local machine using:
    ```bash
    git clone https://github.com/EPITECH-ESPEEN/ESPEEN-Frontend.git
    ```

2. **Navigate to the Project Directory**:
    ```bash
    cd ESPEEN-Frontend
    ```

With these prerequisites in place, you will be ready to set up the project and begin contributing!

<br>
<br>


## 3. **Project Setup**

### Installation Instructions

To set up the Espeen web front-end on your local machine, follow these steps:

1. **Clone the Repository**: If you haven't done so already, clone the repository using:
   ```bash
   git clone https://github.com/EPITECH-ESPEEN/ESPEEN-Frontend.git
   ```

2. **Navigate to the Project Directory**:
   ```bash
   cd ESPEEN-Frontend
   ```

3. **Install Dependencies**: Use npm or Yarn to install the required dependencies:
   - With npm:
     ```bash
     npm install
     ```
   - With Yarn:
     ```bash
     yarn install
     ```

<br>

### Running the Development Server

Once the dependencies are installed, you can start the development server to view the application in your browser:

1. **Start the Server**: Run the following command:
   ```bash
   npm start
   ```
   or, if using Yarn:
   ```bash
   yarn start
   ```

2. **Open Your Browser**: Navigate to `http://localhost:4000` to see the application in action.

<details>
<summary>⚠️ WARNING: Backend Running</summary>
For a fully functional website, ensure that the backend is running as well. The backend is essential for handling authentication and other server-side processes. You can find the backend setup instructions in the [Backend Documentation](https://github.com/EPITECH-ESPEEN/ESPEEN-Backend/wiki).
</details>

<br>

### Building for Production

To create an optimized build of the application for deployment, follow these steps:

1. **Run the Build Command**: Execute the following command:
   ```bash
   npm run build
   ```
   or, if using Yarn:
   ```bash
   yarn build
   ```

2. **Locate the Build Files**: After the build process completes, the optimized files will be located in the `build` directory, ready for deployment.

<br>

### Testing

To ensure the application works correctly and meets quality standards, tests are provided. You can run the existing tests using the following command:

1. **Run Tests**: Use the command below:
   ```bash
   npm test
   ```
   or, if using Yarn:
   ```bash
   yarn test
   ```

2. **Writing New Tests**: To contribute to the codebase, consider adding tests for new features. Use the same testing framework and follow the existing test structure.

With these setup instructions, you should be ready to develop, test, and contribute to the Espeen web front-end!

<br>
<br>


## 4. **Folder Structure**

### Overview

The Espeen web front-end follows a well-organized folder structure that facilitates easy navigation and understanding of the codebase. Below is an overview of the key directories and their purposes.

<br>

### Important Directories

- **`bin`**: Contains scripts for various utilities, such as the i18n translation script.

- **`public`**:
  - **`img`**: Stores images used in the application (e.g., logos).
  - **`index.html`**: The main HTML file that serves the React app.
  - **`manifest.json`**: Configuration file for Progressive Web App (PWA) settings.

- **`src`**: The main source code directory where all React components and logic are implemented.
  - **`components`**: Contains reusable React components organized into subdirectories based on functionality (e.g., auth components, buttons, layouts, etc.).
  - **`i18n`**: Holds internationalization files for handling translations.
  - **`redux`**: Contains state management files using Redux, including the store and feature slices.
  - **`router`**: Configuration for application routing.
  - **`services`**: Utility services for API calls and business logic.
  - **`styles`**: Global stylesheets and configuration for Tailwind CSS.
  - **`types`**: TypeScript type definitions used throughout the application.

- **Root Files**: Includes essential project files such as `package.json`, configuration files (e.g., `tsconfig.json`, `tailwind.config.js`), and the `README.md` for project documentation.

<br>

### File Naming Conventions

- Use **camelCase** for component files and folders names (e.g., `loginForm.tsx`).
- Organize components and related styles in the same directory whenever possible to maintain clarity.

By following this structure and naming convention, contributors can ensure consistency and maintainability throughout the project.

<br>
<br>


## 5. **Creating Components**

### Component Structure

When creating a new component in the Espeen project, follow the established structure and conventions to ensure consistency and clarity. A classic component should be organized as follows:

```typescript
/*
    Authors:
    >> Caroline BOILLY - { caroline.boilly@epitech.eu }
    >> Nathan TIROLF - { nathan.tirolf@epitech.eu }

    („• ֊ •„)❤
    ┏━U━━━U━━━━━━━━━━━━━┓
    ┃ Have a good day !             ┃
    ┗━━━━━━━━━━━━━━━━━━━┛
*/

/* ----- IMPORTS ----- */
import React from "react";
import { useSelector } from "react-redux";
import { Navigate } from "react-router-dom";
import { RootState } from "../../redux/store";

/* ----- PROPS ----- */
interface PrivateRouteProps {
    children: React.ReactNode;
}

/* ----- COMPONENT ----- */
const PrivateRoute: React.FC<PrivateRouteProps> = ({ children }) => {
    const { isAuthenticated } = useSelector((state: RootState) => state.auth);

    if (!isAuthenticated)
        return <Navigate to="/login" replace />;
    return <>{children}</>;
};

export default PrivateRoute;
```

<br>

### Writing Conventions

1. **Header**:
   - Include a header comment at the top of the file. List the authors and their emails for easy identification and communication.
   - A friendly message can be added for a personal touch.
   - So copy and paste the header when you create a new file (change/add your name and email).

2. **Imports**:
   - Group all imports together.
   - Use a comment (`/* ----- IMPORTS ----- */`) to indicate this section clearly.

3. **Props**:
   - Define the component's props using TypeScript interfaces. This ensures type safety and better documentation for other developers.
   - Use a comment (`/* ----- PROPS ----- */`) to denote this section.

4. **Component**:
   - Define the functional component with a clear and descriptive name, using **PascalCase** for the component name.
   - Implement the component logic following the props definition.
   - Use comments to describe key parts of the logic, making it easier for others to understand.

5. **Exporting the Component**:
   - Always export the component at the end of the file to make it available for import in other parts of the application.

### Additional Notes
- Ensure that your component adheres to the established folder structure and naming conventions.
- Maintain clarity with comments throughout the code, especially in complex logic, to enhance readability and maintainability.
- Aim for a clean and consistent style, which will make collaboration and onboarding easier for new developers.

<br>
<br>


## 6. **Automations**

### Page Creation and Usage

In the Espeen project, pages are managed through a centralized configuration file located at `/src/router/routerConfig.ts`. To create and configure a new page, follow these steps:

1. **Locate the Router Configuration**:
   Open the `routerConfig.ts` file to access the existing page configurations.

   ```typescript
   /*
       Authors:
       >> Caroline BOILLY - { caroline.boilly@epitech.eu }
       >> Nathan TIROLF - { nathan.tirolf@epitech.eu }

       („• ֊ •„)❤
       ┏━U━━━U━━━━━━━━━━━━━┓
       ┃ Have a good day !             ┃
       ┗━━━━━━━━━━━━━━━━━━━┛
   */

   /* ----- IMPORTS ----- */
   import EspeenPage from "../pages/espeenPage";
   import ServicesPage from "../pages/servicesPage";
   import AreaPage from "../pages/areaPage";
   import ProfilePage from "../pages/profilePage";
   import LoginPage from "../pages/loginPage";
   import { PageConfig } from "../types/routeConfig";

   /* ----- DATAS ----- */
   const PagesConfigs: PageConfig[] = [
       { name: 'Espeen', content: EspeenPage, logged: false, accessible: true, path: "/" },
       { name: 'services', content: ServicesPage, logged: true, accessible: true, path: "/services" },
       { name: 'AREA', content: AreaPage, logged: true, accessible: true, path: "/area" },
       { name: 'profile', content: ProfilePage, logged: true, accessible: false, path: "/profile" },
       { name: 'login', content: LoginPage, logged: false, accessible: false, path: "/login" },
   ]

   /* ----- FUNCTIONS ----- */
   export function getPagesConfigs(): PageConfig[] {
       return PagesConfigs;
   }
   ```

2. **Adding a New Page**:
   To add a new page, simply append it to the `PagesConfigs` array, ensuring that it adheres to the `PageConfig` type:

   ```typescript
   export type PageConfig = {
       name: string;
       content: React.FC;
       logged: boolean;
       accessible: boolean;
       path: string;
   }
   ```

   - **name**: The name of the page. If the first letter is uppercase, the i18n translation will be disabled, and the name will be used directly (e.g., "Espeen" does not require translation). For names that need translation, format the name as `dico.${name}` and ensure it is added to the i18n translation files.
     - _See below for details on how to contribute and use the i18n automation._
   - **content**: The component that represents the page. Page components follow a specific structure:
     ```typescript
     /*
         Authors:
         >> Caroline BOILLY - { caroline.boilly@epitech.eu }
         >> Nathan TIROLF - { nathan.tirolf@epitech.eu }

         („• ֊ •„)❤
         ┏━U━━━U━━━━━━━━━━━━━┓
         ┃ Have a good day !             ┃
         ┗━━━━━━━━━━━━━━━━━━━┛
     */

     /* ----- IMPORTS ----- */
     import React from "react";
     import MetaData from "../components/layout/metaData";
     import ServicesPageContent from "../components/layout/pages/servicesPage/servicesPageContent";

     /* ----- COMPONENT ----- */
     const ServicesPage: React.FC = () => {
         return (
             <div>
                 <MetaData title="Services" />
                 <div className="h-[80px]"></div>
                 <ServicesPageContent />
             </div>
         );
     };

     export default ServicesPage;
     ```
     The page component should call another component located in `/components/layout/pages/{page name}` that represents the content of the page.
   - **logged**: A boolean indicating whether the user must be authenticated to access the page.
   - **accessible**: A boolean indicating if the page is accessible from the navbar.
   - **path**: The URL path for the page.

<br>

### i18n Translation Automation

For managing internationalization (i18n) in the Espeen project, we have an automation script located at `/bin/i18nTranslation`. This script is designed to update and generate i18n translations, and it uses `gb-translation.json` as the base for all translations.

#### Updating and Generating Translations

1. **Base Translation File**:
   The `gb-translation.json` file serves as the authoritative source for all translation keys. Any new keys or updates should be made in this file.

2. **Adding a New Translation Language**:
   To add a new translation language, run the script with the following command:
    ```bash
    ./bin/i18nTranslation {Lang Code} {Lang Name}
    ```
    For example, to add the Chinese language, use:
    ```bash
    ./bin/i18nTranslation CN China
    ```
    - **Important**: The script uses the language code to retrieve the corresponding flag from an API (e.g., `https://flagsapi.com/CN/flat/64.png`). Ensure that the flag exists before adding a new language to avoid any issues.

3. **Updating All Existing Translations**:
To update all existing translations without adding a new language, simply run the script without any arguments:
    ```bash
    ./bin/i18nTranslation
    ```

#### Important Notes
- In all cases, the script relies on the `gb-translation.json` file as the only true source for translations. Ensure this file is always up-to-date with the necessary translation keys before running the script.

<br>
<br>


## 7. **Contributing to Espeen**

We use a structured process for contributing to the project, which includes creating branches, making commits, and using GitHub issues for tracking tasks.

<br>

### Branches
- Always create a new branch from `main` for any feature, bug fix, or other changes.
- Make the branch name as explicit as possible to describe the purpose of the work.
- Once your work is complete, create a pull request. A lead developer will review it before it can be merged into `main`.

<br>

### Commit Messages
Follow this format for your commits:
```
[{type}] {summary}
{details}
```
Where:
- **Type** indicates the nature of the commit:
    - `+` for additions
    - `-` for deletions
    - `~` for updates or fixes
- **Summary** provides a brief description of the change.
- **Details** (optional) offers further explanation of the commit if necessary.

<br>

### GitHub Project and Issues
We track features and fixes using GitHub issues.
Before starting on a task, check the issue board to see if the task is already defined.
Always reference relevant issues in your pull requests and commit messages to provide context for your changes.









## 8. **Authentication using Redux**

To handle authentication and user management we use redux.

<br>

### Get user informations
- Datas are stored in `redux.state.auth.user`
- You can use `useSelector()` to get the `state.auth`
- If you just need to check if the user is authenticated without getting all the informations, you can use `redux.state.isAuthenticated`
- `const { isAuthenticated } = useSelector((state) => state.auth);`

<br>

### Authentication persistence
- [Official documentation](https://blog.logrocket.com/persist-state-redux-persist-redux-toolkit-react/)
- We use `persist-redux` to keep the user connected.
- To completely logout the user, you need to `persist.purge()` to remove the connected user from the persistence.
![image](https://github.com/user-attachments/assets/3cf71439-4e95-4fff-885e-6b9ccd6f7f44)



