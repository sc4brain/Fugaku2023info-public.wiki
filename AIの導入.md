Step 5: npm および OpenAI Codex のインストール
# 1. npmのインストール（ログインノード用 target=x86_64）
spack install npm target=x86_64
# 2. npmのロード
spack load npm target=x86_64
# 3. インストール先のプレフィックス確認
npm config get prefix
# 4. Codexの導入
npm install -g @openai/codex