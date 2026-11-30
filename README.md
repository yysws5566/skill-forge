# skill-forge · 万物录制工厂

> 把任何重复的浏览器操作（后台取数→贴在线表格、链接到链接、按钮到按钮）录一次，自动分析出唯一键/字段映射/路由，人工核对后生成独立可复用的子技能包；网页改版失败自动标 broken，失败 3 次整条重录升级。
> Record a browser workflow once, turn it into a reusable sub-skill.

<p align="center">
  <a href="https://github.com/yysws5566/skill-forge/raw/main/docs/demo.mp4"><img src="docs/banner.png" alt="skill-forge · 重复的网页操作，录一遍就自动" width="100%"></a>
</p>

<p align="center">
  <a href="https://github.com/yysws5566/skill-forge/raw/main/docs/demo.mp4"><b>▶ 点击播放演示视频</b></a>
  <br>
  <sub>功能示意动画（非录屏），带配音</sub>
</p>

## 六步流程

| 步 | 命令 | 产出 |
|---|---|---|
| ① 录 | `node scripts/record.mjs --url <后台入口> --name <链路名>` | `recordings/<链路名>_*.rec.json`（换页自动补注入，长链路不断流） |
| ② 析 | `python -I scripts/analyze.py --recording <上一步文件> --source <下载的导出表> --out <草稿目录> --link <链路名>` | 映射字典草稿 + 唯一键候选 + 定位库 + 路由表 + `映射核对表.html` |
| ③ 核 | 打开核对表勾选 → 导出 `映射核对_确认.csv` → `python -I scripts/analyze.py --confirm <确认csv> --out <草稿目录>` | 定稿配置 + `链路就绪.json` |
| ④ 生 | `node scripts/build_skill.mjs --link <链路名> --config <草稿目录>` | `produced/<链路名>/` 独立包 + `zip/` 出包 + 台账登记 |
| ⑤ 跑 | `node produced/<链路>/scripts/run.mjs --config 配置 --source <新导出> [--go]` | 预览/真跑 + 回读复核；跑通后 `node scripts/manage.mjs pass --link <链路名>` |
| ⑥ 管 | `node scripts/manage.mjs status \| fail --link X --phenomenon "…" \| clean` | 台账、broken 标记、7 天清旧包 |

触发词：「录制这个流程」「把这个搬运做成自动化」「又失败了升级一下」「清理旧包」。

完整说明、设计原则和踩过的坑见 [SKILL.md](SKILL.md)。

## 许可与免责

MIT 许可，全文见 [LICENSE](LICENSE)。录制和运行都在你自己登录的浏览器里、以你的账号身份进行，请只用于你有权操作的网站和数据；运行生成的子技能包前先预览再真跑。完整的免责声明见 [免责声明.md](免责声明.md)。
