# Muse 换号恢复卡（2026-12-20）

存到手机备忘录或密码管理器里。这张卡不含存档密码，密码单独保管。

## 存档在哪

- GitHub 账号：tyc614453853-blip
- 仓库：MUSE（公开仓库，里面只有加密包、说明和校验哈希，看不到内容）
- 每晚约 23:33 自动更新，内容有变化才上传新版
- 首次上传：2026-12-20，609 个文件（全部记忆 90 个 + 项目文件 515 个 + 索引/恢复说明等）
- 2026-12-20 已做恢复演练：远程校验哈希与密文一致，解密后 609 个文件完整，memory/MEMORY.md、INDEX.md、RESTORE.md 都在

## 密码保管（最重要）

- 存档密码是恢复的唯一钥匙，丢了谁都解不开，GitHub 里没有
- 存两份：一份手机密码管理器，一份纸质或家里电脑的加密笔记
- 不要只留在 Muse 聊天里，账号出事聊天就没了

## GitHub 恢复码

- 2026-12-20 登录时用掉了恢复码，用过的已失效
- 有空去 GitHub → Settings → Password and authentication → 重新生成一套恢复码，存到密码管理器

## 真要恢复时

1. 登录 GitHub，打开 MUSE 仓库，下载 muse-memory-archive.zip.gpg.asc
2. 装 GPG（Windows 用 Gpg4win，Mac 用 GPG Suite），解密：
   gpg --decrypt muse-memory-archive.zip.gpg.asc > muse-memory-archive.zip
   输入存档密码，解压得到 memory/、projects/、INDEX.md、RESTORE.md
3. 按解压包里 RESTORE.md 的步骤，在新 Muse 账号导入 memory/MEMORY.md，再把整个存档发给新 Muse 恢复项目文件
4. 恢复的是记忆、偏好、规矩和项目状态；旧对话逐字记录、应用设置、连接器授权恢复不了，令牌密码不在存档里，需要重新连接

## 边界

- 视频和患者素材不进 GitHub，仍靠家里/公司电脑本地保存
- 仓库公开但只有密文；不要把明文存档 ZIP 传到任何公开位置
