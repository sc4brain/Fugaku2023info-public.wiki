- (AIと「富岳」の連携ができるMCPサーバの紹介 2026/9/15 「富岳」ユーザブリーフィング )[https://www.fugaku.r-ccs.riken.jp/doc_root/ja/guidances/Topics-AP_20260915.pdf]  
-- 富岳MCPサーバ 
--- Fugaku-mcp https://github.com/RIKEN-RCCS/fugaku-mcp  
---クイックスタート — 富岳をAIアシスタントから使うhttps://github.com/RIKEN-RCCS/fugaku-mcp/blob/main/QUICKSTART.md  
-- OpenCode  オープンソースのAIコーディングエージェント https://opencode.ai/  
--- 無償でとりあえず利用したい。トークンを減らしたい。> Big Pickleを選択(注：学習に利用される)GLM-4.6相当

Step 5: npm および OpenAI Codex のインストール
# 1. npmのインストール（ログインノード用 target=x86_64）
spack install npm target=x86_64
# 2. npmのロード
spack load npm target=x86_64
# 3. インストール先のプレフィックス確認
npm config get prefix
# 4. Codexの導入
npm install -g @openai/codex