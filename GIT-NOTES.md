

---

### 📝 Git 工作流终极笔记 (NotionNext Fork 项目专用)

#### 🔑 核心概念

* **Origin**: **我的**远程仓库 (GitHub 上我自己 Fork 的那个)。
* **Upstream**: **原作者**的远程仓库 (源代码的源头)。
* **Main 分支**: **纯净版**。只用来和 Upstream 保持完全同步，作为参照物和备份。
* **Deploy 分支**: **实战版**。包含 `原作者代码` + `我的私有配置` (config.js 等)。

---

#### 1️⃣ 同步 Main 分支 (重置为纯净状态)

*目标：丢弃本地 Main 的一切，强制和原作者一模一样。*

```bash
# 确保upstream分支存在
# git remote add upstream https://github.com/notionnext-org/NotionNext.git

# 1. 切换战场
git checkout main

# 2. 下载原作者最新代码 (加 --no-tags 防止 Windows 大小写报错)
git fetch upstream --no-tags

# 3. 暴力重置：将本地指针直接指到原作者的最新 commit
git reset --hard upstream/main

# 4. 强制覆盖我的 GitHub 远程仓库 (让云端也变纯净)
git push origin main --force-with-lease

```

---

#### 2️⃣ 更新 Deploy 分支 (日常发布用) ⚠️ **修正重点**

*目标：把原作者的新代码“垫”在我的配置下面，保持历史干净。*

```bash
# 1. 切换战场
git checkout deploy

# 2. 下载原作者最新代码
git fetch upstream --no-tags

# 3. 变基操作 (核心步骤)
# ⚠️ 注意：这里是 rebase upstream/main，因为原作者的更新都在 main 里
# 含义：把我的配置暂时拿起来，塞入原作者的 main 更新，再把我的配置盖上去
git rebase upstream/main

# 4. 如果有冲突 (Conflict)
# -> 打开编辑器解决冲突 -> git add . -> git rebase --continue

# 5. 推送发布
# 因为 rebase 改变了历史，必须用 force
git push origin deploy --force-with-lease

```

---