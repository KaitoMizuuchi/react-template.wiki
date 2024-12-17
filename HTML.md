# HTML コーディングガイドライン

## **1. 書式**

- **Prettier**を使用。
  - 拡張機能 ID: `esbenp.prettier-vscode`
- **インデント**: 半角スペース2個。
- **記述スタイル**:
  - タグ、属性は小文字で記述。
  - 属性値はダブルクォーテーション（`"`）で囲む。

---

## **2. 構造**

### **セマンティックなタグ構造**
- **`body`直下の基本構造**:
  - `header`、`main`、`aside`、`footer`。
- **`article`要素**:
  - 内部に`section`要素を配置。
- **`section`要素**:
  - 必ず`hx`要素を含む。
- **パンくずリスト**:
  - `nav`要素内に配置し、`ol`で作成。

```html
<body>
  <header></header>
  <main>
    <article>
      <section>
        <h1>見出し</h1>
      </section>
    </article>
  </main>
  <footer></footer>
</body>
```

### **ID・クラス属性の記述順序**
- 必須属性の後に`id`、`class`の順で記述。
- 基本的に`class`のみ使用。
  - `id`はページ内リンクやSVGの設定等、一部の要素でのみ使用。

```html
<a href="~~~" class="link" title="~~~" target="~~~">~~~</a>
<img src="~~~" alt="~~~" id="page-link" class="img" width="x" height="x">
```

---

## **3. 命名規則**

### **基本ルール**
- **ケバブケース**で記述。
  - 例: `sample-name`
- 省略せず、意味がわかるように記述。

### **規定名一覧**
| 要素         | クラス名          |
|--------------|-------------------|
| `header`     | `header`          |
| `footer`     | `footer`          |
| 見出し (`hx`) | `title`           |
| 段落 (`p`)    | `text`            |
| リンク (`a`)  | `link`            |
| リスト (`ol`, `ul`) | `list`      |
| 項目 (`li`)  | `item`            |
| ボタン（`button`）  | `button`            |
| form（`input text`）  | `field-input`            |

### **省略語**
| 原語                 | 省略名   |
|----------------------|----------|
| `personal-computer`  | `pc`     |
| `tablet`             | `tb`     |
| `smart-phone`        | `sp`     |

---

## **4. 使用しない要素・属性**

### **不要な要素**
- **書体タグ**（CSSで設定するため不要）:
  - `<b>` `<i>` `<u>` `<s>` `<small>` `<sub>` `<mark>`など。

### **`title`属性**
- パソコンのホバーでのみ動作し、スクリーンリーダーでの動作が不安定なため、基本的に使用しない。

---

## **5. リンク**

### **記述ルール**
- **内部リンク**: 相対パスで記述。
- **外部リンク**: 絶対パスで記述。
  - セキュリティ対策として、`target="_blank"`と`rel="noopener noreferrer"`を必ず記述。

```html
<a href="https://sample.com" target="_blank" rel="noopener noreferrer">more</a>
```

---

## **6. 画像**

### **記述ルール**
- **パス**: 相対パスで記述。
- **ファーストビュー外の画像**:
  - `loading="lazy"`を追加。
  - レイアウトシフト対策として`width`と`height`を指定。

```html
<img src="assets/images/~~~.png" alt="" class="~~~" width="" height="" loading="lazy">
```

### **`alt`属性の設定基準**
| 用途          | 記述例                        |
|---------------|-------------------------------|
| 会社ロゴ       | 画像内文字                   |
| 表・グラフ     | データ概要                   |
| 装飾用         | 空白（`alt=""`）             |

```html
<img src="logo.png" alt="会社ロゴ" class="logo">
<img src="graph.png" alt="データ1。データ2。その他">
```

---

## **7. セマンティック要素の活用**

### **`figure`と`figcaption`**
- 画像にタイトルや備考が必要な場合に使用。

```html
<figure>
  <img src="sample.png" alt="データ概要">
  <figcaption>2024年4月集計</figcaption>
</figure>
```

### **`picture`と`source`**
- 画面幅に応じて画像を切り替える場合に使用。

```html
<picture>
  <source media="(max-width: 767px)" srcset="small.png">
  <source media="(min-width: 1025px)" srcset="large.png">
  <img src="default.png" alt="">
</picture>
```

---

## **8. 改行**

### **ルール**
- `<br>`使用時は全体のインデントを下げて記述。

```html
<p>
  あいうえお<br>
  かきくけこ<br>
  さしすせそ
</p>
```

---

## **9. 大まかなレイアウトのクラス**

```html
<div class="wrapper"> <!-- 全体を囲む親要素 -->
  <div class="container"> <!-- コンテンツを囲む要素 -->
      <div class="header"></div> <!-- コンテンツのヘッド要素 -->
      <div class="content">
          <div class="inner"></div> <!-- コンテンツの詳細内容 -->
      </div> <!-- コンテンツの内容 -->
  </div>
</div>
```

---

## **10. 追加推奨項目**

### **アクセシビリティ（a11y）**
- フォーム要素には`label`を必ず関連付ける。
  ```html
  <label for="username">ユーザー名</label>
  <input type="text" id="username" name="username">
  ```
- ARIA属性を必要に応じて使用。
  ```html
  <button aria-label="閉じる">×</button>
  ```

### **SEO対策**
- 見出しタグ（`h1`～`h6`）を正しく階層化する。
- メタタグを適切に設定。

### **パフォーマンス最適化**
- 可能な限り軽量なHTMLを心がける。
- 必要な場合のみスクリプトやCSSをインライン化。

---

