# Code Quality & Conventions 💻

Writing clean, consistent code is just as important as the feature itself.
Formatting

Formatting is enforced automatically. Merging poorly formatted code is not allowed.


Spell Check: Install the Code Spell Checker VS Code extension to prevent typos.

Auto-Formatting:

Install the Prettier - Code formatter VS Code extension.
In your VS Code settings, enable "Format On Save".
As a final check, you can run pnpm format from the root of the project before pushing your code.



# Code Style & Naming Conventions



Consistency is Key: New code should match the style of the existing codebase. If you encounter an anti-pattern, discuss a broader refactor with a senior developer instead of repeating it.

File Names: All lowercase, with words separated by dashes (like-this-file.tsx).

React Components: PascalCase (e.g., UserProfileCard).

Variables & Functions: camelCase (e.g., fetchUserData).

Global Constants: For true, non-changing constants (e.g., in a config.ts or constants.ts file), use UPPER_SNAKE_CASE (e.g., API_BASE_URL).

Component Architecture



# Styling Components:

Avoid modifying a shared component (e.g., from our Shadcn library) for a single use case. Apply specific styles locally where the component is used.
If a component composition or style pattern becomes repetitive (e.g., a button that always has a dropdown menu next to it), create a new, reusable component (ButtonWithDropdown) that combines them.



# Folder Structure:

Group logically related components into a single folder. For example, a UserProfile component might have sub-components like Avatar and InfoCard, which should all live inside a user-profile directory.



# Monorepo Shared Code:

If a component, hook, or utility is needed by more than one app in our monorepo, it must be placed in the packages/shared directory to be reusable.Welcome to the movie-hub-project wiki!
