# CSS
[styled components](https://www.styled-components.com/) を使用する

下記のルールでスタイリングする
## 子コンポーネントのスタイル拡張
* 汎用的な子コンポーネントにはデフォルトのCSSのみ記載する
* 親コンポーネントでデフォルトのCSSを変更する場合は下記の記法でスタイルの拡張を行う
```
import { Child as BaseChild } from "../Child"
// Child で export default しているコンポーネントの場合は import BaseChild from "../Child" とする

const Parent = () => {
  <Child />
}

const Child = styled(BaseChild)`
  // ここに拡張するスタイルを記載する
`
```
## 各プロパティのルール
### font-size
* rem を使用する
* 16px で表示する場合は `1.6rem` となる（ルートの font-size が 62.5% のため）
### 数値
* `width, height, padding, margin` は基本的に 4 の倍数とする
### margin
* marginは基本的に親側で設定するため汎用コンポーネントにはmarginを設定しない