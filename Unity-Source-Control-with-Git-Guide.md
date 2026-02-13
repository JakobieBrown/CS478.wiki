# 🧭 Unity Project Setup & Collaboration Guide

This guide will walk you through cloning the Unity project from GitHub, setting it up correctly, and collaborating effectively using Git and Visual Studio.

---

## 📑 Quick Reference

* **Repository URL**: ``
* **Unity Editor Version**: TBD

---

## 📚 Index

1. ✅ [Prerequisites](#-prerequisites)
2. 🔗 [Cloning the Repository (Using Visual Studio)](#-1-cloning-the-repository-using-visual-studio)
3. 🔧 [Opening the Project in Unity](#-2-opening-the-project-in-unity)
4. 📦 [Configure Git for Unity](#-3-configure-git-for-unity)
5. 🔄 [Daily Workflow with Visual Studio](#-4-daily-workflow-with-visual-studio)
6. 📌 [Unity Editor Version Policy](#-unity-editor-version-policy)
7. 🗂️ [Branching Strategy](#-branching-strategy)
8. ⚠️ [Scenes & Prefabs Merge Warning](#-scenes--prefabs-merge-warning)
9. 🧪 [Final Notes](#-final-notes)

---

## ✅ Prerequisites

Before you start, make sure you have the following installed:

* [Unity Hub](https://unity.com/download) and the correct Unity editor version
* [Visual Studio](https://visualstudio.microsoft.com/) with the "Game Development with Unity" workload

---

## 🔗 1. Cloning the Repository (Using Visual Studio)

1. Open **Visual Studio**
2. Select `clone a repository`
3. Paste the repository URL:

   ```
	<Repo URL>
   ```
4. Choose a local path for the project  
📁 *By default, this is usually:* C:\Users\YourName\source\repos\<ProjectName>
5. Click **Clone**

📌 *Alternatively, you can use GitHub Desktop or command line to clone and then open the project manually in Unity.*

---

## 🔧 2. Opening the Project in Unity

1. Launch **Unity Hub**
2. Click **Add** and select the folder you just cloned
3. Click on the project to open it

⚠️ If Unity prompts you to upgrade the editor version, **stop** and check if the correct editor version is installed.

---

## 📦 3. Configure Git for Unity

After opening the project for the first time:

* Open `Edit → Project Settings → Version Control`

  * **Mode**: `Visible Meta Files`

These settings ensure Unity assets are tracked properly in Git.

Also, confirm that the `.gitignore` file exists and contains Unity-specific rules. Use the [official Unity .gitignore](https://github.com/github/gitignore/blob/main/Unity.gitignore) if needed.

---

## 🔄 4. Daily Workflow with Visual Studio

### Pulling Latest Changes:

1. Open **Git Changes** (`View → Git Changes`)
2. Click **Pull**

### Committing & Pushing:

1. In **Git Changes**
2. Write a clear commit message
3. Click **Commit All**
4. Click **Push** 

### Best Practices:

* Pull before you open Unity
* Always Branch off `main` when starting new work
* Never commit directly to `main`
* Push only after confirming your changes build and run
* Avoid editing the same scenes or prefabs as others unless discussed first
* Coordinate large changes to avoid merge conflicts

---

## 📌 Unity Editor Version Policy

Unity Editor Version: `6000.1.2f1`

We all must use the **same version** of Unity to avoid project corruption and serialization issues.

### Editor Upgrade Process:

1. Propose upgrade in Discord
2. Each dev tests the new version on a separate branch
3. If stable, we all upgrade at the same time
4. One person updates the project files and commits
5. Update documentation with new editor version

⛔ Never upgrade Unity versions without team consensus.

---

## 🗂️ Branching Strategy

We use a simple branching model:

* `main`: stable, working version
* `feature/your-feature-name`: work on new features or fixes
* `test/editor-upgrade`: for testing new Unity versions

Always create a new branch for features, and submit Pull Requests for review before merging to `main`.

### 🌿 Creating a Branch (in Visual Studio)

1. Open **Git Changes** (`View → Git Changes`)
2. Click **Additional Options** → **New Branch**
3. Name it something like:

   ```
   feature/character-controller
   bugfix/camera-clipping
   test/editor-upgrade
   ```
4. Select the base branch (usually `main`)
4. Make sure "Checkout branch" is checked
6. Click **Create**

Your new branch is now active.

### 📥 Submitting a Pull Request (via GitHub)

1. After committing and pushing your branch:

2. Visit your repository on [GitHub](https://github.com/)
3. You’ll see a banner to create a **Pull Request** – click it
4. Fill in:

   * A short title summarizing the change
   * A description of what you did and anything reviewers should know
5. Set the base branch to `main`
6. Click **Create Pull Request**

Once approved by the team, the branch can be merged into `main`.

---

## ⚠️ Scenes & Prefabs Merge Warning

Unity scenes and prefabs are prone to merge conflicts. To reduce issues:

* Don't work on the same scene/prefab unless absolutely necessary
* Communicate changes ahead of time

---

## 🧪 Final Notes

### Visual Studio Versions May Vary

Depending on your version of Visual Studio:

- You may see **Team Explorer** instead of **Git Changes**
- The Git interface may look slightly different, but the workflow remains the same

If you're unsure where to find Git tools in your version, check:

🔗 [Git with Visual Studio - Microsoft Docs](https://learn.microsoft.com/en-us/visualstudio/version-control/git-with-visual-studio?view=vs-2022)

