# Merging and Resolving Conflicts via CLI
You can access the general git tutorial [here](https://github.com/bounswe/bounswe2024group11/wiki/Git-Tutorial)
## Merging Branches
Follow these steps to merge branches using the command line.

### 1. Fetch and Pull Latest Changes
Before merging, ensure your local repository is up-to-date:

```bash
git fetch origin
git pull origin target-branch
```

Replace `target-branch` with the branch you're merging into (e.g., `main`).

### 2. Attempt the Merge
Merge the source branch (e.g., `feature-branch`) into the target branch:

```bash
git checkout target-branch
git merge feature-branch
```

If conflicts occur, Git will stop the merge and display messages like:

```
CONFLICT (content): Merge conflict in <file>
Automatic merge failed; fix conflicts and then commit the result.
```

## Resolving Conflicts
If conflicts arise during a merge, follow these steps to resolve them.

### 1. Identify Conflicts
List all files with conflicts:

```bash
git status
```

Files with conflicts will be marked as `both modified`.

### 2. Open and Resolve Conflicts
Open each conflicted file in your preferred text editor (e.g., VSCode, Vim, Nano). Locate conflict markers:

```
<<<<<<< HEAD
// Changes from the current branch
=======
// Changes from the merging branch
>>>>>>> feature-branch
```

Decide which changes to keep, modify, or combine. After resolving the conflict, remove the conflict markers (`<<<<<<<`, `=======`, and `>>>>>>>`).

### 3. Mark the File as Resolved
After resolving conflicts in a file, mark it as resolved:

```bash
git add <file>
```

Repeat this step for each conflicted file.

### 4. Complete the Merge
Once all conflicts are resolved and staged:

```bash
git commit
```

Git may pre-fill a merge commit message. Edit it if necessary, or accept the default message.

## Additional Commands and Tips

### Push Changes
After resolving the merge, push the changes to the remote repository:

```bash
git push origin target-branch
```

### Abort the Merge
If you want to cancel the merge and return to the previous state:

```bash
git merge --abort
```

### Use a Merge Tool
For complex conflicts, use a visual merge tool:

```bash
git mergetool
```

This opens a graphical or text-based conflict resolution tool, depending on your setup.

### Verify Changes
After resolving conflicts and completing the merge, test the merged code to ensure it works as expected.