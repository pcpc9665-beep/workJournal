
1 Runtime environment

| Environment  | Primary use case                                         | Global Object     | Key built-in Capabilities                                                        |
|--------------|----------------------------------------------------------|-------------------|----------------------------------------------------------------------------------|
| Web browsers | Client side web apps<br>(Chrome,safari,Firefox)          | Window            | DOM manipulation(document),fetch,<br>localStorage,User events                    |
| Node.js      | Server-side backends,APIs,CLI tools                      | global            | File system access(fs),<br>networking(http),OS processes(process.env)            |
| Deno         | Secure server side apps and scripting                    | window/globalThis | Built-in TypeScript support,<br>permission-based security,<br>standard web APIs  |
| Bun          | High-speed server-side apps and tooling                  | globalThis        | Fast startup times,built in bundler,<br>test runner,and node.js compatibility    |
| Edge/workers | Serverless functions(cloudflare workers,<br>Web workers) | self              | Lightweight execution,background threading,<br>low-latency network routing.      |
2 Lexical Environment
3 Deployment Environment
