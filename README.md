<p align="center">
  <a href="./README.en.md">English</a> &nbsp;·&nbsp; <strong>简体中文</strong> &nbsp;·&nbsp; <a href="./README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp; <a href="./README.ja.md">日本語</a> &nbsp;·&nbsp; <a href="./README.ko.md">한국어</a><br>
  <a href="./README.es.md">Español</a> &nbsp;·&nbsp; <a href="./README.fr.md">Français</a> &nbsp;·&nbsp; <a href="./README.de.md">Deutsch</a> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="./README.pt-BR.md">Português</a>
</p>

# Antigravity ACP bridge

一个兼容 OpenAI Responses 的客户端与现有 Google Antigravity ACP 安装之间的本地适配器。它是一个独立项目，并非 Google 或 OpenAI 的官方产品。你需要提供上游可执行文件、你自己的授权登录凭证以及本地生成的桥接令牌；本仓库不包含可执行文件、账户凭证、订阅信息或私有配置。

```text
Codex / Responses client -> loopback HTTP bridge -> isolated agy ACP -> upstream
                                  |
                                  +-> client-side tool requests (when enabled)
```

该桥接服务支持流式与非流式响应请求、模型列表、客户端工具调用、图像去重以及上下文压缩。当 ACP 的文本预算被耗尽时，它会优先处理首个任务、最新的用户消息及近期历史记录，并标记被省略的内容。它会拒绝过大的最新用户消息，而不是将其静默丢弃。它还能识别特定的 ACP 中断情况，并可在现有截止时间内重试一次。对于传输较慢的流式请求，它会发出 `response.in_progress` 事件以便兼容客户端保持连接；这些事件并不能保证上游传输进度。

## 安全边界

- HTTP 监听器仅接受回环地址，模型端点需要 bearer token。持有该 token 的其他进程可以使用它。
- 预期的 SHA-512 会锁定配置的 `agy` 可执行文件。哈希只能确认文件是否与给定摘要匹配；在设置之前，请使用可信来源验证可执行文件和摘要。
- ACP 运行时是隔离的；原生 ACP 工具已禁用，权限请求已被取消，原生工具调用更新会中止请求。客户端工具仍可在客户端自身的权限下运行。
- 账户、速率限制、可用性、区域访问权限以及可接受使用情况均由上游提供商决定。本项目无法保证这些事项。

在启用远程访问之前，请查看[安全说明](docs/security.md)以及可选的[SSH与网络设计](docs/ssh-and-network.md)。

## 快速入门

要求：Python 3.9 或更高版本、可正常运行的 Antigravity ACP 可执行文件以及已授权的原生登录。模型 ID 仅在您的上游账号提供时可用。该桥接工具无需任何 Python 包。

1. 验证上游二进制文件，并从可信来源获取其预期的 SHA-512 值。然后创建一个**新的**私有目录（现有路径绝不会被覆盖）：

   ```sh
   python3 bootstrap.py --agy /path/to/verified/agy \
     --sha512 YOUR_VERIFIED_SHA512 --client-version YOUR_CLIENT_VERSION
   ```

在 Windows 上，使用 `py -3` 和 `agy.exe` 的路径，在 PowerShell 中运行相应的命令。要选择新位置，添加 `--root /path/to/new-dir`。该脚本会打印配置路径，但从不打印生成的令牌。

2. 使用该路径验证并启动桥接服务：

   ```sh
   python3 antigravity_acp_bridge.py --config /path/to/new-dir/bridge_config.json --check-only
   python3 antigravity_acp_bridge.py --config /path/to/new-dir/bridge_config.json
   ```

包含空格的引用路径。默认 URL 为 `http://127.0.0.1:18045`；`GET /health` 为未认证访问，而 `/v1/models` 和 `/v1/responses` 则需要 `auth_token.txt` 中的令牌。请保持配置目录私密。

3. 使用 `http://127.0.0.1:18045/v1` 和 bearer 令牌连接 Responses 客户端。一个隔离的 Codex 示例位于 [docs/codex.md](docs/codex.md)。可选的 CC Switch 辅助工具可以修改本地提供商数据；在使用其激活命令之前，请审查并备份您的配置。

## 测试

```sh
python3 -B -m unittest -v test_bootstrap.py test_antigravity_acp_bridge.py
```

测试使用模拟 ACP 可执行文件和回环 HTTP 服务器；无需上游登录。Windows 使用 `py -3 -B -m unittest ...`。可选的路由器守卫在其目录中设有独立的、隔离的测试套件。

## 局限性

该适配器是子集实现，并非完整的 Responses API。模型可用性和 ACP 行为可能会发生变化。图像历史在 20 MiB 预算内去重处理，被省略的图像会在上下文中予以标记。请求体限制为 64 MiB。长文本历史在发送前会被压缩，因此对于较旧的细节，模型可能需要新的摘要或文件引用。内存中的 `previous_response_id` 缓存是进程局部的，重启后不会保留。

上游 ACP 可执行文件及此桥接工具并不附带生产支持承诺。在与现有安装集成之前，请审查更改、保护本地文件并使用独立工作区。
