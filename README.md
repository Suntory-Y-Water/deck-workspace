# deck-workspace

WSL開発コンテナでdeckを使用してMarkdownからGoogle Slidesを作成するプロジェクト

## 使用方法

```bash
# 新しいプレゼンテーション作成
deck new presentation.md --title "プレゼンタイトル"

# スライド適用
deck apply presentation.md

# ブラウザで開く
deck open presentation.md
```

- 環境: WSL + Docker + VS Code Dev Containers
- スライド保存場所: `slides/` ディレクトリ
- SlideのURL(だれでも閲覧できます)
  - https://docs.google.com/presentation/d/1ySKQOb4Ovfq5HSWYp5fEI5w3Tm3OtGEAHF_nDUY5EfQ/edit?usp=sharing