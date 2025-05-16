## Topics for Interns to Study: *State Management & Hooks (React)*

### **Foundational Topics**

1. **What is State in React?**

   * Concept of component state
   * Difference between state and props

2. **The `useState` Hook**

   * Syntax and usage
   * Updating state correctly (functional updates)
   * Managing primitive vs. complex state (arrays, objects)

3. **The `useEffect` Hook**

   * Running side effects (API calls, timers, subscriptions)
   * Dependency array usage
   * Cleanup functions

4. **Props vs. State**

   * When to use props vs. state
   * Passing state and functions between components


### **Intermediate Topics**

5. **State Lifting**

   * Sharing state between sibling components
   * Moving state up to the nearest common ancestor

6. **Derived State**

   * Avoiding unnecessary state duplication
   * Computing values from existing props/state

7. **The `useContext` Hook**

   * Avoiding prop drilling
   * Creating and consuming global state within a component tree

8. **The `useRef` Hook**

   * Accessing DOM nodes
   * Storing mutable values without re-renders

9. **The `useMemo` & `useCallback` Hooks**

   * Performance optimization
   * Preventing unnecessary re-computations and re-renders


### **Advanced Topics**

10. **Custom Hooks**

* Creating reusable logic
* Separating concerns within a component

11. **Global State Management Solutions**

* When to move beyond `useContext`
* Overview of:

  * **Redux Toolkit**
  * **Zustand**
  * **Recoil**
  * **Jotai**
  * **React Query (for server state)**

12. **React Query (TanStack Query)**

* Managing asynchronous data (API calls)
* Caching, pagination, background sync

13. **Redux Toolkit (RTK)**

* Slices, store, reducers, actions
* DevTools and middleware (e.g., `redux-thunk`, `redux-saga`)

14. **State Management Best Practices**

* Co-locating state with where it’s used
* Normalizing state structure
* Avoiding overuse of global state


### Tools & Resources to Explore

| Tool / Library | Purpose                         |
| -------------- | ------------------------------- |
| React DevTools | Debugging component state/hooks |
| Zustand        | Lightweight global state        |
| Redux DevTools | Inspect Redux store changes     |
| React Query    | Async state and caching         |
| Storybook      | Isolate and test hook-driven UI |

