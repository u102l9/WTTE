# 不会考试（Microsoft Edge 扩展）隐私政策

**Privacy Policy for "Bu Hui Kao Shi" (Microsoft Edge Extension)**

生效日期 / Effective Date：2026 年 12 月 14 日 / December 14, 2026

发布者 / Publisher：李晓明（以 Microsoft 合作伙伴中心登记名称为准 / as registered in Microsoft Partner Center）

扩展内署名 / Extension Author Credit：卌

适用产品 / Applicable Product：「不会考试」扩展，版本 0.0.2，适用于 Microsoft Edge 浏览器 / "Bu Hui Kao Shi" extension, version 0.0.2, for the Microsoft Edge browser

---

## 中文版

### 第一条　适用范围与声明

本隐私政策适用于 Microsoft Edge 浏览器上的「不会考试」扩展（以下简称「本扩展」）。本政策说明本扩展在处理个人信息时的类别、目的、方式、保存期限，以及用户对相关信息的控制与访问方式。本政策不适用于用户自行选择的第三方 AI 服务，亦不适用于 Microsoft Edge 浏览器本身；该等服务与产品受其各自隐私政策约束。本政策为独立文本，不援引 Microsoft 隐私声明作为本扩展的政策。

本扩展遵循适用法律法规关于个人信息保护的要求，包括但不限于信息收集的必要性、目的限定、最小范围、透明度与用户权利保障。

### 第二条　单一用途

本扩展仅提供一项功能：在用户主动发起答题或开启自动答题后，读取当前题目页的题目文本与选项控件，将题面发送给用户在设置中选择的 AI 服务，接收回复并经格式校验后，将答案回填至页面控件。

本扩展不投放广告，不建立用户画像，不进行行为追踪或跨站点识别，不开展数据统计、分析或遥测上报，不出售、出租或以其他方式向无关第三方披露个人信息，亦不将个人信息用于与上述功能无关的目的。

### 第三条　处理的个人信息类别

**3.1 账号与凭据**

- 快对 AI：手机号、密码、登录凭据、票据与模型配置；
- 当贝 AI：手机号、短信验证码、访问 token、设备标识、昵称；
- 小猿 AI：手机号、密码、短信验证码、登录态 Cookie、设备会话标识；
- 自定义 API：服务地址、密钥、模型、温度与提示词。

上述信息仅用于完成用户所选服务的登录与答题请求，保存在浏览器本机的扩展存储或由浏览器按站点保存的 Cookie 中，除对应服务本身外，不向开发者或任何第三方服务器发送。

**3.2 页面内容与浏览相关数据**

包括当前题目页的题目文本、选项与答案、框定区域内图片经本地 OCR 得到的文字，以及页面地址、站点标识、题区选择器、元素结构路径、视口百分比矩形、向导模板、下一题按钮选择器与 URL 匹配规则。此类数据用于取题、题面组装、答案校验与控件级回填，并按站点保存在本机扩展存储中以便复用。OCR 识别在扩展内离线完成，图片不予上传。

**3.3 运行记录**

运行日志、每次模型原始回复、答案清单与回填结果仅在侧栏面板打开期间存在于内存中，不写入本机存储，不参与配置导出；关闭面板或点击「清空」即行清除。

**3.4 协议标识**

为完成相应服务的请求签名与设备会话，本扩展现场生成匿名标识（如 deviceId、YFD_U、sid、androidId、nativeId、oaid、trace id）及签名参数、时间戳与请求头。此类标识不取自设备真实信息，不用于跨站点识别用户。

本扩展不收集位置、通讯录、健康、财务、生物识别等与功能无关的个人信息类别。

### 第四条　使用、存储与保留

个人信息仅在实现第二条所述功能所必需的范围内收集与使用，并遵循目的限定与最小必要原则。全部配置类数据、账号登录态与题面相关配置均保存在用户设备本机，不经由开发者运营的服务器中转。

保留期限：配置类数据保留至用户删除或卸载扩展；登录态依据相应服务的会话有效期保留；运行记录仅保留至侧栏关闭或用户清空。卸载扩展后，浏览器将清除本机扩展存储中的相应数据。

本扩展不对收集的数据进行聚合化或匿名化后再行利用，亦不向分析服务、广告网络或数据经纪商提供数据。

### 第五条　第三方服务与披露

题面与答案仅发送给用户在设置中主动选择的服务：

| 服务 | 相关域名 | 用途 |
|---|---|---|
| 小猿 AI | `xyks.yuanfudao.com`、`ape-api.yuanfudao.com` | 登录、发码、设备会话与对话 |
| 当贝 AI | `ai-api.dangbei.net`、`ai.dangbei.com` | 登录、会话与对话 |
| 阿里云验证码 | `o.alicdn.com`、`*.aliyuncs.com` | 当贝 AI 发码前的安全验证 |
| 快对 AI | 快对 AI 业务域名 | 登录与对话 |
| 自定义 API | 用户自行填写的服务地址 | OpenAI 兼容格式的对话请求 |

各服务按其自身隐私政策处理所接收的数据，本扩展不控制该等服务的保存期限或后续处理。用户可在设置中切换服务或退出登录以停止向相应服务发送数据。

除上述用户主动选择的服务外，本扩展不向任何服务器或第三方披露个人信息。配置导出采用白名单，仅包含题区、向导模板与下一题按钮配置，不含账号、票据、密钥、API Key，亦不含任何答题与使用记录。

### 第六条　权限及其必要性

| 权限 | 用途 |
|---|---|
| `storage` | 在本机保存设置、账号登录态、题区与模板配置 |
| `cookies` | 读取与清理第三方服务登录所签发的设备会话 Cookie |
| `scripting` | 在题目页注入取题、扫描与回填脚本 |
| `activeTab` | 用户主动操作时访问当前标签页 |
| `tabs` | 识别当前题目页地址，按站点匹配已保存配置 |
| `sidePanel` | 显示扩展侧栏面板 |
| `offscreen` | 承载本地 OCR 引擎 |
| `contextMenus` | 提供右键入口 |
| `declarativeNetRequest` | 按各服务协议设置必要请求头，并允许官网验证容器加载 |
| `*://*/*` 主机权限 | 在用户打开的任意题目页上取题与回填 |

本扩展仅请求实现上述功能所必需的权限，不下载或执行远程代码。用户可通过 Microsoft Edge 的扩展管理页面查看、停用或移除相关权限。

### 第七条　用户对信息的控制、访问与删除

用户对本扩展处理的个人信息享有以下控制方式：

1. **访问与查看**：可在扩展设置中查看当前服务配置、手机号、模型与登录状态；题区、模板与下一题按钮配置可在面板中查看；运行记录可在日志页查看。
2. **更正与修改**：可随时在设置中修改服务配置、切换 AI 服务、停用或删除题区与模板、调整排序与清空清单。
3. **删除与退出**：可退出登录、清除账号、清空运行日志、模型原始回复、答案清单与回填结果；卸载扩展即删除本机扩展存储中的配置与登录态；第三方服务签发的 Cookie 可在 Microsoft Edge 的站点数据中清除。
4. **导出**：配置导出仅含白名单字段，用户可自行决定是否导出，导出内容不含凭据与使用记录。
5. **同意的撤回**：用户可通过关闭「自动答题」、退出登录或卸载扩展，停止进一步的个人信息处理。

本扩展不设置用户账号体系，不要求用户提供超出功能所需的信息，亦不以同意接收无关数据处理作为使用功能的前提。

### 第八条　数据安全

本扩展采用本机存储与按需传输方式，账号凭据与题面仅发送至用户所选服务；配置导出不含凭据与使用记录；运行记录仅驻留内存。用户应自行妥善保管其在第三方服务的账号与密钥，并仅在可信网络环境中使用本扩展。

### 第九条　未成年人

本扩展不主动收集年龄信息。若由未成年人使用，建议在监护人指导下进行，并注意题面与账号信息将发送至用户所选的 AI 服务。

### 第十条　合规、政策更新与联系

本政策依据适用的个人信息保护法律法规制定，并随功能变化保持更新；更新时修改本页生效日期。用户可随时通过提交时提供的隐私政策 URL 查阅最新版本。

如就本政策或个人信息处理提出查询、意见或行使上述权利，请通过以下方式联系发布者：

**联系邮箱：`{{lcwlsb@foxmail.com}}`**

发布者将在合理期限内予以答复。

---

## English Version

### Article 1　Scope and Statement

This Privacy Policy applies to the "Bu Hui Kao Shi" extension for the Microsoft Edge browser (the "Extension"). It describes the categories of personal information processed by the Extension, the purposes and means of processing, retention periods, and the controls and access available to users. This Policy does not apply to third-party AI services selected by the user, nor to the Microsoft Edge browser itself; those services and products are governed by their respective privacy policies. This Policy is an independent document and does not adopt the Microsoft Privacy Statement as the policy of the Extension.

The Extension is designed to comply with applicable laws and regulations on the protection of personal information, including the principles of necessity, purpose limitation, data minimisation, transparency, and the safeguarding of user rights.

### Article 2　Single Purpose

The Extension provides a single function: after the user initiates answering or enables automatic answering, it reads the question text and option controls on the current question page, transmits the question content to the AI service selected by the user in Settings, receives the response, validates its format, and fills the answer back into the page controls.

The Extension does not serve advertising, build user profiles, perform behavioural tracking or cross-site identification, conduct statistical analysis or telemetry reporting, sell, rent, or otherwise disclose personal information to unrelated third parties, or use personal information for any purpose unrelated to the function described above.

### Article 3　Categories of Personal Information Processed

**3.1 Account information and credentials**

- KuaiDui AI: mobile number, password, login credential, ticket, and model configuration;
- Dangbei AI: mobile number, SMS verification code, access token, device identifier, and nickname;
- XiaoYuan AI: mobile number, password, SMS verification code, login-state cookies, and device session identifiers;
- Custom API: service address, API key, model, temperature, and prompt.

Such information is used solely to perform login and answering requests to the service selected by the user, and is stored in the extension storage on the user's device or in cookies maintained by the browser for the relevant site. It is not transmitted to the developer or to any third-party server other than the corresponding service.

**3.2 Page content and browsing-related data**

This includes the question text, options and answers on the current question page, text obtained through local OCR from images within a framed region, together with the page address, site identifier, question-region selectors, element structure paths, viewport-percentage rectangles, wizard templates, next-question button selectors, and URL matching rules. Such data is used for question extraction, prompt assembly, answer validation, and control-level filling, and is stored locally on a per-site basis for reuse. OCR is performed offline within the Extension; images are not uploaded.

**3.3 Operational records**

The run log, each raw model response, the answer list, and the fill results exist in memory only while the side panel is open. They are not written to local storage and are not included in configuration exports; they are cleared when the panel is closed or when the user selects "Clear".

**3.4 Protocol identifiers**

To complete request signing and device sessions for the respective services, the Extension generates anonymous identifiers on the fly (such as deviceId, YFD_U, sid, androidId, nativeId, oaid, and trace id), as well as signing parameters, timestamps, and request headers. These identifiers are not derived from real device information and are not used to identify users across sites.

The Extension does not collect categories of personal information unrelated to its function, including location, contacts, health, financial, or biometric data.

### Article 4　Use, Storage, and Retention

Personal information is collected and used only to the extent necessary to deliver the function described in Article 2, and in accordance with purpose limitation and data minimisation. All configuration data, login state, and question-related configuration are stored locally on the user's device and are not routed through any server operated by the developer.

Retention periods: configuration data is retained until deleted by the user or until the Extension is uninstalled; login state is retained in accordance with the session validity of the relevant service; operational records are retained only until the side panel is closed or cleared by the user. Upon uninstallation, the browser removes the corresponding data from local extension storage.

The Extension does not aggregate or anonymise collected data for further use, and does not supply data to analytics services, advertising networks, or data brokers.

### Article 5　Third-Party Services and Disclosure

Question content and answers are transmitted only to the service actively selected by the user in Settings:

| Service | Relevant domains | Purpose |
|---|---|---|
| XiaoYuan AI | `xyks.yuanfudao.com`, `ape-api.yuanfudao.com` | Login, SMS code, device session, and chat |
| Dangbei AI | `ai-api.dangbei.net`, `ai.dangbei.com` | Login, conversation, and chat |
| Aliyun CAPTCHA | `o.alicdn.com`, `*.aliyuncs.com` | Security verification before Dangbei AI SMS code |
| KuaiDui AI | KuaiDui AI service domains | Login and chat |
| Custom API | Address entered by the user | Chat requests in OpenAI-compatible format |

Each service handles the data it receives in accordance with its own privacy policy. The Extension does not control the retention periods or subsequent processing of those services. Users may switch services or sign out in Settings to stop sending data to a given service.

Other than the services actively selected by the user, the Extension discloses no personal information to any server or third party. Configuration export uses a whitelist containing only question regions, wizard templates, and next-question button configuration; it contains no accounts, tickets, keys, or API keys, and no answering or usage records.

### Article 6　Permissions and Necessity

| Permission | Purpose |
|---|---|
| `storage` | Store settings, login state, question regions, and templates locally |
| `cookies` | Read and clear device-session cookies issued by third-party services |
| `scripting` | Inject question extraction, scanning, and filling scripts into question pages |
| `activeTab` | Access the current tab upon an explicit user action |
| `tabs` | Identify the current question page address to match saved per-site configuration |
| `sidePanel` | Display the extension side panel |
| `offscreen` | Host the local OCR engine |
| `contextMenus` | Provide a context-menu entry |
| `declarativeNetRequest` | Set request headers required by service protocols and permit the verification container |
| `*://*/*` host permission | Extract questions and fill answers on any question page opened by the user |

The Extension requests only permissions necessary for the function described above and does not download or execute remote code. Users may review, disable, or remove permissions through the extension management page of Microsoft Edge.

### Article 7　User Controls, Access, and Deletion

Users have the following controls over personal information processed by the Extension:

1. **Access and review**: Current service configuration, mobile number, model, and login status are visible in Settings; question regions, templates, and next-question button configuration are visible in the panel; operational records are visible on the log page.
2. **Correction and modification**: Users may modify service configuration, switch AI services, disable or delete question regions and templates, adjust ordering, and clear lists at any time.
3. **Deletion and sign-out**: Users may sign out, clear account data, and clear the run log, raw model responses, answer list, and fill results. Uninstalling the Extension removes configuration and login state from local extension storage; cookies issued by third-party services may be cleared through the site data settings of Microsoft Edge.
4. **Export**: Configuration export contains whitelisted fields only. Users decide whether to export, and exports contain no credentials or usage records.
5. **Withdrawal of consent**: Users may discontinue further processing by disabling automatic answering, signing out, or uninstalling the Extension.

The Extension does not operate a user account system, does not require information beyond what is necessary for its function, and does not condition use of the function on consent to unrelated data processing.

### Article 8　Data Security

The Extension relies on local storage and on-demand transmission. Account credentials and question content are sent only to the service selected by the user; configuration exports contain no credentials or usage records; operational records reside in memory only. Users are advised to safeguard their accounts and keys for third-party services and to use the Extension in a trusted network environment.

### Article 9　Children

The Extension does not actively collect age information. Where the Extension is used by a minor, use under the guidance of a guardian is recommended, with attention to the fact that question content and account information will be transmitted to the AI service selected by the user.

### Article 10　Compliance, Updates, and Contact

This Policy is established in accordance with applicable personal information protection laws and regulations and is kept up to date as functionality changes; the effective date on this page is amended upon update. Users may review the current version at any time through the privacy policy URL provided at submission.

For enquiries, comments, or the exercise of the rights described above, please contact the publisher at:

**Contact email: `{{lcwlsb@foxmail.com}}`**

The publisher will respond within a reasonable period.

---