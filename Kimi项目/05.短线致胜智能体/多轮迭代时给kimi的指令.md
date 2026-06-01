1. 读取记忆空间中与当前项目相关的记忆条目
2. 读取 GitHub 仓库的 progress.txt / session_log.md
3. 对比代码库当前状态与上会话目标，确认差异
4. 如存在未完成任务，自动延续执行，不重新开发

`SESSION_RECOVERY.md` 放到 GitHub 仓库根目录，规定每次新会话的恢复流程。