# 🚀 Complete React + JavaScript Notes (Beginner → Advanced, Interview Ready)

---

# 📌 1. Build Tools & Bundlers (Parcel / Webpack)

Modern React apps use bundlers to optimize code and improve performance.

## ❓ What is Parcel?

Parcel is a **zero-configuration bundler** used to build and optimize frontend applications.

### 🔹 Features of Parcel

- Dev Build → Fast development environment
- Local Server → Runs app on localhost
- HMR (Hot Module Replacement) → Updates code without full reload
- File Watching (C++ based) → Detects file changes efficiently
- Caching → Faster rebuilds
- Image Optimization → Compress images
- Minification → Removes unnecessary code
- Bundling → Combines multiple files
- Code Splitting → Load only required code
- Differential Bundling → Supports old & modern browsers
- Tree Shaking → Removes unused code
- HTTPS support
- Error Diagnostics

👉 **Why needed?**
Because large applications have many files, and bundlers make them optimized and production-ready.

---

# 📘 2. Core React Concepts

## ❓ What is React?

React is a **JavaScript library for building user interfaces**, especially single-page applications.

👉 It follows **component-based architecture**, meaning UI is broken into reusable pieces.

---

## ❓ Why React is called "React"?

Because it **reacts to changes in data (state)** and updates only the required part of UI efficiently.

---

## ❓ React vs ReactDOM

| React                      | ReactDOM              |
| -------------------------- | --------------------- |
| Core library               | DOM-specific          |
| Handles components & logic | Renders UI to browser |

👉 React = Brain
👉 ReactDOM = Hands (updates UI)

---

## ❓ What is JSX?

JSX allows writing HTML inside JavaScript.

```js
const element = <h1>Hello</h1>;
```

👉 Internally converted to:

```js
React.createElement("h1", {}, "Hello");
```

👉 JSX makes code readable and easier to write.

---

## ❓ What is Virtual DOM?

Virtual DOM is a **lightweight copy of the real DOM**.

### 🔥 Working:

1. React creates Virtual DOM
2. Compares with previous version (Diffing)
3. Updates only changed elements

👉 **Benefit:** Faster performance than direct DOM manipulation.

---

## ❓ What is Component?

Component = reusable UI block.

```js
function App() {
  return <h1>Hello</h1>;
}
```

👉 Components make code modular and maintainable.

---

## ❓ Types of Components

- Functional Components ✅ (modern, preferred)
- Class Components ❌ (older approach)

---

## ❓ What are Props?

Props are used to pass data from parent to child component.

```js
function User({ name }) {
  return <h1>{name}</h1>;
}
```

👉 Props are **read-only (immutable)**.

---

## ❓ What is State?

State is **internal data** of a component that can change over time.

```js
const [count, setCount] = useState(0);
```

👉 When state changes → component re-renders.

---

## ❓ What is useState?

A React Hook used to manage state in functional components.

👉 It returns:

- Current value
- Function to update value

---

## ❓ What is useEffect?

Used to handle side effects like:

- API calls
- DOM updates
- Timers

```js
useEffect(() => {
  console.log("Mounted");
}, []);
```

👉 `[]` means run only once (on mount).

---

## ❓ What is Key in React?

A unique identifier for list items.

```js
items.map((item) => <li key={item.id}>{item.name}</li>);
```

👉 Helps React optimize rendering and avoid bugs.

---

# 📘 3. Advanced React Concepts

## ❓ What is Reconciliation?

Process used by React to update DOM efficiently using **diffing algorithm**.

👉 It compares old Virtual DOM with new one.

---

## ❓ What is Fiber?

Fiber is React’s **internal architecture** that enables:

- Better performance
- Priority-based rendering
- Interruptible rendering

---

## ❓ Controlled vs Uncontrolled Components

### Controlled:

React controls input value

```js
<input value={state} onChange={(e) => setState(e.target.value)} />
```

### Uncontrolled:

DOM controls input

```js
<input ref={inputRef} />
```

---

## ❓ What is Context API?

Used to share data globally without passing props manually.

```js
const ThemeContext = createContext();
```

---

## ❓ What is Prop Drilling?

Passing props through multiple components unnecessarily.

👉 Problem → Hard to manage
👉 Solution → Context API

---

## ❓ What is Lazy Loading?

```js
const Comp = React.lazy(() => import("./Comp"));
```

👉 Loads component only when needed → improves performance.

---

## ❓ What is Code Splitting?

Breaking bundle into smaller chunks.

👉 Improves loading speed.

---

## ❓ What is Memoization?

```js
export default React.memo(Component);
```

👉 Prevents unnecessary re-renders.

---

## ❓ useMemo vs useCallback

| useMemo                | useCallback      |
| ---------------------- | ---------------- |
| Returns computed value | Returns function |

---

## ❓ What is Debouncing?

Delays execution until user stops typing.

👉 Example: search input

---

## ❓ What is Throttling?

Limits execution rate.

👉 Example: scroll events

---

# 📘 4. JavaScript (Must for React)

## ❓ What is Closure?

A function that remembers variables from its outer scope even after execution.

---

## ❓ What is Hoisting?

Variables and functions are moved to the top during execution.

---

## ❓ var vs let vs const

| var             | let          | const        |
| --------------- | ------------ | ------------ |
| function scoped | block scoped | block scoped |
| can redeclare   | cannot       | cannot       |

---

## ❓ Arrow Function

```js
const add = (a, b) => a + b;
```

---

## ❓ What is Promise?

Used for handling asynchronous operations.

```js
new Promise((resolve, reject) => {});
```

---

## ❓ Async/Await

```js
async function fetchData() {
  const res = await fetch(url);
}
```

👉 Makes async code readable.

---

## ❓ What is Event Loop?

Mechanism that handles async tasks in JavaScript.

---

## ❓ Difference between == and ===

- `==` → compares values
- `===` → compares value + type

---

## ❓ Shallow vs Deep Copy

- Shallow → copies reference
- Deep → copies actual value

---

## ❓ What is Event Delegation?

Handling events using parent element instead of multiple child elements.

---

## ❓ call vs apply vs bind

- call → executes immediately
- apply → same but takes array
- bind → returns new function

---

# 📘 5. HTML & Browser Concepts

## ❓ What is CDN?

A network of servers that deliver content faster based on location.

---

## ❓ What is crossorigin?

```html
<script crossorigin="anonymous"></script>
```

👉 Used for handling cross-origin requests.

---

## ❓ Async vs Defer

| Async                | Defer                       |
| -------------------- | --------------------------- |
| Executes immediately | Executes after HTML parsing |
| No order guarantee   | Maintains order             |

---

# 📘 6. NPM & Project Setup

## ❓ What is npm?

Node Package Manager used to install libraries.

---

## ❓ What is npx?

Executes packages without installing globally.

---

## ❓ Initialize Project

```bash
npm init -y
```

---

## ❓ Install Parcel

```bash
npm install -D parcel
```

---

## ❓ Run Project

```bash
npx parcel index.html
```

---

## ❓ Production Build

```bash
npx parcel build index.html
```

---

## ❓ What is Tree Shaking?

Removes unused code from bundle.

---

## ❓ What is HMR?

Updates modules without full reload.

---

## ❓ What is .parcel-cache?

Stores cache for faster builds.

---

# 📘 7. Git & Project Structure

## ❓ What is .gitignore?

```txt
node_modules
dist
.env
```

👉 Prevents unnecessary files from being pushed.

---

## ❓ package.json vs package-lock.json

| package.json         | package-lock.json    |
| -------------------- | -------------------- |
| defines dependencies | locks exact versions |

---

## ❓ What is node_modules?

Contains installed packages → should not be pushed.

---

## ❓ What is dist folder?

Optimized production code.

---

## ❓ What is browserslist?

Defines supported browsers.

---

# 🔥 8. Important Interview Questions

- What is Virtual DOM and how it works?
- Difference between state and props?
- What is reconciliation?
- What is closure?
- Explain event loop?
- What is memoization?
- Difference between async and await?

---

# 📚 Source

Improved and expanded from your original notes

---
