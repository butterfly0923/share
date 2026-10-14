# Piano at 5 a.m.

Created time: 2026年6月30日 17:16
Last edited time: 2026年6月30日 17:59

好的，以下是汉化笔记：

---

# 《Piano at 5 a.m.》解包与汉化笔记

## 1. 游戏解包流程

游戏基于 Electron 构建，资源打包为 `app.asar` 格式。

```bash
# 解包
npx asar extract resources/app.asar app_extracted

# 打包
npx asar pack app_extracted resources/app.asar
```

解包后目录结构：

- `app_extracted/app/resources/data/` — 游戏数据（CSV 文件）
    - `event/` — 事件文本
    - `item/` — 道具数据
    - `message/` — 系统消息
    - `tutorial/` — 教程文本
    - `gallery/` — 画廊记录
    - `endroll/` — 制作人员名单
- `app_extracted/app/resources/movie/` — 视频资源
- `app_extracted/app/resources/sound/` — 音频资源

---

## 2. 汉化过程

### (a) 文本提取

日文文本从 9 个 CSV 文件中提取，去重后生成：

**`japanese_texts_to_translate.txt`**

- 858 条主文本 + 7 条制作人员名单
- 格式：每行一条日文，UTF-8 编码，CRLF 换行

提取规则：

- 排除纯代码、URL、减号、纯数字
- 保留 HTML 标签（如 `<br>`）
- 保留变量名（如 `playBgm-quest00-2`）

### (b) 翻译替换

翻译文件格式：

```
原文
-> 译文
```

三段式翻译文件：

- `translation_main_en_1.txt`（1-300）
- `translation_main_en_2.txt`（301-600）
- `translation_main_en_3.txt`（601-858）
- `translation_endroll_en.txt`（制作人员名单）

合并为 `translation_main_en.txt` 后，使用脚本替换：

```bash
python3 apply_translations.py \
  --base-dir app_extracted_en \
  --main-translation translation_main_en.txt \
  --endroll-translation translation_endroll_en.txt \
  --lang en
```

---

## 3. 技术注意事项

### (a) 繁体中文版：字体兼容性

游戏字体不支持某些繁体汉字，需要替换：

| 原字 | 替换为 | 说明 |
| --- | --- | --- |
| 啟 | 啓 | 日文旧字体 |
| 噹 | 啷 | 日文无此字 |
| 嗨 | 嘿 | 日文无此字 |
| 够 | 足 | 日文无此字 |

替换脚本会自动处理这些转换。

### (b) 英文版：HTML Entity 转义

**关键问题**：游戏引擎的 CSV 解析器不支持标准 CSV 引号转义。遇到半角逗号会直接截断字段。

**解决方案**：使用 HTML 实体替换特殊字符

| 字符 | HTML 实体 | 说明 |
| --- | --- | --- |
| `,` | `&#44;` | 半角逗号（最关键） |
| `"` | `&#34;` | 双引号 |
| `'` | `&#39;` | 单引号 |
| `&` | `&#38;` | 与号（先转义，避免连锁问题） |
| `<` | `&#60;` | 小于号（保留 `<br>` 等标签） |
| `>` | `&#62;` | 大于号（保留 `<br>` 等标签） |

**转义顺序**：`&` → `,` → `"` → `'` → `<` → `>`

**HTML 标签保护**：`<br>`、`<red>`、`<blue>`、`<gray>`、`<n>` 等标签在转义前被临时替换为占位符，转义后再恢复。

### (c) 其他技术细节

1. **CSV 写入模式**：使用 `QUOTE_NONE`，避免生成双引号
    
    ```python
    writer = csv.writer(f, quoting=csv.QUOTE_NONE, escapechar='\\')
    ```
    
2. **编码**：全程 UTF-8，严禁 GBK/Shift-JIS
3. **存档位置**：游戏使用 `localStorage`
    - `mist-app-save` — 游戏进度
    - `mist-system-save` — 系统设置
4. **结局系统**：3 个主要结局
    - 结局 1：无道具通关
    - 结局 2：持有绘本通关
    - 结局 3：持有绘本 + 借书证通关（需先看过结局 2）
5. **Game Over 条件**：四属性任一达到上限
    - 眠気 / Sleepiness / SLEEP
    - 渇き / Thirst / THRST
    - 狂気 / Madness / MADNS
    - 充電 / Battery / BATTR
6. **UI 对齐问题**：英文版属性名称长度不一，点阵难以对齐。尝试过等长缩写（SLEEP/THRST/MADNS/BATTR），但因字体非等宽，效果仍不完美。最终采用此方案作为折中。

---

## 4. 文件备份

```
app_asar_en/          # 英文版备份
  └── app.asar

app_asar_tc/          # 繁中版备份（如有）
  └── app.asar

resources/            # 游戏运行目录
  └── app.asar        # 当前使用的版本
```

---

## 5. 工具链

- **解包/打包**：Node.js `asar`
- **CSV 处理**：Python `csv` 模块
- **翻译管理**：三段式分块翻译，最终合并

---

*祝汉化顺利，雾中见光！* 🎹🌫️

附游戏文本文件与脚本：

[apply_translations.py](apply_translations.py)

[japanese_endroll_to_translate.txt](japanese_endroll_to_translate.txt)

[japanese_texts_to_translate.txt](japanese_texts_to_translate.txt)

[translation_endroll_tc.txt](translation_endroll_tc.txt)

[translation_main_tc.txt](translation_main_tc.txt)

[translation_endroll_en.txt](translation_endroll_en.txt)

[translation_main_en.txt](translation_main_en.txt)

繁中翻译：

[app.asar](app.asar)

英文翻译：

[app.asar](app%201.asar)