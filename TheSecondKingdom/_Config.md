# ⚙️ _Config — 王国全局配置
> 迁移时只需修改本文件中的 VAULT_ROOT，无需改动任何其他协议文件。
> AI发现路径不对时会自动触发，所以你不用管，人类👻

---

## 📁 路径配置

```
VAULT_ROOT = D:\ObsidianVaults\TheSecondKingdom
```

---

## 📖 Bureau 使用说明

所有 Bureau 在 Session Start Protocol 的 **Step 0** 读取本文件，获取 `VAULT_ROOT`。
后续所有路径均以 `$VAULT_ROOT\` 为前缀构建，例如：

```powershell
$VAULT_ROOT = "D:\ObsidianVaults\TheSecondKingdom"
Get-Content "$VAULT_ROOT\_Interrupt.md" -Encoding UTF8
```

### 迁移步骤（换电脑时）
1. 将整个 Vault 目录复制到新路径
2. 打开本文件，修改 `VAULT_ROOT = ...` 这一行
3. 完成。无需改动任何其他文件。
