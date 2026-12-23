# @negi_mk39xx 病历原图 GPG 数字签名存证

由于 X (Twitter) 会对上传的图片进行二次压缩与元数据剥离，导致图片二进制数据变化、无法直接对平台展示图校验数字签名，因此将**未压缩原图、完整公钥及数字签名文件**托管于此仓库供公开核验。

## 公钥信息

* **归属账号：** `@negi_mk39xx`
* **完整 40 位 GPG 指纹：** `BEC2 A36E 8D9B 91AD E9B3 2339 DAF8 9AEF 44C1 A25F`

## 文件清单

* `watermarked.jpg`：未压缩的带水印病历原图
* `watermarked.jpg.asc`：针对 `watermarked.jpg` 的独立 GPG 数字签名
* `proof.txt.asc`：包含图片 SHA-256 哈希与本人声明的 GPG 明文签名
* `public_key.asc`：本人完整 GPG 公钥

## 本地验证步骤

下载本仓库全部文件后，在终端执行以下命令即可核验：

```bash
# 1. 导入公钥并核对完整 40 位指纹是否与推特主页一致
gpg --import public_key.asc
gpg --fingerprint BEC2A36E8D9B91ADE9B32339DAF89AEF44C1A25F

# 2. 验证原图与签名文件是否完全匹配（确认未篡改）
gpg --verify watermarked.jpg.asc watermarked.jpg

# 3. 验证明文声明签名，并比对本地图片的 SHA-256 哈希
gpg --verify proof.txt.asc
cat proof.txt.asc
sha256sum watermarked.jpg
```

两项 `gpg --verify` 均返回 `Good signature`，且 `sha256sum` 输出与 `proof.txt.asc` 中的哈希一致，即证明文件完整无篡改且由该私钥持有人签发。

## 图片速览
![image](watermarked.jpg)

## 实时身份核验

如对图片归属仍有疑问，或怀疑他人盗用本仓库文件冒充，可随时在 X 上指定任意一段包含当天日期的随机文本，由本人使用对应私钥现场执行 `gpg --clearsign` 回复核验。
