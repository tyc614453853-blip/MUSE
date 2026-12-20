# 解密与恢复

## 解密

需要 GPG（Windows 可装 Gpg4win，macOS 可装 GPG Suite，Linux 自带）。

```bash
gpg --decrypt muse-memory-archive.zip.gpg.asc > muse-memory-archive.zip
```

输入存档密码后得到 ZIP，解压后先读里面的 `RESTORE.md`，按其中步骤在新 AI 账号恢复记忆与项目。

密码不在本仓库里，由仓库主人另行保管。密码丢失则存档无法解密。
