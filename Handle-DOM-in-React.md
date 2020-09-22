# Handle DOM in React
## ref
render 메서드에서 생성된 DOM 노드나 React 엘리먼트에 접근
- animation 제어를 해야할 때
- focus,text, media 선택 제어가 필요할 때(DOM API 호출을 해야할 때)
- 외부 DOM Library 사용할 때
## 사용
- ``` const myRef=react.createRef()를 통해 생성 ```
- ref 속성을 통해 참조를 설정
- ``` const node=this.myRef.current; ref에 접근, ref의 current 속성   
``` 
const TextInput = () => {
  const textInput = useRef(null);

  const focusInput = () => {
    textInput.current.focus();
  }

  return (
    <div>
      <input
        type="text"
        ref={textInput}
      />
      <button onClick={focusInput}>
        Focus
      </button>
    </div>
  );
}

export default TextInput;
```
## Portal
부모 컴포넌트의 바깥에 DOM 노드로 자식을 렌더링
- modal, tooltip, 외부 layer 등
### 사용
``` ReactDOM.createPortal(child: React.ReactNode, container: HTMLElement) ```   
react root DOM node 외부에 React Element 그리기
```
const Modal = () => {
  return ReactDOM.createPortal(
    <div>I am a modal</div>,
    document.body.querySelector('#app')
  )
}

const App = () => {
  const [count, setCount] = React.useState(0);

  return (
    <div onClick={() => setCount(count + 1)}>
      <div>Hello!</div>
      <div>count: {count}</div>
      <Modal />
    </div>
  )
}

export default App
```
## Context
앱 전체에서 여러군데에서 사용되는 값(global value)을 상위에서 전달하는 방법
### 사용
- React.createContext(defaultValue); 통해 Context 객체를 생성
- <Context.Provider value={contextValue}> 를 통해 context 주입
- 하위 어느 component에서라도 useContext(Context) 통해 contextValue 획득가능
- context 사용 x   
```
function App() {
  return <Toolbar theme="green" />;
}

function Toolbar({ theme }) {
  return (
    <div>
      <ThemedButton theme={theme} />
    </div>
  );
}

const ThemedButton = ({ theme }) => (
  <button className={`button-${theme}`}>
    button
  </button>
)

export default App;
```
- context 사용   
```
const ThemeContext = createContext('green');

function App() {
  return (
    <ThemeContext.Provider value="blue">
      <Toolbar />
    </ThemeContext.Provider>
  );
}

function Toolbar() {
  return (
    <div>
      <ThemedButton />
    </div>
  );
}

const ThemedButton = () => {
  const theme = useContext(ThemeContext) //import themeprovider의 value값 받아옴
  return (
    <button className={`button-${theme}`}>
      button
    </button>
  )
}

export default App;

```
# Error Boundaries
Error: React App 전체를 unmount
## class component   
```
class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false };
  }

  static getDerivedStateFromError(error) {
    // Update state so the next render will show the fallback UI.
    return { hasError: true };
  }

  componentDidCatch(error, info) {
    // You can also log the error to an error reporting service
    logErrorToMyService(error, info);
  }

  render() {
    if (this.state.hasError) {
      // You can render any custom fallback UI
      return <h1>Something went wrong.</h1>;
    }

    return this.props.children;
  }
}
<ErrorBoundary>
  <MyWidget />
</ErrorBoundary>
```

# React 방식으로 사고하기
- Mock 준비
- 화면을 나눠서 컴포넌트 만들기
- 정적(static) 버전 만들기




