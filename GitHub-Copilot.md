### VSCode 1.97～

* Copilot Edits (GA)
  * 
* NES (Preview) `Github › Copilot › Next Edit Suggestions: Enabled`
  * 賢い次の修正提案


### VSCode 1.97～ insider

* Vision (Preview)
  * 画像貼り付けでinput可 (2024年末に拡張でリリースされていたもののVSCode組み込み版？)
* Copilot Agent mode (Preview) 
  * 対話型。不足情報があれば質問してくる。コード修正のみのdevin的な。


### Coding Agent with MCP

- [組み込み GitHub MCP サーバーのカスタマイズ](https://docs.github.com/ja/copilot/how-tos/use-copilot-agents/coding-agent/extend-coding-agent-with-mcp#%E7%B5%84%E3%81%BF%E8%BE%BC%E3%81%BF-github-mcp-%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BC%E3%81%AE%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%9E%E3%82%A4%E3%82%BA)

- https://github.com/github/github-mcp-server/blob/main/docs/remote-server.md

```json
{ "mcpServers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/x/all",
      "tools": ["context","repos","issues","pull_requests","copilot","copilot_spaces"],
      "headers": {
        "X-MCP-Toolsets": "context,repos,issues,pull_requests,copilot,copilot_spaces",
        "Authorization": "Bearer $COPILOT_MCP_GITHUB_PERSONAL_ACCESS_TOKEN",
        "X-MCP-Readonly": "true"
      }
    }
} }
```