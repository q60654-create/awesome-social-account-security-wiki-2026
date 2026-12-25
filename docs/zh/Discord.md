# Discord 令牌登录教程：Token 写入 localStorage 的方法与风险

> 本文来自 **Awesome Overseas Social Media Account Security & Risk Control Wiki 2026**，是去广告化的技术排障文档。

- **平台 / Platform:** Discord
- **主站原文 / Source (中文):** https://facai.lol/blog/Discord
- **Source (English):** https://facai.lol/blog/en/Discord
- **速查卡 / Cheat sheet (中文):** https://telegra.ph/Discord-令牌登录教程Token-写入-localStorage-的方法与风险-速查手册-12-25
- **Cheat sheet (English):** https://telegra.ph/Discord-Token-Login-How-to-Log-In-With-a-Token-Quick-Guide-12-25
- **另一种语言 / Other language:** [English](../en/Discord.md)

---

> **核心速览（Key Takeaway）：**令牌登录 Discord 的核心是在浏览器控制台执行一段脚本，把 Token 写入 localStorage 后刷新页面，全程无需第三方程序，电脑与手机 Chrome 均可操作。

但 Token 本身是账号会话的凭证，只要能让浏览器把 Token 写进正确的存储位置，页面刷新后就会自动恢复登录状态。本文把令牌登录的操作步骤拆解为可复用的流程，并补充原理说明、风险提示与常见故障排查，方便你在电脑端和手机端按图索骥。

## 用令牌登录 Discord 的原理是什么？

Discord 网页版在登录成功后，会把会话令牌保存在浏览器的 localStorage 中，键名就是 token。此后每次打开页面，前端脚本读取该值并向服务端校验，校验通过即视为已登录。所谓“令牌登录”，本质是跳过账号密码输入环节，直接把一个有效 Token 写入这个存储位置，再触发页面重载，让前端按正常流程读取它。

理解这一点很关键：脚本并没有“破解”登录，它只是替你把一个字符串放到了浏览器本来就会读取的地方。因此 Token 必须真实有效，且未过期、未被吊销；否则刷新后依然会回到未登录状态。也正因为如此，整个方法不需要安装任何第三方程序，只在浏览器开发者工具里完成。

同类问题的处理顺序在[2FA 与登录安全体系](https://facai.lol/blog/2fa-login-security-session-management-2026)中有拆解。

## 电脑端如何一步步完成令牌登录？

电脑端是最稳妥的场景，因为桌面浏览器自带完整的开发者工具。按下面的顺序操作即可，每一步都不要跳步。

1. 访问 [Discord 登录页](https://discord.com/login)，停留在登录页面，不要先手动登录。

2. 打开控制台：Windows 与 Linux 按 Ctrl + Shift + I，macOS 按 Cmd + Option + I，然后切换到 Console 标签。

3. 准备代码：把下方代码中的占位文字替换为你实际的 Discord Token，注意保留两侧的英文双引号。

4. 粘贴并执行：点击 Console 最底部的空白输入行，粘贴代码后按 Enter 运行。

5. 等待页面自动刷新，刷新完成后即进入已登录状态。

下面给出的脚本如下，它的逻辑是每 50 毫秒向页面追加一个隐藏 iframe，并通过该 iframe 的 contentWindow 写入 localStorage.token，2.5 秒后执行 location.reload() 刷新页面。循环写入是为了确保在页面脚本可能覆盖存储的情况下仍能写入成功。

> function login(token) {setInterval(() => {document.body.appendChild(document.createElement('iframe')).contentWindow.localStorage.token = "${token}";}, 50);setTimeout(() => {location.reload();}, 2500);}login("这里填入你的TOKEN");

第一次在控制台粘贴代码时，Chrome 可能弹出安全警告，要求你手动输入 allow pasting 并回车，才能解除粘贴限制。这是浏览器的防诈骗机制，不是脚本出错。解除后重新粘贴即可。

## 只有手机和 Chrome 浏览器怎么办？

手机端没有传统意义上的开发者工具面板，但 Chrome 支持在地址栏执行 javascript: 伪协议，因此可以把同样的逻辑压缩成一行书签脚本。下面的做法适用于 iPhone 与安卓设备。

1. 在手机 Chrome 中访问 [Discord 网页版](https://discord.com/app)，停留在该页面。

2. 点击地址栏，把下面这行代码粘贴进去，并将其中的占位文字替换为你的令牌。

3. 确认地址栏开头保留了 javascript: 前缀，然后回车执行。

4. 页面刷新后检查是否已进入登录状态。

> javascript:(function () {const token = "Тут токен"; setInterval(() => {document.body.appendChild(document.createElement('iframe')).contentWindow.localStorage.token = "${token}";}, 50); setTimeout(() => {location.reload();}, 2500);})();

需要特别提醒：部分浏览器在粘贴时会自动删除开头的 javascript: 前缀，导致代码被当成普通搜索词。如果发生这种情况，请手动逐字输入这段前缀，再执行后面的内容。这是手机端失败率最高的一个环节。

## 为什么代码执行后仍然没有登录成功？

失败通常集中在四类原因。第一类是 Token 本身无效，包括已过期、已被吊销、复制时多了空格或少了字符。第二类是前缀被吞，尤其在手机端，javascript: 被浏览器过滤后整行代码失效。第三类是执行时机不对，页面尚未加载完成就运行脚本，document.body 还不存在。第四类是浏览器策略限制，例如隐私模式、禁用了本地存储、或扩展拦截了脚本注入。

排查时建议按顺序验证：先确认 Token 完整无误，再确认代码前缀存在，然后刷新页面等加载完毕再执行一次，最后换一个普通窗口而非隐私窗口重试。若仍不成功，可换用桌面浏览器验证 Token 是否有效，从而把问题定位在令牌还是环境上。

## 令牌登录与常规登录方式有何差异？

下表从几个维度对比两种方式，帮助你判断在什么场景下使用哪一种。表中不涉及任何价格或时效承诺，仅描述机制差异。

| 对比维度 | 令牌登录 | 常规账号密码登录 |

| --- | --- | --- |

| 入口位置 | 浏览器开发者工具或地址栏脚本 | 官方登录页表单 |

| 是否需第三方程序 | 不需要 | 不需要 |

| 操作门槛 | 需理解控制台与脚本执行 | 低，按提示填写即可 |

| 凭证泄露风险 | 较高，Token 等同于会话本身 | 较低，可配合二次验证 |

| 适用设备 | 桌面浏览器、手机 Chrome | 全平台官方客户端与网页 |

## 如何降低令牌泄露带来的账号风险？

Token 一旦泄露，他人无需密码即可接管会话，因此它应当被当作密码同等对待。不要在公共电脑、共享浏览器或他人设备上执行上述脚本；不要在截图、录屏、聊天记录中暴露完整 Token；使用完毕后及时在账号安全设置中退出所有设备，使旧令牌失效。

另外要警惕以“令牌登录工具”“一键登录器”为名的第三方程序。这里明确说明该方法不需要第三方程序，任何要求你下载安装包的方案都额外引入了不可控风险。若你只是临时在自有设备上使用，操作完成后关闭开发者工具、清理浏览器数据，也能减少残留。

## 常见问题与售后排查 (FAQ)

### 问：粘贴代码后提示 allow pasting 是什么意思？

这是 Chrome 的防诈骗保护，首次在控制台粘贴内容时会触发。你只需在控制台输入框手动键入 allow pasting 并回车，限制即解除，随后重新粘贴代码运行即可，不影响账号安全。

### 问：手机地址栏执行后没有任何反应怎么办？

先检查 javascript: 前缀是否被浏览器自动删除，若已丢失请手动补全再回车。其次确认页面已完全加载，并换用普通标签页而非隐私模式重试，多数失败都源于前缀丢失。

### 问：页面刷新后仍停留在登录页是什么原因？

通常说明 Token 无效或已过期，也可能是复制时混入空格。建议重新核对令牌完整性，并先在桌面浏览器验证其有效性，确认可用后再回到手机端按流程重试一次。

### 问：使用令牌登录会被官方判定为异常吗？

该方法只是向浏览器本地存储写入会话凭证，不修改客户端文件。但令牌来源不明或频繁切换环境可能触发风控，建议仅在自有账号与自有设备上使用，并避免短时间多次重复登录。

---

**主站原文：** https://facai.lol/blog/Discord

**完整速查卡：** https://telegra.ph/Discord-令牌登录教程Token-写入-localStorage-的方法与风险-速查手册-12-25

**English mirror:** https://facai.lol/blog/en/Discord

**English cheat sheet:** https://telegra.ph/Discord-Token-Login-How-to-Log-In-With-a-Token-Quick-Guide-12-25

_本文以 CC BY 4.0 发布，可自由转载并保留出处。_
