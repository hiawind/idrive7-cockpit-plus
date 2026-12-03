# Fork 指南（Cockpit+ 自用分支）

这个分支从 `Hyperionism/idrive7-cockpit-plus` fork 出来，目标是**能和原版装在同一台车机上不打架**，
并在发布/升级语义上说得清楚。

## 上游基线

当前 fork 基线是 `Hyperionism/idrive7-cockpit-plus` **v0.9.21**（2026-11-29），
`native/fullview-patch.js` 的 `idriveAppsCommit` 仍是上游 `9da968c`（cluster-render 0.8.13 /
waze-on-cluster 0.14.15），所以 `2.9.8` / `2.9.4` 只是 MGU Store 排序标签，不是上游库版本。

已合并的上游更新包括：`0x40` BC 位检测、媒体页 `everActive`/5 秒防抖、FullView 透明度羽化、
原生 `0x100` 中央小地图、GPU 车速/字体/偏移、转向卡缩放/对齐/底板、zh-TW、BEV/防黑框。
fork 独有并保留：转向卡 6 车道行、`turnCardLanes`、`Lanes:` 诊断、CarPlay 断开车速保护、
OFF 旧帧清理，以及 fork 的 app/tool id 与发布流程。

## 这个 fork 改了什么

| 改动 | 原因 |
| --- | --- |
| app id：`id7_cockpit_plus` → `id7_cockpit_plus_fork` | MGU 上的 app id 是**全局唯一**的；只以 Release/Catalog 形式发同 id 包会装不上 |
| tool id：`cockpit-fullview` → `cockpit-fullview-fork` | 同上，tool id 也占全局命名空间 |
| 目录 `apps/id7_cockpit_plus` → `apps/id7_cockpit_plus_fork` | 跟着 id 走 |
| `tools/cockpit-fullview/component.json` 的 `sha256`：64 个 0 → 真实哈希 | 占位哈希会让按哈希校验的安装路径失效 |
| 删除误入库的 `__pycache__/*.pyc` | `.gitignore` 早已忽略 `*.pyc`，这两个是历史误提交 |
| 应用版本 `0.9.15` → `1.1.1` | 基线已合并上游 `v0.9.21`，fork 版本线从 `1.0.0` 起算 |
| 测试里的 id / 路径同步更新 | 35 + 9 项全部通过 |

有意保留：`cluster-render` / `waze-on-cluster` 的 id 与版本号、上游 C++ 补丁逻辑、
坐标标定与 UI 布局、`vendor/` 的第三方 kit 与许可证。

## 版本号语义（重要）

`cluster-render 2.9.8` / `waze-on-cluster 2.9.4` **不是上游版本**，而是
`native/fullview-patch.js` 打包时写进 `component.json` 的标签：

```js
const UPSTREAM_PINS = {
  idriveAppsRepo: 'robertnisipeanu/idrive-apps',
  idriveAppsCommit: '9da968c8644ef4f6bcce174b0836f9f24d8db7fb', // 上游 0.8.13 / 0.14.15
  clusterRenderVersion: '2.9.8',   // 仅用于 MGU Store 的排序
  wazeOnClusterVersion: '2.9.4',
};
```

保留它们是因为车机上可能已装过原版的 2.9.6/2.9.2；改成 `0.8.13` 会被商店当成旧版本拒绝。
当前标签 2.9.8/2.9.4 是上游 v0.9.21 的补丁标签；底层 pin 仍是 `9da968c`（上游 0.8.13 / 0.14.15）。
要追上游就改 `UPSTREAM_PINS.idriveAppsCommit`，并把这两个版本号各 +1（2.9.9 / 2.9.5），
让车机认作升级。

## 把 id 换成你自己的名字

当前 id 是 `id7_cockpit_plus_fork`。换成 `你的名字_cockpit` 时**只跑一次**：

```bash
git mv apps/id7_cockpit_plus_fork apps/你的名字_cockpit
grep -rl "id7_cockpit_plus_fork" --exclude-dir=.git --exclude-dir=dist . \
  | xargs sed -i 's/id7_cockpit_plus_fork/你的名字_cockpit/g'
node test/run_tests.js
python3 vendor/cauliflowermossgrape-idrive7-apps/kit/tools/build.py --app-root . --stub-sdk 你的名字_cockpit
node test/fullview_companion_test.js
```

tool id（`cockpit-fullview-fork`）同理，但要同时改 `mgu-repo.json`、
`tools/cockpit-fullview/component.json`、`release/build_catalog.js`、
`test/fullview_companion_test.js`；**目录名不要改**（`mgu-repo.json` 的 `path` 指向它）。

## 发布

1. `git remote set-url origin git@github.com:<你>/idrive7-cockpit-plus.git`，推送分支。
2. 打 tag 触发 release 工作流（记得把 `.github/workflows/release.yml` 的 tag 过滤改成新 id）：
   `git tag <id>@1.1.1 && git push origin <id>@1.1.1`
3. 工作流会 clone 上游、打补丁、跑 C++ 测试、Docker 打包，并上传
   `cluster-render@2.9.8.tgz`、`waze-on-cluster@2.9.4.tgz`、`cockpit-fullview-fork@1.0.0.tgz`、
   `<id>@1.1.1.tgz`、`catalog.json`。资产名必须是 `<id>@<版本>.tgz`。

## 装到车机

1. 车机已装 MGU Store（一次性 SSH 安装，之后不用 SSH）。
2. 车机能上网（Wi-Fi 热点 / USB 网卡 / LTE 棒）；国内可在 Settings → Proxy 填
   `http://192.168.8.1:7890`。
3. Settings → Add source → Releases → `<你>/idrive7-cockpit-plus` → 装 `Cockpit+`。
4. iDrive 7 立即生效；iDrive 8 需重启车机。不要卸载 `mgu-store` / `mgu-deploy`。

## 发版前检查

- [ ] `node test/run_tests.js` → 35 项全过
- [ ] `python3 .../build.py --app-root . --stub-sdk <id>` → 产出 `dist/<id>@<ver>.mgu`
- [ ] `node test/fullview_companion_test.js` → 9 项全过
- [ ] `npm run bench` 能打开九个页面并切换三种地图模式
- [ ] release 资产名与 `component.json` / `app.json` / `package.json` 三处版本一致
- [ ] 车机上先切 `Pure Stock (native)` 确认可退回原厂，再逐项开功能

## 许可

原仓库 GPL-3.0-only。自用随意改；**对外分发**必须提供对应源码、保留许可证与 SPDX 头，
vendor 内的 MIT / MPL-2.0 部分照原样保留。
