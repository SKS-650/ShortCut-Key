# ⚛️🚀 React — Command & Shortcut Reference ⚛️🚀

> 🏷️ **Covers:** 🏗️ Setup · 🧩 Components · 🪝 Hooks · 🔀 Router · 📦 State Mgmt · 🎨 Styling · 🛠️ Dev Tools &nbsp;|&nbsp; 📅 **Updated:** 2026 &nbsp;|&nbsp; ⚛️ React 18.x / 19.x

---

## 📋🗂️ Table of Contents
- [🏗️ Project Setup](#️-project-setup)
- [▶️ Scripts & CLI](#️-scripts--cli)
- [🧩 Component Patterns](#-component-patterns)
- [🪝 Hooks Cheatsheet](#-hooks-cheatsheet)
- [📋 Props & State](#-props--state)
- [🔀 React Router](#-react-router)
- [📡 Fetching Data](#-fetching-data)
- [🎨 Styling Approaches](#-styling-approaches)
- [⚡ Performance Tricks](#-performance-tricks)
- [🛠️ Dev Tools & VS Code](#️-dev-tools--vs-code)
- [📦 Useful Packages](#-useful-packages)
- [🎯 Full Project Workflow](#-full-project-workflow)

---

## 🏗️🆕 Project Setup

### 🥇 Vite *(Recommended — Fastest)*

| 💬 Command | ⚡ Action |
|---|---|
| `npm create vite@latest myapp -- --template react` | ⚡ Create React app with **Vite** |
| `npm create vite@latest myapp -- --template react-ts` | 🔵 Vite + **TypeScript** |
| `cd myapp` | 📂 Enter project folder |
| `npm install` | 📥 Install **dependencies** |
| `npm run dev` | 🚀 Start **dev server** |

### 🥈 Create React App *(CRA — Classic)*

| 💬 Command | ⚡ Action |
|---|---|
| `npx create-react-app myapp` | 🏗️ Create app with **CRA** |
| `npx create-react-app myapp --template typescript` | 🔵 CRA + **TypeScript** |
| `cd myapp && npm start` | 🚀 Enter folder & **start** |

### 🥉 Next.js *(Full-Stack / SSR)*

| 💬 Command | ⚡ Action |
|---|---|
| `npx create-next-app@latest myapp` | 🏗️ Create **Next.js** app |
| `npx create-next-app@latest myapp --typescript` | 🔵 Next.js + **TypeScript** |
| `npm run dev` | 🚀 Start **dev server** |

### 📁 Vite Project Structure

```
╔══════════════════════════════════════════════════════╗
║          🏗️ REACT + VITE STRUCTURE 🏗️                ║
╠══════════════════════════════════════════════════════╣
║  📁 myapp/                                           ║
║  ├── 📄 index.html          🌐 HTML entry point      ║
║  ├── 📄 package.json        📦 deps & scripts        ║
║  ├── ⚙️  vite.config.js     ⚙️ Vite config           ║
║  ├── 📁 public/             🖼️ static assets          ║
║  └── 📁 src/                                         ║
║      ├── ⚛️  main.jsx       🚪 app entry point       ║
║      ├── ⚛️  App.jsx        🏠 root component        ║
║      ├── 🎨 App.css         🎨 root styles           ║
║      ├── 📁 components/     🧩 reusable components   ║
║      ├── 📁 pages/          📄 page components       ║
║      ├── 📁 hooks/          🪝 custom hooks          ║
║      ├── 📁 context/        🌐 context providers     ║
║      ├── 📁 assets/         🖼️ images, fonts         ║
║      └── 📁 utils/          🔧 helper functions      ║
╚══════════════════════════════════════════════════════╝
```

---

## ▶️🛠️ Scripts & CLI

| 💬 Command | ⚡ Action |
|---|---|
| `npm run dev` | 🚀 Start **development** server *(Vite)* |
| `npm start` | 🚀 Start dev server *(CRA)* |
| `npm run build` | 📦 **Build** for production |
| `npm run preview` | 👁️ Preview **production build** locally *(Vite)* |
| `npm test` | 🧪 Run **tests** |
| `npm run lint` | 🔍 Run **ESLint** |
| `npm install package` | 📥 Install a **package** |
| `npm install -D package` | 📥🛠️ Install **dev dependency** |
| `npm uninstall package` | 🗑️ Remove a package |
| `npm update` | ⬆️ Update all packages |
| `npm list` | 📋 List installed packages |
| `Ctrl + C` | 🛑 **Stop** dev server |

---

## 🧩✨ Component Patterns

### 🔵 Function Component *(Modern Standard)*

```jsx
// ⚛️ src/components/Card.jsx

// ─────────────────────────────────────────────────────
// 🧩 Function Component with Props
// ─────────────────────────────────────────────────────
function Card({ title, description, emoji = '⭐' }) {   // 🏷️ props + default
  return (
    <div className="card">                              {/* 🎨 container */}
      <h2>{emoji} {title}</h2>                         {/* 🔤 heading */}
      <p>{description}</p>                             {/* 📝 body */}
    </div>
  );
}

export default Card;                                    // 📤 export
```

### 🟢 Arrow Function Component

```jsx
// ⚛️ Arrow function style (also common)
const Button = ({ label, onClick, variant = 'primary' }) => {
  return (
    <button
      className={`btn btn-${variant}`}                 // 🎨 dynamic class
      onClick={onClick}                                 // 🖱️ click handler
    >
      {label}                                           // 🔤 label text
    </button>
  );
};

export default Button;                                  // 📤 export
```

### 📄 Page Component Example

```jsx
// 📄 src/pages/Home.jsx

import { useState, useEffect } from 'react';           // 🪝 hooks
import Card from '../components/Card';                  // 🧩 component

function Home() {
  const [data, setData] = useState([]);                 // 🗃️ state
  const [loading, setLoading] = useState(true);         // ⏳ loading state

  useEffect(() => {                                     // 🔄 side effect
    fetch('/api/posts')
      .then(res => res.json())                          // 📡 parse JSON
      .then(data => {
        setData(data);                                  // ✅ set data
        setLoading(false);                              // ✅ done loading
      });
  }, []);                                               // 🔒 run once

  if (loading) return <p>⏳ Loading...</p>;             // ⏳ loading UI

  return (
    <div>
      <h1>🏠 Home</h1>
      {data.map(item => (                               // 🔁 render list
        <Card key={item.id} title={item.title} />       // 🧩 component
      ))}
    </div>
  );
}

export default Home;
```

---

## 🪝🔮 Hooks Cheatsheet

### 🗃️ useState — Local State

```jsx
import { useState } from 'react';

// 🔢 Number state
const [count, setCount] = useState(0);             // 🗃️ init = 0
setCount(count + 1);                               // ➕ increment
setCount(prev => prev + 1);                        // ✅ functional update (safer)

// 🔤 String state
const [name, setName] = useState('');              // 🔤 init = empty
setName('Alice');                                  // ✏️ update

// 📦 Object state
const [user, setUser] = useState({ name: '', age: 0 });
setUser(prev => ({ ...prev, name: 'Alice' }));     // 🔄 spread + update

// 📋 Array state
const [items, setItems] = useState([]);
setItems(prev => [...prev, newItem]);              // ➕ add item
setItems(prev => prev.filter(i => i.id !== id));  // 🗑️ remove item
```

### 🔄 useEffect — Side Effects

```jsx
import { useEffect } from 'react';

useEffect(() => {
  // 🚀 runs after every render
});

useEffect(() => {
  // 🔒 runs ONCE on mount (like componentDidMount)
}, []);

useEffect(() => {
  // 🔁 runs when 'value' changes
}, [value]);

useEffect(() => {
  const timer = setInterval(() => {}, 1000);       // ⏰ start timer
  return () => clearInterval(timer);               // 🧹 cleanup on unmount
}, []);
```

### 🌐 useContext — Global State

```jsx
import { createContext, useContext, useState } from 'react';

// 🏗️ Create context
const ThemeContext = createContext();               // 🌐 create

// 🎁 Provider component
export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');     // 🗃️ state
  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}                                   // 👶 wrap children
    </ThemeContext.Provider>
  );
}

// 🪝 Custom hook to consume
export const useTheme = () => useContext(ThemeContext);  // 🎣 hook

// 🧩 Usage in any component
function Navbar() {
  const { theme, setTheme } = useTheme();          // 🎣 consume
  return <button onClick={() => setTheme('dark')}>🌙 Dark</button>;
}
```

### 📌 useRef — DOM & Mutable Values

```jsx
import { useRef } from 'react';

// 🎯 DOM reference
const inputRef = useRef(null);                     // 📌 create ref
<input ref={inputRef} />                           // 🔗 attach to element
inputRef.current.focus();                          // 🎯 focus the input

// 🔢 Mutable value (doesn't trigger re-render)
const countRef = useRef(0);                        // 📌 mutable ref
countRef.current++;                                // ➕ update (no re-render)
```

### 🧠 useMemo — Memoize Values

```jsx
import { useMemo } from 'react';

// 🧠 Only recalculates when 'items' changes
const total = useMemo(() => {
  return items.reduce((sum, item) => sum + item.price, 0);  // 💰 sum
}, [items]);                                       // 🔒 dependency
```

### ⚡ useCallback — Memoize Functions

```jsx
import { useCallback } from 'react';

// ⚡ Stable function reference (for child components)
const handleClick = useCallback(() => {
  console.log('🖱️ clicked', id);
}, [id]);                                          // 🔒 only recreate when id changes
```

### 🔀 useReducer — Complex State

```jsx
import { useReducer } from 'react';

// 🏗️ Reducer function
function reducer(state, action) {                  // 🔀 state machine
  switch (action.type) {
    case 'INCREMENT': return { count: state.count + 1 };  // ➕
    case 'DECREMENT': return { count: state.count - 1 };  // ➖
    case 'RESET':     return { count: 0 };                // 🔄
    default:          return state;
  }
}

// 🪝 Usage
const [state, dispatch] = useReducer(reducer, { count: 0 });  // 🗃️ init
dispatch({ type: 'INCREMENT' });                   // ➕ trigger action
```

---

## 📋🔗 Props & State

| 🏷️ Pattern | 💡 Code Example |
|---|---|
| ✅ Pass prop | `<Card title="Hello" count={42} active={true} />` |
| 🔧 Default prop | `function Card({ title = 'Default' })` |
| 📦 Spread props | `<Card {...obj} />` |
| 👶 Children | `<Modal>{children}</Modal>` → `{ children }` in component |
| 🔁 Render list | `items.map(i => <Item key={i.id} {...i} />)` |
| ❓ Conditional render | `{isOpen && <Modal />}` |
| 🔀 Ternary render | `{isLoading ? <Spinner /> : <Content />}` |
| ⬆️ Lift state up | Move `useState` to parent, pass setter as prop |
| 🌐 Global state | Use `useContext` or Zustand / Redux |

> ⚠️ **Always use a unique `key` prop** when rendering lists — never use array index if list can change order! 🚨

---

## 🔀🗺️ React Router

### 📥 Install

```bash
npm install react-router-dom    # 📥 install router
```

### ⚙️ Setup in main.jsx / App.jsx

```jsx
// ⚛️ src/main.jsx
import { BrowserRouter } from 'react-router-dom';   // 🔀 import

<BrowserRouter>                                      // 🌐 wrap entire app
  <App />
</BrowserRouter>
```

### 🔗 Define Routes

```jsx
// ⚛️ src/App.jsx
import { Routes, Route, Link, NavLink } from 'react-router-dom';
import Home    from './pages/Home';                  // 📄 page
import About   from './pages/About';                 // 📄 page
import Profile from './pages/Profile';               // 📄 page
import NotFound from './pages/NotFound';             // 📄 404

function App() {
  return (
    <>
      {/* 🧭 Navigation */}
      <nav>
        <NavLink to="/">🏠 Home</NavLink>
        <NavLink to="/about">ℹ️ About</NavLink>
      </nav>

      {/* 🔀 Routes */}
      <Routes>
        <Route path="/"            element={<Home />} />     {/* 🏠 */}
        <Route path="/about"       element={<About />} />    {/* ℹ️ */}
        <Route path="/user/:id"    element={<Profile />} />  {/* 🔢 dynamic */}
        <Route path="*"            element={<NotFound />} /> {/* 🚨 404 */}
      </Routes>
    </>
  );
}
```

### 🪝 Router Hooks

| 🪝 Hook | ⚡ Action |
|---|---|
| `useNavigate()` | 🔀 Programmatic **navigation** |
| `useParams()` | 🔢 Get **URL params** e.g. `:id` |
| `useLocation()` | 📍 Get **current location** object |
| `useSearchParams()` | 🔍 Get/set **query string** params |

```jsx
import { useNavigate, useParams } from 'react-router-dom';

const navigate  = useNavigate();                     // 🔀 navigate hook
const { id }    = useParams();                       // 🔢 get :id from URL

navigate('/home');                                   // 🔀 go to route
navigate(-1);                                        // ⬅️ go back
```

---

## 📡🌐 Fetching Data

### 🔵 useEffect + fetch

```jsx
const [data, setData]       = useState(null);        // 🗃️ data state
const [loading, setLoading] = useState(true);        // ⏳ loading
const [error, setError]     = useState(null);        // ❌ error

useEffect(() => {
  fetch('https://api.example.com/posts')             // 📡 fetch
    .then(res => {
      if (!res.ok) throw new Error('❌ Network error');
      return res.json();                             // 📋 parse
    })
    .then(data  => { setData(data);    setLoading(false); })   // ✅
    .catch(err  => { setError(err);    setLoading(false); });  // ❌
}, []);
```

### 🟡 Async / Await style

```jsx
useEffect(() => {
  const getData = async () => {                      // 🔄 async function
    try {
      const res  = await fetch('/api/posts');        // 📡 await fetch
      const json = await res.json();                 // 📋 await parse
      setData(json);                                 // ✅ set data
    } catch (err) {
      setError(err.message);                         // ❌ handle error
    } finally {
      setLoading(false);                             // ✅ always done
    }
  };
  getData();                                         // 🚀 call it
}, []);
```

### 🔥 TanStack Query *(Recommended for real apps)*

```bash
npm install @tanstack/react-query    # 📥 install
```

```jsx
import { useQuery } from '@tanstack/react-query';    // 📥 import

const { data, isLoading, error } = useQuery({
  queryKey: ['posts'],                               // 🔑 cache key
  queryFn: () => fetch('/api/posts').then(r => r.json()),  // 📡 fetcher
});

{isLoading && <p>⏳ Loading...</p>}                  // ⏳ loading UI
{error     && <p>❌ Error: {error.message}</p>}      // ❌ error UI
{data      && data.map(p => <div key={p.id}>{p.title}</div>)} // ✅ data
```

---

## 🎨🖌️ Styling Approaches

| 🎨 Method | 💡 Usage |
|---|---|
| 🌐 Global CSS | `import './App.css'` → standard CSS file |
| 🧩 CSS Modules | `import styles from './Card.module.css'` → `className={styles.card}` |
| 💅 Styled Components | `const Box = styled.div\`color: red;\`` |
| 🌊 Tailwind CSS | `<div className="flex items-center gap-4 p-4 bg-blue-500">` |
| 🎨 Inline styles | `<div style={{ color: 'red', fontSize: '16px' }}>` |

### 🌊 Tailwind Setup *(Vite)*

```bash
npm install -D tailwindcss postcss autoprefixer   # 📥 install
npx tailwindcss init -p                           # ⚙️ init config
```

```js
// ⚙️ tailwind.config.js
content: ['./index.html', './src/**/*.{js,jsx,ts,tsx}'],  // 🔍 scan files
```

```css
/* 🎨 src/index.css — add at top */
@tailwind base;        /* 🔵 base styles    */
@tailwind components;  /* 🧩 components     */
@tailwind utilities;   /* ⚡ utility classes */
```

---

## ⚡🧠 Performance Tricks

| 🔧 Technique | ⚡ Purpose |
|---|---|
| `React.memo(Component)` | 🧠 Skip re-render if props unchanged |
| `useMemo(() => val, [deps])` | 🧠 Memoize **expensive value** |
| `useCallback(() => fn, [deps])` | ⚡ Memoize **function reference** |
| `React.lazy(() => import('./Comp'))` | 🦥 **Lazy load** component *(code splitting)* |
| `<Suspense fallback={<Loader/>}>` | ⏳ Show fallback while **lazy loading** |
| `key` prop on list items | 🔑 Efficient **DOM diffing** |
| Avoid anonymous functions in JSX | ⚡ Prevents unnecessary re-renders |
| Split large components | 🧩 Smaller re-render surface |

```jsx
// 🦥 Lazy loading + Suspense
const HeavyChart = React.lazy(() => import('./HeavyChart'));  // 🦥 lazy

<Suspense fallback={<p>⏳ Loading chart...</p>}>             // ⏳ fallback
  <HeavyChart />
</Suspense>
```

---

## 🛠️🟦 Dev Tools & VS Code

### 🔧 Browser Extensions

| 🧩 Extension | ⚡ Purpose |
|---|---|
| ⚛️ React Developer Tools | 🔍 Inspect component tree, props, state |
| 🔴 Redux DevTools | 🔍 Debug Redux / Zustand state |

### 🟦 VS Code Extensions for React

| 🧩 Extension | ⚡ Purpose |
|---|---|
| `ES7+ React/Redux Snippets` | ⚡ Type `rafce` → full component scaffold |
| `Prettier` | 🎨 Auto-format JSX / JS |
| `ESLint` | 🔍 Catch bugs & bad patterns |
| `Auto Rename Tag` | 🏷️ Rename opening + closing JSX tag together |
| `Path IntelliSense` | 📂 Autocomplete import paths |
| `Tailwind CSS IntelliSense` | 🌊 Autocomplete Tailwind classes |

### ⚡ Useful VS Code Snippets *(ES7 extension)*

| ⌨️ Type | ⚡ Expands to |
|---|---|
| `rafce` | ⚛️ Arrow function component + export |
| `rfce` | ⚛️ Regular function component + export |
| `useState` | 🗃️ `const [state, setState] = useState()` |
| `useEffect` | 🔄 `useEffect(() => {}, [])` |
| `imr` | 📥 `import React from 'react'` |
| `imrs` | 📥 `import React, { useState } from 'react'` |
| `clg` | 🖨️ `console.log()` |

---

## 📦🧰 Useful Packages

| 📦 Package | ⚡ Purpose |
|---|---|
| `react-router-dom` | 🔀 Client-side **routing** |
| `@tanstack/react-query` | 📡 **Data fetching** & caching |
| `axios` | 🌐 HTTP client *(nicer than fetch)* |
| `zustand` | 🐻 Lightweight **global state** |
| `redux toolkit` | 🔴 Full **Redux** state management |
| `react-hook-form` | 📝 Performant **form handling** |
| `zod` | ✅ **Schema validation** |
| `react-hot-toast` | 🍞 Beautiful **toast notifications** |
| `framer-motion` | 🎬 Smooth **animations** |
| `lucide-react` | 🎨 Clean **icon library** |
| `clsx` | 🎨 Conditional **className** helper |
| `date-fns` | 📅 Lightweight **date** utilities |
| `@tanstack/react-table` | 📊 Powerful **data tables** |
| `react-select` | 🔽 Fancy **dropdown / select** |
| `react-dropzone` | 📁 Drag-and-drop **file upload** |

---

## 🎯⚡ Full Project Workflow

```
╔══════════════════════════════════════════════════════╗
║          ⚛️ REACT PROJECT WORKFLOW ⚛️                 ║
╠══════════════════════════════════════════════════════╣
║  🏗️ 1. CREATE PROJECT                                ║
║  ─────────────────────────────────────────────────  ║
║  npm create vite@latest myapp -- --template react    ║
║  cd myapp                   📂 enter folder          ║
║  npm install                📥 install deps          ║
║  npm run dev                🚀 start dev server      ║
║  → http://localhost:5173/   🌐 open browser          ║
║                                                      ║
║  🧩 2. BUILD COMPONENTS                              ║
║  ─────────────────────────────────────────────────  ║
║  src/components/            🧩 reusable pieces       ║
║  src/pages/                 📄 page-level views      ║
║  src/hooks/                 🪝 custom hooks          ║
║  src/context/               🌐 global state          ║
║                                                      ║
║  🔀 3. ADD ROUTING                                   ║
║  ─────────────────────────────────────────────────  ║
║  npm install react-router-dom  📥 install            ║
║  Wrap app in <BrowserRouter>   🌐 setup              ║
║  Define <Routes> + <Route>     🔀 wire pages         ║
║                                                      ║
║  📡 4. FETCH DATA                                    ║
║  ─────────────────────────────────────────────────  ║
║  useEffect + fetch / axios  📡 simple fetching       ║
║  TanStack Query             🔥 production fetching   ║
║                                                      ║
║  🎨 5. STYLE IT                                      ║
║  ─────────────────────────────────────────────────  ║
║  CSS Modules / Tailwind / Styled Components  🎨      ║
║                                                      ║
║  📦 6. BUILD & DEPLOY                                ║
║  ─────────────────────────────────────────────────  ║
║  npm run build              📦 production build      ║
║  npm run preview            👁️ test prod build       ║
║  → deploy dist/ folder      🌍 to Vercel/Netlify     ║
╚══════════════════════════════════════════════════════╝
```

---

## 🔥⚡ React Cheatsheet — Quick Scan

```
╔══════════════════════════════════════════════════════╗
║          ⚛️ REACT QUICK REFERENCE ⚛️                  ║
╠══════════════════════════════════════════════════════╣
║  🪝 HOOKS AT A GLANCE                                ║
║  ─────────────────────────────────────────────────  ║
║  useState      🗃️ local state                        ║
║  useEffect     🔄 side effects / lifecycle           ║
║  useContext    🌐 consume global context             ║
║  useRef        📌 DOM refs / mutable values          ║
║  useMemo       🧠 memoize expensive value            ║
║  useCallback   ⚡ memoize function reference         ║
║  useReducer    🔀 complex state machine              ║
║                                                      ║
║  🧩 COMPONENT RULES                                  ║
║  ─────────────────────────────────────────────────  ║
║  ✅ Start name with Capital letter                   ║
║  ✅ Return single root element (or <>...</>)         ║
║  ✅ Always use key= on list items                    ║
║  ✅ Never mutate state directly                      ║
║  ❌ No hooks inside loops / conditions               ║
║  ❌ No side effects directly in render               ║
║                                                      ║
║  📡 DATA FLOW                                        ║
║  ─────────────────────────────────────────────────  ║
║  Parent → Child   📋 props (one-way down)            ║
║  Child → Parent   ⬆️ callback functions              ║
║  Any → Any        🌐 Context / Zustand / Redux       ║
╚══════════════════════════════════════════════════════╝
```

---

> 📌 **Pin this file** &nbsp;|&nbsp; ⚛️ React 18.x / 19.x &nbsp;·&nbsp; ⚡ Vite &nbsp;·&nbsp; 🔀 React Router &nbsp;·&nbsp; 🌊 Tailwind &nbsp;|&nbsp; 📅 Updated 2026
