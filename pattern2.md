🧩 State Management Patterns

🌐 Context API
Avoid prop drilling by providing values globally.
const ThemeContext = React.createContext();

function App() {
  return (
    <ThemeContext.Provider value="dark">
      <Toolbar />
    </ThemeContext.Provider>
  );
}

function Toolbar() {
  const theme = React.useContext(ThemeContext);
  return <button className={theme}>Click</button>;
}

🎛 Reducer Pattern (useReducer)
Great for complex state logic.

function reducer(state, action) {
  switch (action.type) {
    case "increment": return { count: state.count + 1 };
    case "decrement": return { count: state.count - 1 };
    default: return state;
  }
}

const [state, dispatch] = React.useReducer(reducer, { count: 0 });

🎨 UI Patterns

⚖️ Controlled Components
Form elements fully managed by React.

function Form() {
  const [value, setValue] = React.useState("");
  return <input value={value} onChange={(e) => setValue(e.target.value)} />;
}
🌀 Compound Components
Flexible APIs with children.

function Modal({ children }) {
  return <div className="modal">{children}</div>;
}

Modal.Header = ({ children }) => <h2>{children}</h2>;
Modal.Body = ({ children }) => <p>{children}</p>;
Modal.Footer = ({ children }) => <div>{children}</div>;

Usage:

<Modal>
  <Modal.Header>Title</Modal.Header>
  <Modal.Body>Content</Modal.Body>
  <Modal.Footer>Actions</Modal.Footer>
</Modal>


🛡 Advanced Patterns

🧩 Render Props

function MouseTracker({ children }) {
  const [pos, setPos] = React.useState({ x: 0, y: 0 });
  return (
    <div onMouseMove={(e) => setPos({ x: e.clientX, y: e.clientY })}>
      {children(pos)}
    </div>
  );
}

<MouseTracker>{(pos) => <p>Mouse: {pos.x}, {pos.y}</p>}</MouseTracker>





🎩 HOC (Higher-Order Component)

function withLogger(Component) {
  return function Wrapped(props) {
    console.log("Props:", props);
    return <Component {...props} />;
  };
}

const LoggedButton = withLogger((props) => <button {...props}>Click</button>);


🔧 Useful Custom Hooks

⏱ useDebounce
Delay execution until user stops typing.

function useDebounce(value, delay = 500) {
  const [debounced, setDebounced] = React.useState(value);

  React.useEffect(() => {
    const handler = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(handler);
  }, [value, delay]);

  return debounced;
}


💾 useLocalStorage


function useLocalStorage(key, initialValue) {
  const [value, setValue] = React.useState(
    () => JSON.parse(localStorage.getItem(key)) || initialValue
  );

  React.useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue];
}
