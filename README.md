# jizhangben
WPS 表格风格越来越懂你的本地记账工具，数据只存本地。
我用了好几年的 Excel 记流水账，因为习惯了表格，总觉得市面上的记账 App 都太花哨、太重了，而且还得强制注册、上传数据。后来觉得每次手动敲日期和金额太麻烦，就自己写了这个工具。主打一个“双击就能改、一句话就能记”。没有商业团队，没有大数据分析，只有一个认真写出来的本地软件。它现在就是我最常用的记账本，顺手拿出来，看看有没有人需要。
<img width="1280" height="800" alt="1280X1280" src="https://github.com/user-attachments/assets/98718d8e-2d5b-492d-ae7d-a67201c932a3" />
- **表格化记账**：双击单元格直接编辑，像用 Excel 一样顺手
<img width="1280" height="800" alt="1280X12801" src="https://github.com/user-attachments/assets/cc718fe6-e18a-4a75-b7f1-3f9c49093c47" />
- **一句话记账**：输入「晚饭 25 微信」自动识别日期、金额、类别、账户
<img width="1280" height="800" alt="1280X12802" src="https://github.com/user-attachments/assets/76c5a5ac-8d2c-4ecc-8c2c-f456fbcb8e0e" />
- **多账户余额**：微信、支付宝、银行卡、现金，实时显示各自余额
- <img width="1280" height="800" alt="1280X12803" src="https://github.com/user-attachments/assets/9163f8f2-0ebd-4ab0-98f7-055ee6675f09" />
- **月度汇总**：按月统计收支、净值、累计净值，支持按类别展开
- **全量备份**：一键导出 JSON，换电脑/重装系统不丢数据
- **本地优先**：所有数据存本地，不收集任何信息

## 平台

- Windows 10 / 11（64 位）
- 无需安装，双击运行

## 购买

爱发电：https://afdian.com/a/zhuqb21

## 技术栈

- Electron + React + TypeScript + Tailwind CSS
- 数据存储：IndexedDB（本地）
- 打包：electron-builder

## 作者

独立开发者，GitHub: https://github.com/zhuqb21
