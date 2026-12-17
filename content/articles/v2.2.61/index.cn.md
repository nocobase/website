### 🐛 修复

- **[client]** 更新了前端流引擎内置的 LiquidJS 模板引擎，修复依赖漏洞 CVE-2026-45618。 ([#12147](https://github.com/nocobase/nocobase/pull/12147))

- **[client-v2]** V2 的链接按钮、事件流跳转、提交成功后跳转、Iframe 和自定义请求的 URL 不再提供加密环境变量选项。链接按钮、事件流跳转和 Iframe 的查询参数也遵循此规则。 ([#12182](https://github.com/nocobase/nocobase/pull/12182))

- **[AI 员工]**
  - 用户只能查看自己的 AI 会话详情以及分配给自己的工作流任务会话详情。 ([#12128](https://github.com/nocobase/nocobase/pull/12128))

  - 更新了 AI 文档搜索引擎及其 XML 解析器，减小了 AI 插件的体积，并保持对 TypeScript 5.1 的兼容。 ([#12185](https://github.com/nocobase/nocobase/pull/12185))

- **[文件管理器]**
  - 腾讯云 COS 存储已升级至 SDK 3.0.0。使用自定义端点时，请配置存储桶专属域名并关闭路径式访问。 ([#12184](https://github.com/nocobase/nocobase/pull/12184))

  - 更新了 S3 存储使用的 AWS SDK，确保流式分片上传正常完成并准确记录文件大小。 ([#12183](https://github.com/nocobase/nocobase/pull/12183))

  - 修复部分扫描版 PDF 预览时文字和图像显示不全的问题。 ([#12133](https://github.com/nocobase/nocobase/pull/12133))

- **[API 文档]** Swagger 文档列表和文档内容现在均受角色的「API 文档」功能权限控制。 ([#12171](https://github.com/nocobase/nocobase/pull/12171))
参考文档：[API 文档](https://docs.nocobase.com/cn/integration/api-doc/)
- **[文件存储：S3 (Pro)]**
  - S3 Pro 存储配置支持选择访问密钥或自动获取 AWS 凭证（支持 IAM 角色）。

  - 更新了 S3 Pro 使用的 AWS SDK，确保流式分片上传正常完成并准确记录文件大小。

