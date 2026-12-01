# 本地记账本 · Local Budget Tracker

一个本地优先的个人记账网页应用：单文件、无依赖、离线可用，所有数据只保存在你自己的浏览器里。

A local-first personal budget tracker: a single file, zero dependencies, works offline. All data stays in your own browser.

**👉 在线试用：https://renrensun7-png.github.io/local-budget-tracker/** — 打开就能记，不用下载、不用注册，数据只存在你自己浏览器里。

![License](https://img.shields.io/badge/license-MIT-green)
![No dependencies](https://img.shields.io/badge/dependencies-zero-blue)
![Privacy](https://img.shields.io/badge/privacy-100%25%20local-brightgreen)

## 功能

- 记一笔：收入 / 支出，金额、分类、日期、备注
- 分类：餐饮、交通、住房、购物、娱乐、收入-工资、收入-其他、其他
- 月度汇总：本月收入、支出、结余
- 分类统计：按月统计各分类金额，附 Canvas 柱状图（不使用任何图表库）
- 编辑与删除：每条记录都可以修改或删除
- 月份切换：上月 / 下月，查看任意月份
- 导出 CSV：把全部数据导出为 `.csv` 文件，可用 Excel 打开
- 数据持久化：localStorage 保存，刷新页面、关闭浏览器后记录仍在

## 使用方法

1. 在线用：直接打开 https://renrensun7-png.github.io/local-budget-tracker/ ；本地用：直接用浏览器打开 `index.html`，即可开始记账。
2. 选“支出”或“收入”，填金额、分类、日期和备注，点“保存这笔”。
3. 点记录旁的“编辑”可修改，点“删除”可移除（会先确认）。
4. 用“上月 / 下月”切换月份，查看不同月份的汇总和明细。
5. 点“导出全部数据为 CSV”下载全部记录。

## 自己部署到 GitHub Pages（可选）

在线版已经部署好了（见上方链接）。想自己搭一份，再按下面来：

1. 在 GitHub 上新建一个公开仓库（例如 `local-budget-tracker`）。
2. 把 `index.html`、`README.md`、`LICENSE` 上传到仓库根目录。
3. 打开仓库的 **Settings → Pages**，Source 选择 **Deploy from a branch**，分支选 `main`，目录选 `/ (root)`，保存。
4. 等待一两分钟，访问 `https://<你的用户名>.github.io/local-budget-tracker/` 即可使用。

## 隐私

- 所有数据只保存在你自己设备的浏览器 localStorage 中，不上传到任何服务器。
- 本页面不联网，不含任何统计、追踪或广告代码，不引用任何外部资源。
- 换浏览器、换设备或清除浏览器数据后，记录不会同步过去；请定期用 CSV 导出备份。

## 许可证

MIT License，见 [LICENSE](LICENSE)。

---

## Features

- Add income/expense entries with amount, category, date and a short note
- Categories: 餐饮 (food), 交通 (transport), 住房 (housing), 购物 (shopping), 娱乐 (entertainment), 收入-工资 (salary), 收入-其他 (other income), 其他 (other)
- Monthly totals: income, expense and balance
- Per-category breakdown for the selected month, with a bar chart drawn on `<canvas>` (no chart library)
- Edit and delete entries
- Month navigation (previous / next month)
- Export all data to CSV (opens in Excel)
- Data persisted in localStorage — records survive page reloads and browser restarts

## How to use

1. Open `index.html` in any modern browser and start tracking.
2. Pick "支出" (expense) or "收入" (income), fill in the amount, category, date and note, then click "保存这笔" (Save).
3. Click "编辑" (Edit) or "删除" (Delete) next to any entry; deletion asks for confirmation first.
4. Use "上月 / 下月" (previous / next month) to view other months.
5. Click "导出全部数据为 CSV" to download all records as a CSV file.

## Publish with GitHub Pages

1. Create a public repository on GitHub (e.g. `local-budget-tracker`).
2. Upload `index.html`, `README.md` and `LICENSE` to the repository root.
3. Go to **Settings → Pages**, set Source to **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. After a minute or two, open `https://<your-username>.github.io/local-budget-tracker/`.

## Privacy

- All data is stored only in your own browser's localStorage. Nothing is uploaded to any server.
- This page makes no network requests and contains no analytics, tracking or advertising code, and loads no external resources.
- Records do not sync across browsers or devices, and are lost if browser data is cleared — export a CSV backup regularly.

## License

MIT License — see [LICENSE](LICENSE).
