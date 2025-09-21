# 仮想DOM

## DOMとはなにか

DOM(Document Object Model)は、**JavaScriptからHTMLドキュメントを操作するためのAPI**です。

以下のコードは、DOMを使ってJavaScriptからHTMLドキュメントの内容を書き換える例です。

```html
<h1 id="title">Insert Title Here</h1>
```

```js
const title = document.getElementById('title');
title.innerHTML = 'Hello, World!';
```

### DOMツリー

Webブラウザは、HTMLドキュメントの各要素をオブジェクトとして扱い、そのオブジェクトをツリー状にして管理しています。

```mermaid
graph TD;
  document --> html[< html >]
  html --> head[< head >]
  html --> body[< body >]
  head --> title[< title >]
  title --> text1[Text]
  body --> h1[< h1 >]
  h1 --> text2[Text]
  body --> p[< p >]
  p --> text3[Text]
```

このツリーを**DOMツリー**と呼びます。また各要素/オブジェクトは**Node**と呼ばれます。

## DOM, Node, Element

DOM, Node, Elementの３つは次の継承関係にあります。

```mermaid
graph RL;
  Element --> Node
  Node --> DOM
```

### Node

DOMツリーの管理するオブジェクト１つ１つがNodeです。Nodeには`firstChild`や`parentNode`といったプロパティや、`appendChild`などのメソッドが定義されています。さまざまなDOM APIオブジェクトは、Nodeを継承しています。

#### Nodeを継承するオブジェクトの例

- Document
- Element
- Attr
- CharacterData

### Element

ElementはDocumentにあるすべてのオブジェクトが継承する、もっとも一般的な基底クラスです。例えばHTML要素を表すオブジェクトはHTMLElementインタフェース, SVG要素はSVGElementインタフェースとして、Elementを継承しています。
ElementはNodeを継承する他、`classList`や`innerHTML`などのプロパティ、`getElementById`や`setAttribute`などのメソッドを提供します。

```mermaid
graph RL;
  HTMLDivElement --> HTMLElement
  HTMLElement --> Element
```

### 継承関係のイメージ

```mermaid
graph TD;
  DOM --> Node
  Node --> Document
  Node --> Element
  Node --> Attr
  Element --> HTMLElement
  HTMLElement --> HTMLDivElement
  HTMLElement --> HTMLInputElement
```

## レンダリングと仮想DOM

WebブラウザがDOMツリーを持っているのは、HTMLドキュメントをレンダリングするためです。リアルDOMを操作すると、その都度、以下のような処理が発生します。

1. DOMツリーを再構築する
2. DOMツリーとCSSOMツリーを組み合わせて、レンダリングツリーを構築する
3. レンダリングツリーでレイアウトを行い、各Nodeの位置やスタイルを計算する
4. レイアウト結果をもとに描画する

```mermaid
flowchart TD;
  DOM[\DOM/] --> DOMTree
  HTMLDoc{{HTMLDoc}} --> HTMLParser --> DOMTree[/DOMTree/]
  StyleSheets{{StyleSheets}} --> CSSParser --> StyleRules[/StyleRules/]
  DOMTree & StyleRules --> Attachment --> RenderTree[/RenderTree/] --> Painting --> Display>Display]
  RenderTree <--> Layout
```

上図のレンダリングフローを見てわかるとおり、**レンダリングはブラウザにとってコストの高い処理**です。レンダリングコストを減らすもっとも効果的な方法は、無駄なレンダリングをなくすことです。

そこで考えられたのが、**仮想DOM**です。

仮想DOMは、ブラウザがもっていたDOMツリーを、**JavaScriptのオブジェクト(仮想DOMツリー)**として表現します。そして、仮想DOMツリーを用いて差分検知を行い、必要最低限の差分のみをリアルDOMに反映します。このため、無駄なレンダリングを減らすことができ、パフォーマンスが向上すると考えられています。

```mermaid
graph TD;
  classDef render fill:royalblue
  subgraph realdom[リアルDOM]
  101(( )) --- 102(( ))
  101 --- 103(( ))
  102 --- 104(( ))
  102 --- 105(( ))
  104 --- 106(( ))
  104 --- 107(( ))
  103 --- 108(( ))
  103 --- 109(( ))
  108 --- 1010(( ))
  108 --- 1011(( ))
  class 104,106,107,103,108,109,1010,1011 render;
  end
  subgraph vdom[仮想DOM]
  classDef diff fill:crimson;
  1(( )) --- 2(( ))
  1 --- 3(( ))
  2 --- 4(( ))
  2 --- 5(( ))
  4 --- 6(( ))
  4 --- 7(( ))
  3 --- 8(( ))
  3 --- 9(( ))
  8 --- 10(( ))
  8 --- 11(( ))
  class 3,4 diff;
  end
```

注意としては、仮想DOMという新しいAPIがあるわけではないということです。JavaScriptフレームワーク内で仮想DOMが実装されていますが、最終的にはリアルDOMを操作します。

## 仮想DOMはどのように実装されているか

仮想DOMが実装されているフレームワークは、ざっくり次のように動作します。

1. 仮想DOMツリーを変更前後の２本用意する
2. 何らかのアクションでstateが書き換わる
3. 仮想DOMを再構築する
4. 変更前後の仮想DOMツリーを比較して差分検知する
5. 差分があった箇所のコンテキストだけリアルDOMに反映する

以下のHTMLドキュメントとJavaScriptを例に、仮想DOMがどのように変化するかを説明します。

```html
<div id="app">
  <h1 class="title">Hello, World!</h1>
</div>

<script>
const app = document.getElementById('app');
const p = document.createElement('p');
p.innerHTML = 'Understanding Virtual DOM';
app.appendChild(p);
</script>
```

### 1. 仮想ツリーを変更前後の２本用意する

先程のHTMLドキュメントを仮想DOMで表現すると、次のようなオブジェクトになります。

```json
{
  "nodeName": "div",
  "attributes": { "id": "app" },
  "children": [
    {
      "nodeName": "h1",
      "attributes": { "class": "title" },
      "children": ["Hello, World!"]
    }
  ]
}
```

これを２本用意しておきます。

### 2. 何らかのアクションでstateが書き換わる

この例ではstateの変わりに、単純にDOM操作によってp要素が追加されます。

### 3. 仮想DOMを再構築する

スクリプトが実行されると、以下のようなHTMLドキュメントに更新されるはずです。(仮想DOMフレームワークはまだリアルDOMに反映しません。)

```html
<div id="app">
  <h1 class="title">Hello, World!</h1>
  <p>Understanding Virtual DOM</p>
</div>
```

この仮想DOMは次のとおりです。

```json
{
  "nodeName": "div",
  "attributes": { "id": "app" },
  "children": [
    {
      "nodeName": "h1",
      "attributes": { "class": "title" },
      "children": ["Hello, World!"]
    },
    {
      "nodeName": "p",
      "attributes": {},
      "children": ["Understanding Virtual DOM"]
    }
  ]
}
```

### 4. 変更前後の仮想DOMツリーを比較して差分検知する

1と3で得られた仮想DOMツリーを比較します。

```diff
 {
   "nodeName": "div",
   "attributes": { "id": "app" },
   "children": [
     {
       "nodeName": "h1",
       "attributes": { "class": "title" },
       "children": ["Hello, World!"]
-    }
+    },
+    {
+      "nodeName": "p",
+      "attributes": {},
+      "children": ["Understanding Virtual DOM"]
+    }
   ]
 }
```

比較すると、div要素のchildrenに新しくp要素のオブジェクトが追加されることがわかります。

### 5. 差分があった箇所のコンテキストだけリアルDOMに反映する

差分があった箇所(p要素)のみをリアルDOMに反映します。このように差分のみを反映することで、変更を最小限に抑えることができます。

## リアルDOM vs. 仮想DOM

仮想DOMのメリットを理解にするために、ミニマムなWebアプリケーションを例に、従来のリアルDOM操作による開発と、仮想DOMフレームワークを使った開発を比較してみましょう。

ここでは「ボタンを押すと数字が増える」というWebアプリケーションを作成します。

### 従来のリアルDOM操作による開発

```html
<div id="app">
  <p id="counter">0</p>
  <button type="button" id="increment">+1</button>
</div>
```

```js
const state = { count: 0 };
const btn = document.getElementById('increment');
btn.addEventListener('click', () => {
  const counter = document.getElementById('counter');
  counter.innerHTML = ++state.count;
})
```

ここまで小さなアプリケーションであれば、バニラJSでも問題がなく、むしろ仮想DOMを使うより高速に動作します。

しかし、デメリットもいくつか存在します。

- UIとロジックを分離できない
  - UI: `button#increment`をクリックすると`p#counter`が書き換わる
  - ロジック: カウントをインクリメントする
- 最終的なViewの状態が想像しづらい
- 状態(state)の管理が難しい
  - アプリケーション全体からアクセスするために、変数のスコープを広げる必要がある
  - スコープが広いと管理が煩雑になりバグの温床になりやすい
- UIとロジックをつなぐControllerが肥大化しがち
  - `addEventListener`が増えがち
- 規模が大きくなると「考えること」が増える

## 仮想DOMフレームワークを使った開発

Vue.jsを使う場合、以下のような実装になります。

```html
<div id="app">
  <p id="counter">{{ counter }}</p>
  <button
    type="button"
    id="increment"
    @click="increment"
  >+1</button>
</div>
```

```js
new Vue({
  el: '#app',
  data() {
    return {
      count: 0
    };
  },
  methods: {
    increment() {
      this.count++;
    }
  }
});
```

若干コード量は増えましたが、次のようなメリットがあります。

- UIとロジックを分離できる
  - 「HTMLのどの要素を取得し、書き換えるか」をJavaScript側で把握しなくて良い
- 最終的なViewの状態が想像しやすい
- 状態を一元管理できる
- DOMの書き換えが最小になる
- スコープが狭くなることで「考えること」が減る

このサンプルコードでは、ボタンをクリックしたときに`increment()`が呼ばれ、`count`がインクリメントされます。`count`の更新で仮想DOMの再構築が走り、変更前後の差分が検知されます。そして、差分だけがリアルDOMに反映されます。

## 仮想DOMフレームワークの開発

実際に仮想DOMフレームワークを一から実装してみることで、より理解を深めて行きましょう。このフレームワークは、以下の３つのパートから成り立ちます。

- View: 仮想DOMツリーに関する処理
- Action: FluxアーキテクチャのAction
- Controller: ViewとActionをつなぐ処理

### View

仮想DOMの肝となるViewから開発します。

- 仮想DOMツリーを作成する
- 仮想DOMからリアルDOMに反映する
- 仮想DOMツリーの差分検知

#### 仮想DOMツリーを作成する

仮想DOMツリーを作成する`h()`メソッドを実装します。

```ts
type NodeType = VNode | string | number
type AttributeType = string | EventListener
type Attributes = {
  [attr: string]: AttributeType
}

export type VNode = {
  nodeName: keyof ElementTagNameMap
  attributes: Attributes
  children: NodeType[]
}

export function h( nodeName: VNode['nodeName'],
  attributes: VNode['attributes'],
  ...children: VNode['children']
): VNode {
  return {
    nodeName,
    attributes,
    children
  }
}
```

> **Tips. なぜ`h()`なのか**
>
> ちなみに`h()`の理由は、JSXをトランスパイルするときに、慣習的に`createElement`のエイリアスに`h`を使うためです。
>
> ```jsx
> const view = (
>   <div>
>     <h1>Virtual DOM</h1>
>     <p>Understanding Virtual DOM</p>
>   </div>
> );
> ```
>
> 上記のJSXをトランスパイルして得られるコードは、以下のようになります。
>
> ```jsx
> var h = React.createElement;
> var view = 
>   h(
>     'div',
>     null,
>     h('h1', null, 'Virtual DOM'),
>     h('p', null, 'Understainding Virtual DOM')
>   );
> ```
>

ここで実装した`h()`にNode名(タグ名)、属性、子Nodeを渡すと、仮想DOMツリーが出来上がります。

```ts
const view = (state, actions) =>
  h(
    "div",
    { id: "app" },
    h("p", { id: "counter" }, children: [ state.count ]),
    h("button", {
      type: "button",
      id: "increment",
      onclick: () => { actions.increment(); }},
      children: [ "+1" ]
    )
  );
```

上記の処理を実行すると、以下のような仮想DOMツリーが出来上がります。

```json
{
  "nodeName": "div",
  "attributes": { "id": "app" },
  "children": [
    {
      "nodeName": "p",
      "attributes": { "id": "counter" },
      "children": [ 0 ]
    },
    {
      "nodeName": "button",
      "attributes" : { "id": "increment", "type": "button", "onclick": Functoion },
      "children": [ "+1" ]
    }
  ]
}
```

#### 仮想DOMからリアルDOMに反映する

先程作成した仮想DOMツリーをリアルDOMに反映するメソッドを実装します。

```ts
const isVNode = (node: NodeType): node is VNode => {
  return typeof node !== 'string' && typeof node !== 'number'
}

export function createElement(node: NodeType): HTMLElement | Text {
  if (!isVNode(node)) {
    return document.createTextNode(node.toString())
  }

  const el = document.createElement(node.nodeName)
  setAttributes(el, node.attributes)
  node.children.forEach((child) => el.appendChild(createElement(child)))

  return el
}

const setAttributes = (target: HTMLElement, attributes: Attributes): void => {
  for (const attr in attributes) {
    if (!isEventAttr(attr)) {
      const eventName = attr.slice(2)
      target.addEventListener(eventName, attributes[attr] as EventListener)
    } else {
      target.setAttribute(attr, attributes[attr] as string)
    }
  }
}

const isEventAttr = (attribute: string): boolean => {
  return /^on/.test(attribute)
}
```

ここで実装した`createElement()`に、先程作成した仮想DOMツリーを渡すことで、リアルDOMを操作し、要素を作成します。そして、作成した要素をメイン要素(`div#app`)に`Node.appendChild`を使って追加することで、ブラウザ上に表示されます。

#### 仮想DOMツリーの差分検知

仮想DOMを使ったフレームワークの中で肝と言ってよいのが、この差分検知機構です。変更前後の仮想DOMツリーを比較し、差分だけをリアルDOMに反映します。

今回はシンプルに実装します。

|差分のタイプ|説明|
|:--:|:--|
|Type|NodeTypeが異なる|
|Text|TextNodeが異なる|
|Node|要素名が異なる|
|Value|input要素のvalue属性が異なる|
|Attr|属性が異なる|

```ts
enum ChangedType {
  None,
  Type,
  Text,
  Node,
  Value,
  Attr
}

const hasChanged = (a: NodeType, b: NodeType): ChangedType => {
  if (typeof a !== typeof b) {
    return ChangedType.Type
  }

  if (!isVNode(a) && a !== b) {
    return ChangedType.Text
  }

  if (isVNode(a) && isVNode(b)) {
    if (a.nodeName !== b.nodeName) {
      return ChangedType.Node
    }

    if (a.attrbutes.value !== b.attributes.value) {
      return ChangedType.Value
    }

    if (JSON.stringify(a.attributes) !== JSON.stringify(b.attributes)) {
      return ChangedType.Attr
    }
  }

  return ChangedType.None
}
```

次に、差分があった箇所にリアルDOMを反映する処理です。

```ts
export function updateElement(parent: HTMLElement, oldNode: NodeType, newNode: NodeType, index = 0): void {

}
```
