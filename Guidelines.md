# General Guidelines
- Use module resolvers. This means that instead of importing relatively like for example `../../components`, you can use `@components` to access the components folders. To check more about the aliases go to `babel.config.js`.
- Always name files that contain components `.jsx`, otherwise `.js`
- Imports should always have `react`, followed by empty space, library imports, empty space, then our imports.
- Styles now live on the same file as the components being styled with.

### Folder structure
- **@types**: global types are stored here, for example, navigation types, and data model typings (e.g., `user`, `dorm`)
- **assets**: general assets go here
- **components**
	- **common**: simple, pure (no state), components that can be moved from project to project and are not coupled with the project requirements like buttons
	- **modules**: simple, pure components that are coupled with the project for example DormCard has an idea of how a dorm listing is structured it has a name, location, and image. This is not transferable to other projects.
	- **screens**: components that represent a page, the state lives here.
	- **templates**: components that template a page, for example, a page with a sidebar, instead of placing the sidebar for every page, you can have a PageWithSidebarTemplate
- **constants**: global constants, for example, API strings
- **config**: configuration files
- **hooks**: custom hooks lie here
- **navigation**: here lie the routing components such as stack navigation, and bottom tab navigation
- **services**: this is just our entry point to Firebase, if ever you need to retrieve something from Firebase create a function here, or essentially a service. For example, if you want dorm listings, you can have a dorm service with the `getDormListings` function.
- **theme**: colors, fonts, and other stuff
- **utils**: if you need a utility function like for example you would want us to use a format tool for formatting dates etc, we can use this.

### Typescript Guidelines
- Always name files as `.ts`, if they contain components use `.tsx`
- Use `interfaces` for types for props, you can see a similar example in `@components/common/Button.tsx`
- Types for props must live with the components that they are being consumed, and would always follow after the imports.
- Global Types gets stored in `@types`.
- Imports should always start with `react` imports, followed by an empty space, then library and `react-native` imports, followed by another empty space, then `type` imports, and our local imports.
- Always use `import type` when importing types

### Install the following Extensions in VSCode
- Prettier
- ESLint