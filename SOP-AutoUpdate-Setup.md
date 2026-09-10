# 单 EXE 自动更新系统 — 从 0 到 1 搭建 SOP

> 适用于 .NET WinForms 单文件应用，通过 GitHub + Cloudflare 实现免费、无服务器的自动更新。
> 最后更新：2026-09-10

---

## 架构总览

```
┌──────────────┐     HTTPS      ┌───────────────────┐     读取     ┌──────────────────┐
│   用户的 exe  │ ──────────────→ │  Cloudflare Worker │ ──────────→ │  GitHub 仓库      │
│  (Updater)   │  version.json   │  update.xxx.com    │             │  (配置文件源)      │
└──────┬───────┘                 └───────────────────┘             └──────────────────┘
       │
       │ 下载新版 exe
       ▼
┌──────────────────┐
│  GitHub Release   │   ← exe 二进制文件托管
│  (Releases)       │
└──────────────────┘
```

**数据流：**
1. exe 启动 → 读自身 `AssemblyVersion`
2. 请求 `https://update.<域名>/<app>/version.json`
3. Cloudflare Worker 从 GitHub 仓库读取该文件并返回
4. exe 比较版本，有新版则弹窗提示
5. 用户确认 → 从 GitHub Release 下载 exe → SHA256 校验 → 替换自身 → 重启

**为什么选这个方案：**
- 全免费（GitHub + Cloudflare 免费额度完全够用）
- 无服务器，无需运维
- 配置文件和 exe 都有版本管理
- 自定义域名大陆可达性比 `workers.dev` 好

---

## 前置条件

| 条件 | 说明 |
|---|---|
| GitHub 账号 | 用于托管配置文件和 Release |
| Cloudflare 账号 | 免费版即可 |
| 一个域名 | DNS 托管到 Cloudflare（必须） |
| `gh` CLI（可选） | 用于命令行创建 Release，[安装地址](https://cli.github.com/) |
| `wrangler` CLI（可选） | 用于命令行部署 Worker |

---

## 第一步：创建 GitHub 仓库

创建一个**公开仓库**，专门存放更新配置文件。

```bash
# 仓库名建议：update（或 app-update）
# 所有 app 的更新配置都放这一个仓库里
```

仓库结构：

```
update/                          ← Git 仓库根目录
├── _headers                     ← Cloudflare 缓存规则
├── .assetsignore                ← 排除不需要上传的文件
├── wrangler.jsonc               ← Cloudflare Worker 配置
├── <app-name>/                  ← 每个 app 一个文件夹
│   └── version.json
├── <another-app>/
│   └── version.json
└── ...
```

初始化：

```bash
mkdir update && cd update
git init
git remote add origin https://github.com/<your-username>/update.git
git branch -M main
```

---

## 第二步：创建配置文件

### 2.1 version.json

每个 app 一个文件夹，里面放 `version.json`：

```json
{
  "version": "0.3.0",
  "download_url": "https://github.com/<user>/update/releases/download/<tag>/<file>.exe",
  "sha256": "<exe文件的SHA256>",
  "notes": "更新说明，显示给用户",
  "min_version": "0.0.0"
}
```

| 字段 | 必填 | 说明 |
|---|---|---|
| `version` | 是 | 最新版本号，语义化版本（如 `1.2.3`） |
| `download_url` | 是 | exe 下载地址，必须是可匿名访问的 HTTPS 链接 |
| `sha256` | 是 | exe 文件的 SHA256 哈希，用于防篡改校验 |
| `notes` | 否 | 更新说明，弹窗时显示给用户 |
| `min_version` | 否 | 低于此版本强制更新（弹窗不可取消） |

**版本号规则：**
- 使用 .NET `Version` 格式：`Major.Minor.Build[.Revision]`
- 每次发版必须递增，否则 exe 不会检测到更新
- 建议：小修递增 Build（`0.2.0` → `0.2.1`），新功能递增 Minor（`0.2.1` → `0.3.0`），大版本递增 Major

### 2.2 _headers（缓存规则）

放在仓库根目录，防止 Cloudflare 缓存旧的配置文件：

```
/*/version.json
  Cache-Control: no-cache, no-store, must-revalidate
  Content-Type: application/json
```

### 2.3 .assetsignore

排除不需要部署到 Cloudflare 的文件：

```
.git
.wrangler
wrangler.jsonc
.assetsignore
```

### 2.4 wrangler.jsonc

告诉 Cloudflare Worker 把仓库根目录作为静态资源目录：

```jsonc
{
  "name": "update",
  "compatibility_date": "2025-09-10",
  "assets": {
    "directory": "./"
  }
}
```

### 2.5 首次提交

```bash
git add .
git commit -m "init: update config infrastructure"
git push -u origin main
```

---

## 第三步：部署 Cloudflare Worker

> Cloudflare 已将 Pages 并入 Workers，没有单独的 Pages 入口。

### 3.1 创建 Worker 项目

1. 登录 [dash.cloudflare.com](https://dash.cloudflare.com)
2. **Workers & Pages** → **Create application** → **Workers** 标签
3. 选择 **Connect to Git**
4. 授权并选中你的 `update` 仓库
5. 配置：
   - **Project name**: `update`（决定默认域名 `update.<子域>.workers.dev`）
   - **Build command**: 留空
   - **Deploy command**: `npx wrangler deploy`（默认值）
6. 点 **Deploy**

### 3.2 验证部署

部署成功后会显示类似：

```
https://update.3652894479.workers.dev
```

测试：

```bash
curl https://update.<子域>.workers.dev/<app>/version.json
```

如果返回 JSON 内容，说明部署成功。

> **注意：** 首次部署可能把 `.git` 目录也上传了。确保 `.assetsignore` 已提交，Cloudflare 会自动重新部署。

---

## 第四步：绑定自定义域名

> `*.workers.dev` 在大陆基本被墙，**必须绑自定义域名**。

### 4.1 域名接入 Cloudflare

如果域名还没托管到 Cloudflare：

1. Cloudflare Dashboard → **Add a site** → 输入根域名（如 `example.com`）
2. 选择 **Free** 计划
3. Cloudflare 扫描现有 DNS 记录，确认导入
4. 记下 Cloudflare 分配的两个 NS 地址：
   ```
   xxx.ns.cloudflare.com
   yyy.ns.cloudflare.com
   ```

### 4.2 修改域名注册商的 NS

去你的域名注册商（阿里云/腾讯云/Namecheap 等），把 NS 改成 Cloudflare 的。

**腾讯云操作路径：**
- [console.cloud.tencent.com/domain](https://console.cloud.tencent.com/domain) → 域名管理 → 找到域名 → 管理
- 左侧菜单 → **DNS 解析设置**（注意：不是「解析记录」，是「DNS 解析**设置**」）
- 替换 NS 为 Cloudflare 的两个地址

> **坑：** 腾讯云轻量云页面的「域名」入口只能管解析记录，改不了 NS。必须去域名管理控制台。

### 4.3 等待 NS 生效

```bash
nslookup -type=NS example.com
```

看到返回 Cloudflare 的 NS 即生效。通常几分钟到几小时。

### 4.4 绑定自定义域名到 Worker

1. Cloudflare Dashboard → **Workers & Pages** → 选中 `update` 项目
2. **Settings** → **Domains & Routes** → **Add** → **Custom Domain**
3. 输入子域名，如 `update.example.com`
4. 确认

Cloudflare 会自动创建 DNS 记录并签发 SSL 证书。

### 4.5 验证 DNS 记录

去 **DNS** → **Records** 检查：

| 类型 | 名称 | 目标 | 代理状态 |
|---|---|---|---|
| CNAME | update | update.<子域>.workers.dev | ☁️ 已代理（橙色） |

> **坑：** 如果有同名的 A 记录指向其他 IP（比如你自己的服务器），会和 CNAME 冲突。必须删掉 A 记录，只保留 CNAME，且代理状态必须是**橙色云朵**（Proxied）。

### 4.6 最终验证

```bash
curl https://update.example.com/<app>/version.json
```

返回 JSON 内容即成功。

---

## 第五步：上传 EXE 到 GitHub Release

### 5.1 计算 SHA256

```bash
# Windows (PowerShell)
Get-FileHash .\MiDiagTool.exe -Algorithm SHA256

# Linux / Git Bash
sha256sum MiDiagTool.exe
```

### 5.2 创建 Release

**方式一：gh CLI（推荐）**

```bash
gh release create <tag> <exe文件> \
  --repo <user>/update \
  --title "<app> <版本号>" \
  --notes "更新说明"
```

示例：

```bash
gh release create midiag-v0.3.0 MiDiagTool-v0.3.0.exe \
  --repo comoror/update \
  --title "MiDiagTool v0.3.0" \
  --notes "添加自动更新功能"
```

**方式二：GitHub 网页**

1. 打开 `https://github.com/<user>/update/releases/new`
2. Tag 填 `<app>-v<版本>`（如 `midiag-v0.3.0`）
3. 上传 exe 文件
4. Publish release

### 5.3 获取下载地址

Release 资产的下载地址格式：

```
https://github.com/<user>/update/releases/download/<tag>/<filename>
```

> **注意：** 必须是**公开仓库**的 Release。私有仓库的 Release 资产需要登录才能下载，不适用于自动更新。

---

## 第六步：EXE 端代码集成

### 6.1 Updater.cs

在项目中添加 `Updater.cs`：

```csharp
using System;
using System.Diagnostics;
using System.IO;
using System.Net.Http;
using System.Reflection;
using System.Security.Cryptography;
using System.Text;
using System.Text.RegularExpressions;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace <YourNamespace>
{
    public static class Updater
    {
        // 改成你自己的配置文件地址
        private const string UpdateUrl = "https://update.example.com/<app>/version.json";

        public static async Task CheckAsync()
        {
            try
            {
                // 1. 拉取远程配置
                string json;
                using (var http = new HttpClient { Timeout = TimeSpan.FromSeconds(10) })
                {
                    json = await http.GetStringAsync(UpdateUrl);
                }

                var cfg = ParseConfig(json);
                if (cfg == null || string.IsNullOrEmpty(cfg.Version) || string.IsNullOrEmpty(cfg.DownloadUrl))
                    return;

                // 2. 比较版本
                var current = Assembly.GetExecutingAssembly().GetName().Version;
                var latest = ParseVersion(cfg.Version);
                if (latest == null || latest <= current)
                    return;

                // 3. 判断是否强制更新
                var minVer = ParseVersion(cfg.MinVersion ?? "");
                var force = minVer != null && current < minVer;

                // 4. 弹窗确认
                var sb = new StringBuilder();
                sb.AppendLine($"发现新版本 v{cfg.Version}");
                sb.AppendLine();
                if (!string.IsNullOrEmpty(cfg.Notes))
                {
                    sb.AppendLine(cfg.Notes);
                    sb.AppendLine();
                }
                sb.Append(force ? "此版本包含重要更新，必须安装。" : "是否立即更新？");

                if (force)
                {
                    MessageBox.Show(sb.ToString(), "更新",
                        MessageBoxButtons.OK, MessageBoxIcon.Warning);
                }
                else
                {
                    if (MessageBox.Show(sb.ToString(), "更新",
                        MessageBoxButtons.YesNo, MessageBoxIcon.Information) != DialogResult.Yes)
                        return;
                }

                // 5. 下载新版本到临时目录
                var pid = Process.GetCurrentProcess().Id;
                var tempExe = Path.Combine(Path.GetTempPath(),
                    $"update_new_{pid}.exe");

                byte[] data;
                using (var http = new HttpClient { Timeout = TimeSpan.FromMinutes(5) })
                {
                    data = await http.GetByteArrayAsync(cfg.DownloadUrl);
                }
                File.WriteAllBytes(tempExe, data);

                // 6. SHA256 校验
                if (!string.IsNullOrEmpty(cfg.Sha256))
                {
                    var hash = ComputeSha256(tempExe);
                    if (!string.Equals(hash, cfg.Sha256, StringComparison.OrdinalIgnoreCase))
                    {
                        File.Delete(tempExe);
                        MessageBox.Show("更新文件校验失败，请稍后重试。", "更新失败",
                            MessageBoxButtons.OK, MessageBoxIcon.Error);
                        return;
                    }
                }

                // 7. 生成替换脚本，启动后退出当前进程
                var currentExe = Assembly.GetExecutingAssembly().Location;
                var batFile = Path.Combine(Path.GetTempPath(),
                    $"update_replace_{pid}.bat");

                var bat = new StringBuilder();
                bat.AppendLine("@echo off");
                bat.AppendLine("ping -n 3 127.0.0.1 > nul");  // 等待进程退出
                bat.AppendLine($"copy /y \"{tempExe}\" \"{currentExe}\"");
                bat.AppendLine($"del \"{tempExe}\"");
                bat.AppendLine($"start \"\" \"{currentExe}\"");
                bat.AppendLine("del \"%~f0\"");
                File.WriteAllText(batFile, bat.ToString(), Encoding.Default);

                Process.Start(new ProcessStartInfo
                {
                    FileName = batFile,
                    WindowStyle = ProcessWindowStyle.Hidden,
                    CreateNoWindow = true
                });

                Environment.Exit(0);
            }
            catch
            {
                // 静默失败：无网络、配置无效、下载失败等不影响正常使用
            }
        }

        #region 内部工具

        private static string ComputeSha256(string filePath)
        {
            using (var sha = SHA256.Create())
            using (var stream = File.OpenRead(filePath))
            {
                var hash = sha.ComputeHash(stream);
                var sb = new StringBuilder(hash.Length * 2);
                foreach (var b in hash)
                    sb.Append(b.ToString("x2"));
                return sb.ToString();
            }
        }

        private static Version ParseVersion(string s)
        {
            if (string.IsNullOrWhiteSpace(s))
                return null;
            s = s.Trim().TrimStart('v', 'V');
            if (Version.TryParse(s, out var v))
                return v;
            if (Version.TryParse(s + ".0", out v))
                return v;
            if (Version.TryParse(s + ".0.0", out v))
                return v;
            return null;
        }

        private class UpdateConfig
        {
            public string Version;
            public string DownloadUrl;
            public string Sha256;
            public string Notes;
            public string MinVersion;
        }

        private static UpdateConfig ParseConfig(string json)
        {
            if (string.IsNullOrWhiteSpace(json))
                return null;
            return new UpdateConfig
            {
                Version     = Extract(json, "version"),
                DownloadUrl = Extract(json, "download_url"),
                Sha256      = Extract(json, "sha256"),
                Notes       = Extract(json, "notes"),
                MinVersion  = Extract(json, "min_version"),
            };
        }

        private static string Extract(string json, string key)
        {
            var m = Regex.Match(json, $"\"{Regex.Escape(key)}\"\\s*:\\s*\"([^\"]*)\"");
            return m.Success ? m.Groups[1].Value : null;
        }

        #endregion
    }
}
```

### 6.2 注册到项目

**.csproj 文件：**

```xml
<Compile Include="Updater.cs" />
```

**Form 构造函数中挂载：**

```csharp
public Form1()
{
    InitializeComponent();
    // 窗口显示后静默检查更新
    Shown += async (s, e) => await Updater.CheckAsync();
}
```

> 用 `Shown` 事件而不是构造函数直接调用，确保窗口先渲染出来，更新检查不阻塞 UI。

### 6.3 设置版本号

`Properties/AssemblyInfo.cs`：

```csharp
[assembly: AssemblyVersion("0.3.0.0")]
[assembly: AssemblyFileVersion("0.3.0.0")]
```

> 版本号必须和 `version.json` 里的对应。exe 读的是 `AssemblyVersion`。

### 6.4 项目要求

- .NET Framework 4.7.2+
- 引用 `System.Net.Http`（通常默认已有）
- **零外部依赖**，不需要 NuGet 包

---

## 第七步：测试

### 7.1 正常启动（无更新）

`version.json` 的版本 == exe 的 `AssemblyVersion` → 不弹窗，静默通过。

### 7.2 触发更新

1. 把 `version.json` 的 `version` 改成更大的值（如 `0.3.1`）
2. push 到 GitHub，等 Cloudflare 自动部署（1-2 分钟）
3. 运行 exe → 弹窗提示更新
4. 点「是」→ 下载 → 校验 → 替换 → 重启
5. 重启后版本已更新，不再弹窗

### 7.3 强制更新

把 `min_version` 设为高于 exe 当前版本的值，弹窗只有「确定」按钮。

---

## 日常发版流程

每次发新版，按以下顺序操作：

```bash
# 1. 修改版本号
#    Properties/AssemblyInfo.cs → AssemblyVersion("0.3.1.0")

# 2. 编译
msbuild MiDiagTool.csproj -p:Configuration=Release -p:Platform=AnyCPU

# 3. 计算 SHA256
sha256sum bin/Release/MiDiagTool.exe

# 4. 创建 GitHub Release
gh release create midiag-v0.3.1 MiDiagTool-v0.3.1.exe \
  --repo comoror/update \
  --title "MiDiagTool v0.3.1" \
  --notes "更新说明"

# 5. 更新 version.json（版本号、下载地址、SHA256、更新说明）

# 6. 提交并推送
cd update
git add midiag/version.json
git commit -m "midiag: release v0.3.1"
git push
```

Cloudflare 检测到 push 后自动重新部署，1-2 分钟后生效。

---

## 多 App 扩展

新增一个 app 只需要：

1. 在仓库里加一个文件夹：`<new-app>/version.json`
2. 编写对应内容并 push
3. 在新 app 的代码里集成 `Updater.cs`，改 `UpdateUrl` 为新地址

不需要动 Cloudflare Worker、域名、DNS 等任何基础设施。

---

## 常见问题排查

### 访问 version.json 返回 404

- 检查 Cloudflare Worker 的 Deployments 是否成功
- 检查 `.assetsignore` 是否误排除了文件
- 检查文件路径是否正确：`https://update.<域名>/<app>/version.json`

### 访问 version.json 返回旧内容

- Cloudflare 边缘缓存：确认 `_headers` 文件存在且包含 `no-cache`
- 浏览器缓存：强制刷新（Ctrl+F5）

### 访问到 SoftEther VPN 或其他页面

- DNS 记录冲突：检查是否有同名的 A 记录指向其他 IP，删掉它
- 确认 CNAME 记录的代理状态是**橙色云朵**（Proxied）

### 证书警告 / SSL 错误

- Cloudflare 绑定自定义域名后需要几分钟签发证书，等一下再试
- 在 Cloudflare 的 SSL/TLS 设置中，加密模式建议选 **Full (strict)**

### exe 不弹更新窗

- 确认 `version.json` 的版本 > exe 的 `AssemblyVersion`
- 确认 `Updater.cs` 的 `UpdateUrl` 地址正确
- 确认 Form 的 `Shown` 事件已挂载
- 网络问题会导致静默失败，可以用浏览器直接访问配置文件地址排查

### 下载 exe 后校验失败

- 确认 `version.json` 里的 `sha256` 和实际 exe 的哈希一致
- 发版时如果重新编译了 exe，必须重新计算 SHA256

### 腾讯云改不了 NS

- 轻量云页面的「域名」入口只能管解析记录
- 必须去 [console.cloud.tencent.com/domain](https://console.cloud.tencent.com/domain) 域名管理控制台

---

## 费用

| 服务 | 费用 |
|---|---|
| GitHub 仓库 + Release | 免费 |
| Cloudflare Worker | 免费（每天 10 万次请求） |
| Cloudflare 自定义域名 | 免费 |
| 域名年费 | 取决于注册商 |

总成本：仅域名年费。
