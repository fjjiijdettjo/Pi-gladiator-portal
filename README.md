name: Gladiator AI Agent
on:
  push:
    branches: [ "رئيسي" ]
  workflow_dispatch:

jobs:
  victory-deploy:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - uses: actions/checkout@v3
      - name: Organize for Pi Compliance
        run: |
          # نقل الملف للجذر لضمان عمل الاستضافة
          cp index.html index.html || echo "File already in place"
      - name: Auto-Commit
        run: |
          git config --global user.name "Gladiator-Agent"
          git config --global user.email "agent@gladiator.victory"
          git add .
          git commit -m "Agent: Sync for Pi Hosting" || echo "No changes"
          git push
