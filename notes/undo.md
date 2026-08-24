# 撤销与回退笔记

- `git restore 文件`：丢弃未提交的改动
- `git restore --staged 文件`：把文件移出暂存区（改动还在）
- `git reflog`：查看所有操作记录，误删也能找回
- `git reset --hard 提交号`：回退到某个历史版本（慎用）
