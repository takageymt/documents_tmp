# Redux Concepts
Redux は action と呼ばれるイベントによってアプリケーションの state を管理・更新するパターンであり、ライブラリである。

## State Management
- state: ある時点でのアプリケーションの状態
- view: UIベース
- actions: ユーザアクションによるイベントであり、stateのアップデートを促す

### one-way data flow
  +--\>state--+
  |          |
action<-----view

state が view を更新し、view からユーザが操作を行って action が発生し、action によって state が更新される、という１方向のデータフローを保つ。
複数のコンポーネントが１つのstateを共有することがある。Reduxでは、すべてのstateを管理する唯一のStoreを持ち、すべてのコンポーネントからアクセスできるようになっている。

### Reducer
Reducerは現在のstateとactionから、新しいstateを計算するイベントリスナーと考えることができる。
- state と action からのみ newState を更新する
- newState の更新は immutable に行う必要がある
- 非同期ロジックや確率的ロジックのほか、いかなるサイド・エフェクトも含んではならない

### Store
Storeはすべてのアプリケーションのstateを一元管理する。StoreはReducerを受け取って生成され、getStateメソッドによって現在のstateを取得できる。
Storeはdispatchメソッドを持っており、これが唯一Store内のstateを更新する方法である。dispatchはactionを引数に取る。
典型的には、dispatchの引数にaction creatorの戻り値を渡す。

### Selectors
SelectorはStoreのstateを引数に取り、stateの一部のプロパティを取り出すための関数。

### Slice
典型的なaction creatorとして、引数をそのまま action.payload につめるような関数を考えることができる。実際、ほとんどのケースではこのaction creatorで事足りるので、実装の裏で自動生成されれば便利である。
また、reducerも各stateごとに独立に定義できたほうが、単一の巨大なreducerの中で条件分岐を書くよりもコードが読みやすい。
そういった「state、action creator、reducer」を単位としてまとめたものがsliceである。
sliceにはstate名、初期state、reducerを定義でき、reducerからaction creatorが自動生成される。
具体的には、slice.reducer に定義した関数と同名のaction creatorがslice.actions に自動生成される。各actionの名前にはstate名とaction creator名(reducer名)が連結されたものが使われる。
デフォルトで生成される action creator は、引数の内容を action.payload につめた action を返す。reducer に prepare 関数を定義すると、action creator の内容を変えることができる。
Thunk Action Creator など、Slice の外部で定義された action に対する reducer を定義するには、extraReducer を使う。extraReducer は builder を引数にとり、ビルダーパターンによってある action に対する reducer を追加できる。

## Redux Application Data Flow
- initial setup
    - Root Reducerを使ってRedux Storeが作られる
    - Storeはinitial stateのため一度だけroot reducerを呼ぶ
    - Store内のinitial stateを使ってUIを描画する
- Updates
    - ユーザ操作が行われる
    - actionをStoreにdispatchする
    - Storeは受け取ったactionと内部のstate,reducerを使って、新しいstateを計算する
    - StoreはStoreの更新をサブスクライブしているすべてのUIに通知を送る
    - 各コンポーネントは新しいデータを使って再描画される

# Redux App Structure
## Application Contents
- src/
    - index.js: the staring point for the app
    - App.js: the top-level React component
    - app/
        - store.js: creates the Redux store instance
    - feature/
        - counter/
            - Counter.js: a React component that shows the UI for the counter feature
            - counterSlice.js: the Redux logic for the counter feature

`configureStore` に渡すオブジェクトに `reducer:{counter:counterReducer}` のように設定すると、Storeに`state.counter`が保存されていることと、`counter`のアクションをdispatchしたときにcounterReducerが使われることを示す。

Storeはmiddlewareとenhancersでカスタマイズすることができる。

## The React Component and Hooks
Storeにあるstateは`store.getState()`で取得できる。そのため、あるコンポーネントで使用したい値はsliceファイルで定義したSelectorを使って次のように取得できることが期待される。
```
const count = selectCount(store.getState())
```
しかし、コンポーネントファイルにstoreをインポートすることは禁止されている。`useSelector` hook は、引数にSelectorを渡すことで、上記と同じことを裏側でやってくれる。
また、`useSelector`はactionがdispatchされてstoreが更新されたときに、自動的にSelectorを再実行してくれる。Selectorの戻り値が変わっていたとき、`useSelector`はコンポーネントが描画し直されることを保証してくれる。

同様に、Redux storeにactionをdispatchするとき、我々はaction creatorと一緒に
```
store.dispatch(increment()) // incrementは引数を取らない=payloadのないactionを作るaction creator
```
を実行する必要があるが、コンポーネントファイルからstoreにはアクセスできないので、他の方法でdispatchメソッドにアクセスする必要がある。
そのために、React-Reduxライブラリでは`useDispatch`という、まさに`store.dispatch`そのものを返すHookが提供されている。

## Providing Redux Store
React Appのレンダリングには`ReactDOM.render(<App />)`を使うが、アプリケーション内で`useSelector`や`useDispatch`を正しく動かすために、代わりに`ReactDOM.render(<Provider store={store}><App /></Provider>)`のようにする。

## Async Logic
Redux には標準で Redux-thunk ミドルウェアが搭載されている。ミドルウェアは、UIから dispatch された action を reducer に渡す前に、加工したり、遅延したりするのに使うことができる。
redux-thunk は ThunkAction という特別な action を dispatch することで、非同期処理を action に含めることができる。
通常の action がオブジェクトであるのに対し、ThunkAction は (dispatch, getState) を引数に取る関数である。
我々は例えば、ThunkAction を通常の action のラッパーとして定義することができる。
ある action が dispatch されたときの、前後の store の変化をロギングするには、次のような ThunkAction が使える。
```
const logAndAdd = amount => {
  return (dispatch, getState) => {
    const stateBefore = getState()
    console.log(`Counter before: ${stateBefore.counter}`)
    dispatch(incrementByAmount(amount))
    const stateAfter = getState()
    console.log(`Counter after: ${stateAfter.counter}`)
  }
}

store.dispatch(logAndAdd(5))
```
これは正確には、thunk action creator の例である。thunk action creator は、任意の引数を取り、tunk action を返す関数である。例では、`incrementByAmount(amount)` によって生成される action の dispatch 前後の state の内容をロギングしている。

RTK には `createAsyncThunk` という関数が用意されている。`createAsyncThunk` は生成される action type の接頭辞と、Promise を返す payload callback を引数に取る。
`createAsyncThunk` で生成される action には、pending,fulfilled,rejected の３種類があり、それぞれ action の実行状況を示している。
createSlice の extraReduceers ではこれらの action それぞれについて reducer を設定できる。
`createAsyncThunk` の返り値は ThunkAction creator である。ThunkAction creator をキックするタイミングとしては、例えばページロード時のデータフェッチが考えられる。その場合、React の `useEffect` hook を使うと便利である。ThunkAction を dispatch した場合は Promise が返る。データ更新時などは await でこの解決を待つことができる。

`createAsyncThunk` の payload creator は、２つの引数を取ることができる。１つは、ユーザが thunk action creator を呼び出す際に指定できる引数の辞書である。もう１つは、通常の thunk action を定義したときと同様に、dispatch や getState を使用するために、thunkAPI によって渡される辞書である。

## Selector の罠とReselect
すべての useSelector は任意の action が dispatch されたときに再実行され、その結果が前回から変わった場合にのみ、関連するコンポーネントが再描画される。
しかしながら、例えば useSelector が Array.filter の結果を返す場合、結果によらずコンポーネントが再描画されてしまう。これは、Array.filter が常に新しい参照を返すためである。

useSelector の性質を利用しつつ、再描画を最低限に抑えるには、前回の結果をどこかに保存しておき、新しい結果が前回の結果と変わっていなければ、前回の結果（の参照）を返すようにすればよい。これは Memoization と呼ばれる。

Memoization を実現した Selector の実装として、Reselect ライブラリが使用できる。`createSelector` は memoized な selector を生成する。
`createSelector` の生成する selector は、その入力が変化したときのみ実行される。
生成された selector を呼び出したとき、`createSelector` はすべての引数を各 selector に渡す。

ちなみに、`createSelector` に与える selector の引数は、`state: S`, `props: P`, `...args: any[]` だから、追加の引数を与えたい場合は、`props` に入れるか、`...args` に入る。

## Normalized State
我々は頻繁に、state の中からあるIDに紐づく要素を取り出したくなる。この操作は `useSelector` と `Array.find` で実現できるが、実のところ `Array.find` で要素を絞り込むのは好ましくない。というのも、`Array.find` は配列のすべての要素を走査するからである。
高速に要素を検索できるデータ構造として、ハッシュテーブルや辞書が有名である。state が normalized であるとは、state 内の要素がそれをを一意に識別可能なIDを持っているような場合のことを言う。その場合、そのIDを用いてハッシュテーブルを構築できるので、単一の要素を取り出す操作が `Array.find` よりも早くなる。
`createEntityAdapter` は slice のデータを `{ ids: [], entities: []}` の形状を持つ state として管理し、データの normalization と state 上のデータの追加、更新、削除の操作を提供する。
`createEntityAdapter` の返り値は、データの追加、更新、削除を提供する reducer のセットである。
adapter は `getSelectors` も持ち、root state から slice を切り出す selector を引数に与えると、`selectAll` や `selectById` といった selector を自動生成してくれる。

React.memo は props が変わったときだけレンダリングを許可する。
