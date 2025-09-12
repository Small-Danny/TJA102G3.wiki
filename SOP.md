# 團隊 Git 標準作業流程 (SOP)_Eclipse

# **001_Eclipse EGit 圖形化與指令整合實作手冊**

## **綱要/目標**

本文件旨在提供一份標準化(SOP)的 Git 版本控制流程，內容涵蓋在 Eclipse IDE 中使用 EGit 圖形化介面，並對照等效的 Git Command Line (指令) 操作。目標是讓團隊成員，無論習慣使用 GUI 還是 CLI，都能理解並遵循團隊協作規範，從建立專案、版本提交、分支管理、到程式碼合併，完成一個完整的開發循環。

## **素材 (軟硬體)**

- **IDE:** Eclipse IDE for Enterprise Java and Web Developers (已內建 EGit 插件)
- **版本控制系統:** Git (需在本地端安裝)
- **專案管理工具:** Apache Maven
- **遠端程式碼託管平台:** GitHub (本文件以此為例)

## **預計流程**

1. **專案主導者 (Leader)**：於 GitHub 建立遠端儲存庫 (Repository) 並邀請成員。
2. **專案主導者 (Leader)**：在本地端 Eclipse 建立 Maven 專案，完成初始化設定 (web.xml, pom.xml)。
3. **專案主導者 (Leader)**：建立 .gitignore 忽略檔，將專案初始化為 Git 本地儲存庫，並完成首次提交 (Initial Commit) 與推送 (Push)。
4. **團隊成員 (Member)**：從 Eclipse 中複製 (Clone) 遠端儲存庫至個人本地端。
5. **日常開發週期**：
    - 建立個人開發分支 (Feature Branch)。
    - 修改程式碼、暫存 (Stage) 與提交 (Commit)。
    - 將個人分支推送 (Push) 至遠端。
6. **團隊協作週期**：
    - 在 GitHub 上發起合併請求 (Pull Request, PR)。
    - 團隊進行程式碼審核 (Code Review)。
    - 專案主導者確認無誤後，合併 (Merge) 分支至主幹 (master / main)。
7. **同步更新**：團隊成員將遠端主幹的最新版本同步回自己的本地儲存庫。

## **實作流程**

### **1. 專案主導者：建立遠端儲存庫與本地專案**

### **步驟 1.1：建立 GitHub 遠端儲存庫**

**圖形化介面操作 (GitHub 網站):**

1. 登入 GitHub，點擊右上角 [+號]，點 New repository。

![image.png](%E5%9C%98%E9%9A%8A%20Git%20%E6%A8%99%E6%BA%96%E4%BD%9C%E6%A5%AD%E6%B5%81%E7%A8%8B%20(SOP)_Eclipse%2026c7f1b7104c806daf1ae99ea34347b9/image.png)

1. 填寫儲存庫名稱，選擇 Private (私有)。
2. 點擊 Create repository。
3. 進入儲存庫的 Settings ->> Collaborators，邀請團隊成員，需輸入對方 GitID，右上角投像名稱。

![image.png](%E5%9C%98%E9%9A%8A%20Git%20%E6%A8%99%E6%BA%96%E4%BD%9C%E6%A5%AD%E6%B5%81%E7%A8%8B%20(SOP)_Eclipse%2026c7f1b7104c806daf1ae99ea34347b9/image%201.png)

### **步驟 1.2：在 Eclipse 建立 Maven 專案**

**圖形化介面操作 (Eclipse):**

1. File -> New -> Maven Project。
2. 篩選器 (Filter) 輸入 `org.apache.maven.archetypes:maven-archetype-webapp` (版本 1.4 或以上)。
3. 填寫 Group Id (例如: com.tibame) 和 Artifact Id (例如: TJA102G3)。
4. finish後會開始跑Console，看到Y:要按enter，在src/main/建立java資料夾
5. 完成建立後，依據專案需求修改 web.xml(6.0) 與 pom.xml(java版本)。
6. 修改過pom.xml檔都需要更新，專案右鍵 => maven => update project

> **📸 截圖位置**
> 

> 【請在此處放入您的截圖：Eclipse 建立 Maven 專案的設定畫面】
> 

**程式碼：web.xml (v6.0)**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns="[https://jakarta.ee/xml/ns/jakartaee](https://jakarta.ee/xml/ns/jakartaee)"
    xmlns:xsi="[http://www.w3.org/2001/XMLSchema-instance](http://www.w3.org/2001/XMLSchema-instance)"
    xsi:schemaLocation="[https://jakarta.ee/xml/ns/jakartaee](https://jakarta.ee/xml/ns/jakartaee) [https://jakarta.ee/xml/ns/jakartaee/web-app_6_0.xsd](https://jakarta.ee/xml/ns/jakartaee/web-app_6_0.xsd)"
    version="6.0">
    <welcome-file-list>
        <welcome-file>index.html</welcome-file>
        <welcome-file>index.jsp</welcome-file>
    </welcome-file-list>
</web-app>
```

**程式碼：pom.xml (添加 dependencies)**

```xml
<properties>
    <maven.compiler.source>17</maven.compiler.source>
    <[maven.compiler.target](http://maven.compiler.target)>17</[maven.compiler.target](http://maven.compiler.target)>
</properties>

<dependencies>
    <!-- MySQL Connector -->
    <dependency>
        <groupId>com.mysql</groupId>
        <artifactId>mysql-connector-j</artifactId>
        <version>8.0.33</version>
    </dependency>
    
    <!-- Hibernate Core -->
    <dependency>
        <groupId>org.hibernate.orm</groupId>
        <artifactId>hibernate-core</artifactId>
        <version>[6.5.3.Final](http://6.5.3.Final)</version>
    </dependency>
    
    <!-- Servlet API -->
    <dependency>
        <groupId>jakarta.servlet</groupId>
        <artifactId>jakarta.servlet-api</artifactId>
        <version>6.0.0</version>
        <scope>provided</scope>
    </dependency>
    
    <!-- JSTL API -->
    <dependency>
        <groupId>jakarta.servlet.jsp.jstl</groupId>
        <artifactId>jakarta.servlet.jsp.jstl-api</artifactId>
        <version>3.0.0</version>
    </dependency>
    <dependency>
        <groupId>org.glassfish.web</groupId>
        <artifactId>jakarta.servlet.jsp.jstl</artifactId>
        <version>3.0.1</version>
    </dependency>
</dependencies>
```

> **⚠️ 注意**
> 

> 修改 pom.xml 後，務必在專案上按右鍵 -> Maven -> Update Project 來更新專案設定。
> 

### **2. 專案主導者：初始化本地 Git 儲存庫**

### **步驟 2.1：設定 .gitignore 忽略檔**

在專案根目錄下建立一個名為 `.gitignore` 的檔案，貼上以下內容，確保 IDE 和編譯產生的暫存檔不會被納入版控。

**程式碼：.gitignore**

```
# Compiled class file
*.class

# Log file
*.log

# BlueJ files
*.ctxt

# Mobile Tools for Java (J2ME)
.mtj.tmp/

# Package Files #
*.jar
*.war
*.ear
target/
build/

# Maven
.mvn/
mvnw
mvnw.cmd
dependency-reduced-pom.xml

# Eclipse
.project
.classpath
.settings/
bin/

# VS Code
.vscode/

# System
.DS_Store
Thumbs.db
```

### **步驟 2.2：初始化 Git 並進行首次提交**

**圖形化介面操作 (Eclipse EGit):**

1. 在專案上按右鍵 -> Team -> Share Project... -> Git -> Create... -> 勾選專案並 Finish。
2. 打開 Window -> Show View -> Other... -> Git -> Git Staging 視窗。
3. 將所有變更的檔案從 Unstaged Changes 拖曳或按 + 到 Staged Changes。
4. 在 Commit Message 欄位輸入 `Initial commit`。
5. 點擊 Commit (先不要 Push)。

![image.png](%E5%9C%98%E9%9A%8A%20Git%20%E6%A8%99%E6%BA%96%E4%BD%9C%E6%A5%AD%E6%B5%81%E7%A8%8B%20(SOP)_Eclipse%2026c7f1b7104c806daf1ae99ea34347b9/image%202.png)

**對應 Git 指令 (Command Line):**

```bash
# 進入專案根目錄
cd /path/to/your/project

# 1. 初始化 Git 儲存庫
git init

# 2. 將所有檔案加入暫存區
git add .

# 3. 提交變更
git commit -m "Initial commit"
```

### **步驟 2.3：連接遠端並推送**

**圖形化介面操作 (Eclipse EGit):**

1. 在專案上按右鍵 -> Team -> Push to Upstream 或 Remote -> Push...
2. 在 URI 欄位貼上 GitHub 儲存庫的 HTTPS URL。
3. 填寫您的 GitHub 使用者名稱和個人存取權杖 (Personal Access Token) 作為密碼。
4. team => apply
5. 勾選 Store in Secure Store 以便記憶密碼。
6. 點擊 Preview -> Push 完成推送。勾起來後會問你要不要設密碼提示，可以不要理他

![image.png](%E5%9C%98%E9%9A%8A%20Git%20%E6%A8%99%E6%BA%96%E4%BD%9C%E6%A5%AD%E6%B5%81%E7%A8%8B%20(SOP)_Eclipse%2026c7f1b7104c806daf1ae99ea34347b9/image%203.png)

![image.png](%E5%9C%98%E9%9A%8A%20Git%20%E6%A8%99%E6%BA%96%E4%BD%9C%E6%A5%AD%E6%B5%81%E7%A8%8B%20(SOP)_Eclipse%2026c7f1b7104c806daf1ae99ea34347b9/image%204.png)

**對應 Git 指令 (Command Line):**

```bash
# 1. 將本地儲存庫與遠端儲存庫建立連結 (只需做一次)
# 將 <Your-GitHub-Repo-URL> 換成你的網址
git remote add origin <Your-GitHub-Repo-URL>

# 2. 推送 main/master 分支至遠端，並設定為預設追蹤分支
git push -u origin master
```

### **3. 團隊成員：複製 (Clone) 專案**

**圖形化介面操作 (Eclipse EGit):**

1. 打開 Eclipse，選擇 File -> Import... -> Git -> Projects from Git (with smart import)。

![image.png](%E5%9C%98%E9%9A%8A%20Git%20%E6%A8%99%E6%BA%96%E4%BD%9C%E6%A5%AD%E6%B5%81%E7%A8%8B%20(SOP)_Eclipse%2026c7f1b7104c806daf1ae99ea34347b9/image%205.png)

1. 選擇 Clone URI。
2. 貼上 GitHub 儲存庫的 URL，填入帳號密碼 (權杖)。
3. 選擇要 clone 的分支 (通常是 master 或 main)。
4. 選擇本地存放路徑，完成後 Eclipse 會自動將其匯入為 Maven 專案。

![image.png](%E5%9C%98%E9%9A%8A%20Git%20%E6%A8%99%E6%BA%96%E4%BD%9C%E6%A5%AD%E6%B5%81%E7%A8%8B%20(SOP)_Eclipse%2026c7f1b7104c806daf1ae99ea34347b9/image%206.png)

```bash
# 前往您想存放專案的工作區資料夾
cd /path/to/your/workspace

# 執行 clone 指令
git clone <Your-GitHub-Repo-URL>
```

### **4. 日常開發：建立分支、提交與推送**

### **步驟 4.1：建立個人開發分支**

**圖形化介面操作 (Eclipse EGit):**

1. 在專案上按右鍵 -> Team -> Switch To -> New Branch...。
2. 輸入分支名稱 (例如: feature/user-login 或直接用你的名字 your-name)。
3. 點擊 Finish。Eclipse 會自動建立並切換到新分支。
4. 輸入名字，讓人知道你分支是誰，簡單好看

![image.png](%E5%9C%98%E9%9A%8A%20Git%20%E6%A8%99%E6%BA%96%E4%BD%9C%E6%A5%AD%E6%B5%81%E7%A8%8B%20(SOP)_Eclipse%2026c7f1b7104c806daf1ae99ea34347b9/image%207.png)

**對應 Git 指令 (Command Line):**

```bash
# 建立並直接切換到新分支
git checkout -b feature/user-login
```

### **步驟 4.2：提交與推送**

完成程式碼修改後，重複 步驟 2.2 的提交操作，然後將分支推送到遠端。

**圖形化介面操作 (Eclipse EGit):**

1. 在 Git Staging 視窗中完成 add 和 commit。
2. 在專案上按右鍵 -> Team -> Push Branch...，依照提示完成推送。

**對應 Git 指令 (Command Line):**

```bash
git add .
git commit -m "feat: 完成使用者登入功能"
git push -u origin feature/user-login
```

### **5. 團隊協作：合併請求 (Pull Request) 與同步**

### **步驟 5.1：建立合併請求 (PR)**

**圖形化介面操作 (GitHub 網站):**

1. 將分支推送到 GitHub 後，頁面會出現提示，點擊 Compare & pull request。

![image.png](%E5%9C%98%E9%9A%8A%20Git%20%E6%A8%99%E6%BA%96%E4%BD%9C%E6%A5%AD%E6%B5%81%E7%A8%8B%20(SOP)_Eclipse%2026c7f1b7104c806daf1ae99ea34347b9/image%208.png)

1. 確認 base 分支是 master，compare 是你的開發分支。
2. 填寫標題和說明，指派審核人員 (Reviewers)。
3. 點擊 Create pull request。
4. 會出現PR通知

![image.png](%E5%9C%98%E9%9A%8A%20Git%20%E6%A8%99%E6%BA%96%E4%BD%9C%E6%A5%AD%E6%B5%81%E7%A8%8B%20(SOP)_Eclipse%2026c7f1b7104c806daf1ae99ea34347b9/image%209.png)

### **步驟 5.2：審核與合併**

**圖形化介面操作 (GitHub 網站):**

1. 審核人員檢視程式碼，若無問題則點擊 Merge pull request。
2. 確認合併。

![image.png](%E5%9C%98%E9%9A%8A%20Git%20%E6%A8%99%E6%BA%96%E4%BD%9C%E6%A5%AD%E6%B5%81%E7%A8%8B%20(SOP)_Eclipse%2026c7f1b7104c806daf1ae99ea34347b9/image%2010.png)

### **步驟 5.3：同步遠端主幹至本地**

當 master 分支有更新後，所有成員都應將本地 master 同步至最新狀態。

**圖形化介面操作 (Eclipse EGit):**

1. 切換回 master 分支 (Team -> Switch To -> master)。
2. 在專案上按右鍵 -> Team -> Pull。
3. 在跳出視窗中，**勾選 Rebase 選項**，然後 Finish。這會讓你的提交歷史保持線性，更加整潔。

![image.png](%E5%9C%98%E9%9A%8A%20Git%20%E6%A8%99%E6%BA%96%E4%BD%9C%E6%A5%AD%E6%B5%81%E7%A8%8B%20(SOP)_Eclipse%2026c7f1b7104c806daf1ae99ea34347b9/image%2011.png)

**對應 Git 指令 (Command Line):**

```bash
# 1. 切換回 master 分支
git checkout master

# 2. 拉取遠端 master 的更新，並將本地尚未推送的提交以 rebase 方式疊加上去
git pull --rebase origin master
```

## **故障排除**

### **問題：不小心將 .project 或 .classpath 等不該追蹤的檔案 commit 上去了**

**原因**: 在首次 commit 前，.gitignore 檔案尚未建立或設定不完整。

**解決流程 (Command Line):**

1. 執行以下指令，告訴 Git "不要再追蹤這個檔案了"，但保留本地實體檔案。

```bash
git rm --cached .project
git rm --cached .classpath
# 如果是整個資料夾，例如 .settings
git rm --cached -r .settings
```

1. 確認 .gitignore 中已經包含了這些檔案或資料夾的忽略規則。
2. 正常執行 add 和 commit，提交這次 "刪除追蹤" 的動作。

```bash
git add .
git commit -m "chore: Stop tracking IDE setting files"
```

1. 最後推送到遠端。

```bash
git push
```

## **參考資料**

- **Pro Git book (繁體中文):** [https://git-scm.com/book/zh-tw/v2](https://git-scm.com/book/zh-tw/v2)
- **Eclipse EGit User Guide:** [https://wiki.eclipse.org/EGit/User_Guide](https://wiki.eclipse.org/EGit/User_Guide)
- **Atlassian Git Tutorial:** [https://www.atlassian.com/git/tutorials](https://www.atlassian.com/git/tutorials)