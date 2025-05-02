### 📋 Clear Problem Statement

Implement an **infinite scrolling list** in a React application using a paginated API (e.g., PokéAPI). As the user scrolls to the bottom of the page, new data should be automatically fetched and appended to the list without requiring manual interaction.

---

### 🧩 Functional Requirements

* Fetch and display a list of items using a public paginated API.
* Automatically load more items as the user scrolls near the bottom.
* Show a loading indicator while fetching new data.
* Prevent duplicate API calls during fast or overlapping scroll events.
* Handle API errors gracefully.

---

### 🧠 Scalable Architecture & State Management

* **Local state** (`useState`) is used for offset, loading, and data storage in simple implementations.
* For more complex scenarios, **Redux Toolkit with RTK Query** or **Zustand** can be used for centralized data handling.
* **Lazy loading** via `useLazyQuery` improves control over API calls and avoids caching issues.
* Infinite scrolling logic is isolated using `IntersectionObserver` for performance and maintainability.

---

### 🔁 Component Reusability

* The infinite scroll logic can be abstracted into a **custom hook** (e.g., `useInfiniteScroll`) that accepts a callback.
* The list rendering can be moved to a **generic `ItemList`** component that receives data and render logic via props.
* The loader and error UI can also be decoupled into **presentational components** (`<Loader />`, `<ErrorMessage />`).

---

### 💡 Clean Code Practices

* API logic separated into **dedicated slice or service** (e.g., RTK Query endpoint or `api.js`).
* Scroll event handling is optimized using `IntersectionObserver` instead of manually checking `scrollY`.
* Effect cleanup (`useEffect`) and safe async handling avoid memory leaks and race conditions.
* Avoids unnecessary state updates by checking loading flags and offset changes carefully.
* Uses meaningful variable names, proper typing (if using TypeScript), and minimal logic inside JSX.
