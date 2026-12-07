# PrivyBlog — update channel (distribution only)

This is the **public update channel** for the PrivyBlog WordPress plugin. Each GitHub
Release here carries the built `privyblog.zip`, so any site running PrivyBlog sees
“Update available” on its Plugins screen and can update in one click — no token or
`wp-config.php` edit required.

- **Source code lives in a separate, private repository** and is not published here.
- Releases are produced automatically by the source repo's release workflow.
- This repo takes no issues or pull requests; it only distributes release builds.

PrivyBlog is an internal, bring-your-own-key tool: it ships with **no** API keys. Every
site uses its own Anthropic key, set on that site (never bundled in the plugin).
