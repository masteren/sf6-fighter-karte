# SF6 ファイターカルテ

**日本語** | [English](README.en.md) | [中文](README.zh-CN.md)

ストリートファイター6 の「過去100戦平均のバトルの傾向」を記録し、ルールベースで選手のクセを診断する Web アプリ（Flask / SQLite）。

## 工夫した点

- **入力値チェック**：正規表現・ホワイトリストに加え、ドライブゲージ 7 項目の合計が約 100% になるかを確かめる相関チェック
- **クラス分け**：View（`app.py`）・データ（`Fighter`）・SQL（`FighterDAO`）・検証（`FighterValidator`）・診断（`Diagnosis`）を分離
- SQL はプレースホルダのみ、削除は POST のみ、登録後はリダイレクト

## 起動

```bash
pip install flask
python3 init_db.py   # 初回のみ
python3 app.py       # http://localhost:5005
```

Windows では `python3` の代わりに `py` を使う。
