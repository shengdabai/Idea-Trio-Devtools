# Idea Trio Devtools

Three local tools for tracking AI coding configuration, making visual cards, and checking skill files.

| Tool | What it does | Documentation |
| --- | --- | --- |
| **promptdiff** | Capture and compare snapshots of selected Claude Code and Codex configuration files. | [Guide](02-产品1-promptdiff/README.md) · [Spec](02-产品1-promptdiff/SPEC.md) |
| **CardStack** | Turn a title and bullet points into a card, preview it, and export a PNG in your browser. | [Guide](03-产品2-cardstack/README.md) · [Spec](03-产品2-cardstack/SPEC.md) |
| **SkillLint** | Score supported Markdown files with explainable rules and generate a standalone HTML report. | [Guide](04-产品3-skill-lint/README.md) · [Spec](04-产品3-skill-lint/SPEC.md) |

## Try from the repository root

Use Node.js 18 or newer for the CLI and check commands. No dependency installation or API key is needed. The CardStack preview command uses Python 3.

### promptdiff

```bash
node 02-产品1-promptdiff/bin/promptdiff.js --help
```

To try a snapshot without reading your actual configuration, run these commands in a POSIX shell. The example creates its own temporary home and stores its snapshot there.

```bash
demo=$(mktemp -d)
mkdir -p "$demo/.claude"
printf '# Example configuration\n' > "$demo/.claude/CLAUDE.md"
HOME="$demo" node 02-产品1-promptdiff/bin/promptdiff.js snapshot --label example
HOME="$demo" node 02-产品1-promptdiff/bin/promptdiff.js list
```

Without the temporary `HOME`, the tool reads supported files under your real `~/.claude` and `~/.codex`. It stores snapshots and, by default, its HTML report under `~/.promptdiff`. Filename exclusions and pattern-based redaction are not guarantees. Review snapshots and reports before sharing. `restore` writes files into the configuration directories, so use `--dry-run` first. `diff` exits with status 1 when it finds changes.

### CardStack

```bash
python3 -m http.server --bind 127.0.0.1 --directory 03-产品2-cardstack 8080
```

Open `http://127.0.0.1:8080/`. The [page](03-产品2-cardstack/index.html), fonts and PNG export library are included in the repo. Serving the files over loopback avoids browser restrictions that can affect font loading or export when opening the HTML file directly. Edits can persist in browser storage for that origin. The app does not upload the text, and the PNG is downloaded to your device.

### SkillLint

```bash
node 04-产品3-skill-lint/bin/skill-lint.js scan 04-产品3-skill-lint/fixtures/good
node 04-产品3-skill-lint/bin/skill-lint.js report 04-产品3-skill-lint/fixtures/good --no-open
```

This scans the bundled sample and writes `skill-lint-report.html` in the current directory. Without `--no-open`, generating a report also tries to open it. Use the score to review specific issues, not as proof that a skill will work well with a model. Only scan directories you intend to inspect.

## Checks

```bash
node 02-产品1-promptdiff/test/e2e.test.js
node 03-产品2-cardstack/verify.js
node 04-产品3-skill-lint/test/self-test.js
```

The promptdiff test creates synthetic files to check the exclusion and redaction rules. The CardStack checks cover logic outside the browser, not actual PNG rendering. To verify rendering, preview a card in a browser and compare the downloaded PNG with the preview.

## 中文说明

- **promptdiff** 给选定的 Claude Code / Codex 配置做快照、对比和时间线。先用上面的临时目录试跑。真实配置会写入本机快照，遮盖规则不能保证抹去所有敏感信息。
- **CardStack** 在本地浏览器输入标题和要点、预览卡片并导出 PNG。推荐用上面的回环地址，避免直接打开页面时字体或导出受限。
- **SkillLint** 用可解释的规则检查 `SKILL.md`、`CLAUDE.md` 等 Markdown 文件。先扫描仓内样例，评分不能代替真实模型验证。

## License

- Code: MIT, see [LICENSE](LICENSE).
- Bundled fonts (Inter, Noto Sans SC, Noto Serif SC): SIL Open Font License 1.1, see [OFL.txt](03-产品2-cardstack/fonts/OFL.txt).
- [html-to-image.js](03-产品2-cardstack/vendor/html-to-image.js): MIT, from [bubkoo/html-to-image](https://github.com/bubkoo/html-to-image).
