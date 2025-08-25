# 📝 Git 懶人速查表 (Cheat Sheet)

## 初始化專案
```bash
git init                                 # 初始化新的 Git 專案
git clone <repo_url>                     # 從 GitHub 複製專案

狀態與紀錄
git status                               # 查看目前狀態
git log --oneline --graph --decorate     # 精簡提交紀錄（推薦）
git diff                                 # 查看未提交的變更

新增與提交
git add <file>                           # 加入單一檔案
git add .                                # 加入全部變更
git commit -m "描述這次修改"              # 提交變更

分支操作
git branch                               # 查看所有分支
git checkout -b new-branch               # 建立並切換到新分支
git checkout main                        # 切換回 main 分支
git merge new-branch                     # 將 new-branch 合併到 main

遠端操作
git remote add origin <repo_url>         # 連結 GitHub 遠端專案
git remote -v                            # 查看遠端連結
git push -u origin main                  # 推送本地 main 到 GitHub
git pull origin main                     # 抓取並合併 GitHub 的 main

回溯與還原
git checkout <commit_id> -- <file>       # 還原某檔案到指定提交版本
git reset --hard <commit_id>             # 回到舊版本（⚠️會清掉變更）

# 🔄 Git 工作流程圖 (Workflow)
```mermaid
flowchart LR
1. 你修改檔案後 → `git status` 檢查狀態  
2. 用 `git add .` 把變更放到 **Staging Area**  
3. 用 `git commit -m "訊息"` 把變更存到 **Local Repo**  
4. 最後 `git push` 把變更推上 **GitHub**  

# 🔙 Git 回溯流程圖 (Reset / Checkout / Revert)
```mermaid
flowchart TD
    A[想回到舊版本] --> B{你的需求是什麼?}
    B -->|單純看看舊版本，不改動歷史| C[git checkout <commit_id>]
    C --> D[切換到舊版本狀態，可回 main 分支再切回來]
    B -->|徹底回到舊版本，刪掉之後的 commit| E[git reset --hard <commit_id>]
    E --> F[危險⚠️ 歷史會消失，慎用]
    B -->|保留歷史，但用新 commit 取消某次修改| G[git revert <commit_id>]
    G --> H[會產生一個新的 commit，安全 ✅]

checkout → 暫時切換版本（不動歷史）
reset --hard → 回到舊版本並刪掉後續歷史（⚠️ 危險）
revert → 新增「取消修改」的 commit（安全，推薦）