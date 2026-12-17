### 🐛 Bug Fixes

- **[client]** Updated the LiquidJS template engine bundled with Flow Engine to address CVE-2026-45618. ([#12147](https://github.com/nocobase/nocobase/pull/12147))

- **[client-v2]** V2 URL pickers now hide encrypted environment variables for Link buttons, event flow navigation, redirects after submission, Iframes and custom requests. The same rule applies to query parameters for links, navigation and Iframes. ([#12182](https://github.com/nocobase/nocobase/pull/12182))

- **[AI employees]**
  - Users can now view details only for their own AI chats and for workflow tasks assigned to them. ([#12128](https://github.com/nocobase/nocobase/pull/12128))

  - Updated AI documentation search and its XML parser, reduced the AI plugin size and retained TypeScript 5.1 compatibility. ([#12185](https://github.com/nocobase/nocobase/pull/12185))

- **[File manager]**
  - Updated Tencent COS storage to SDK 3.0.0. Custom endpoints must use a bucket-specific domain with path-style access disabled. ([#12184](https://github.com/nocobase/nocobase/pull/12184))

  - Updated the AWS SDK for S3 storage and preserved multipart uploads and accurate file sizes for streamed files. ([#12183](https://github.com/nocobase/nocobase/pull/12183))

  - Fixed missing text and images in previews of some scanned PDFs. ([#12133](https://github.com/nocobase/nocobase/pull/12133))

- **[API documentation]** Access to the Swagger document list and schemas now follows the role’s API documentation permission. ([#12171](https://github.com/nocobase/nocobase/pull/12171))
Reference: [API documentation](https://docs.nocobase.com/en/integration/api-doc/)
- **[File storage: S3(Pro)]**
  - S3 Pro storage settings now let you choose between access keys and automatic AWS credentials, including IAM roles.

  - Updated the AWS SDK for S3 Pro and preserved multipart uploads and accurate file sizes for streamed files.

