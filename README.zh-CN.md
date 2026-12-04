# SF6 Fighter Karte（选手病历卡）

[日本語](README.md) | [English](README.en.md) | **中文**

记录《街头霸王6》「近 100 场平均对战倾向」，并用规则诊断选手习惯的 Web 应用（Flask / SQLite）。

## 亮点

- **输入校验**：正则和白名单之外，还检查斗气槽 7 项的合计是否约为 100%（关联校验）
- **类的划分**：View（`app.py`）、数据（`Fighter`）、SQL（`FighterDAO`）、校验（`FighterValidator`）、诊断（`Diagnosis`）分开
- SQL 只用占位符，删除只接受 POST，登记后重定向

## 启动

```bash
pip install flask
python3 init_db.py   # 仅第一次
python3 app.py       # http://localhost:5005
```

Windows 上把 `python3` 换成 `py`。
