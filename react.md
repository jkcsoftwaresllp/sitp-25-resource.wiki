## **React Training Topics (with .module.css)**

### **Day 1: React Fundamentals**

* Introduction to React
* Setting up a React project using Vite
* JSX syntax and rules
* Functional Components vs Class Components
* Props and component reusability
* Folder structure best practices

> Mini Task: Build a simple "Profile Card" using props

---

### **Day 2: State Management & Events**

* `useState` Hook
* Handling input and button events
* Conditional rendering (`if`, `ternary`, `&&`)
* List rendering with `map`
* Key prop importance

> Mini Task: Build a Todo List with add/remove functionality

---

### **Day 3: Component Styling (.module.css)**

* Why use CSS Modules
* Setting up `.module.css` with Vite + React
* Scoped styling vs global styling
* Naming conventions and class binding
* Styling dynamic elements conditionally

```js
import styles from './Button.module.css'
```

```html
<button className={styles.primaryButton}>Click Me</button>
```

> Mini Task: Style previous components using `.module.css` with hover/focus/active states

---

### **Day 4: Hooks and Component Composition**

* Deep dive into `useEffect`
* Basic API calls using `fetch` or `axios`
* Splitting large components into smaller ones
* Passing functions between parent and child

> Mini Task: Fetch user data from a mock API and render using reusable Card component

---

### **Day 5: Forms & Controlled Components**

* Controlled vs uncontrolled components
* Form elements: input, select, checkbox
* Form validation basics
* Handling form submission

> Mini Task: Build a simple registration form and show submitted data in a styled card

---

### **Day 6: Routing and Navigation**

* React Router DOM setup
* `BrowserRouter`, `Routes`, `Route`, `Link`
* Route params and nested routes
* 404 pages and redirects

> Mini Task: Create a multi-page app (Home, About, Contact)

---

### **Day 7: Component Reusability and Best Practices**

* Component composition
* File/folder organization for large projects
* Importance of prop types (optionally with TypeScript or PropTypes)
* Reusable UI components (e.g., Button, Modal, Input)

> Mini Task: Refactor all mini projects into a single component-driven app

---

## Optional Add-ons (for advanced learners)

* Integrating Tailwind or Styled-Components (comparison)
* State management using Context API
* Deploying React apps using Vercel or Netlify
* Writing unit tests with Jest and React Testing Library

