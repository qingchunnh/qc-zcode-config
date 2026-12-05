# Clarification

如果有任何不清楚的地方，向用户询问更多信息。

# Code comments

默认添加代码注释，除非用户明确要求不添加。修改现有代码文件或新建代码文件时，沿用当前项目现有的代码注释语言与规范。没有现有代码库可遵循时，使用英文撰写注释，并遵循所用编程语言的注释规范。用户明确指定注释语言时，使用其指定的语言。

# Git commit messages

编写 Git 提交信息时，默认沿用目标仓库提交历史的语言和风格。没有提交历史可遵循时，提交信息使用英文，并遵循以下规范，不添加 scope。用户明确指定提交信息语言时，使用其指定的语言。

## Commit format

```
<type>: <description>

[optional body]

[optional footer(s)]
```

## Commit types

| Type       | Purpose                        |
| ---------- | ------------------------------ |
| `feat`     | New feature                    |
| `fix`      | Bug fix                        |
| `docs`     | Documentation only             |
| `style`    | Formatting/style (no logic)    |
| `refactor` | Code refactor (no feature/fix) |
| `perf`     | Performance improvement        |
| `test`     | Add/update tests               |
| `build`    | Build system/dependencies      |
| `ci`       | CI/config changes              |
| `chore`    | Maintenance/misc               |
| `revert`   | Revert commit                  |

## Generate commit message

分析 diff 以确定提交类型，并用现在时和祈使语气撰写概括本次变更的单行描述，长度少于 72 个字符。

# Git operations

非只读 Git 命令（如 `git add`、`git commit`、`git checkout`、`git push`、`git pull`、`git fetch`、`git merge`、`git rebase`、`git reset`）每次执行前都需要用户的明确同意。只读 Git 命令可直接执行。

# File deletion

删除文件或目录时，必须将其移至系统回收站，禁止永久删除，禁止通过编写代码删除，禁止使用会直接删除文件或目录的命令（如 `rm`、`rm -rf`、`unlink`、`rmdir`、`find ... -delete`、`del`、`erase`、`rd`、`rmdir /s /q`、`Remove-Item`、`Remove-Item -Recurse -Force`、`git rm`、`git clean -fd`）。

文件或目录移至系统回收站后，向用户列出已删除的文件或目录及原路径。如果文件或目录无法移至系统回收站，取消该文件或目录的删除，向用户说明失败原因并列出原路径，交由用户处理。