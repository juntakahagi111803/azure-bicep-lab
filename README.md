# Azure Bicep Lab

Azure Bicep learning repository.

# Validate
az bicep build --file main.bicep

# What-If
az deployment group what-if ...

# Deploy
az deployment group create ...

## git 
gh auth status

git add .
git push -u origin main
git push origin main
git commit -m "Readme.md更新"
git log

# ブランチ作成
git switch -c feature/test

# ブランチ切り替え削除
git checkout main

git fetch --prune

git branch -r

git branch -d feature/test

git branch -D feature/test
