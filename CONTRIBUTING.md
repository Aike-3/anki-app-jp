# 貢献ガイド

このプロジェクトへの貢献をありがとうございます！ 🙏

## 貢献できる内容

- 📚 新しい学習カードの追加
- 🐛 バグ報告・修正
- ✨ 新機能の提案・実装
- 📖 ドキュメント改善
- 🎨 UIの改善

## 始める前に

1. このリポジトリをフォークしてください
2. あなたのフォークをローカルにクローンしてください：
   ```bash
   git clone https://github.com/YOUR-USERNAME/anki-app-jp.git
   cd anki-app-jp
   ```

3. フィーチャーブランチを作成してください：
   ```bash
   git checkout -b feature/your-feature-name
   ```

## 変更方法

### 学習カード（cards.js）を追加する場合

1. `cards.js` の該当する教科セクションを開く
2. 新しいカードオブジェクトを追加：
   ```javascript
   { 
     q: "質問テキスト",  // 問題
     a: "答えテキスト"   // 解答
   }
   ```

### UIコンポーネントを改善する場合

1. `index.html` の該当するセクションを修正
2. `manifest.json` が必要に応じて更新されているか確認
3. 複数ブラウザで動作確認

### ドキュメント改善

- このファイル（CONTRIBUTING.md）を編集
- README.md に情報を追加
- typoや明確性の改善は大歓迎です

## 変更をコミットする

意味のあるコミットメッセージを書いてください：

```bash
git add .
git commit -m "docs: add CONTRIBUTING guide"
```

**コミットメッセージのタイプ：**
- `feat:` 新機能
- `fix:` バグ修正
- `docs:` ドキュメント
- `style:` コード整形
- `test:` テスト追加

## プルリクエストを出す

1. 変更をあなたのフォークにプッシュ：
   ```bash
   git push origin feature/your-feature-name
   ```

2. GitHub上でプルリクエストを作成
3. 変更の説明を詳しく記入
4. レビューを待つ

## コードスタイル

- JavaScript：Vanilla JS（フレームワークなし）
- HTML：セマンティックHTML5
- CSS：Flexbox/Grid推奨
- 日本語コメント、英語は使用可

## 質問がある場合

Issue を作成して、気軽に質問してください！

---

皆さんの貢献をお待ちしています。一緒により良いアプリを作りましょう！ 🚀
