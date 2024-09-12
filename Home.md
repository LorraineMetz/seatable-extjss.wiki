# 基础用法





# `exec`函数
## 函数说明

## 使用示例
### 1. 在如下表格中，将性别列为空的行，使用身份证号码第17位计算性别，并填入
![图片](https://github.com/user-attachments/assets/5a82e6cd-94d6-4f86-8fa0-6f6a50c89c29)

### 2. 代码示例
```js
rows(r=>!r['性别']).column('性别').exec(r=>{
  var c17 = parseInt(r['身份证号码'].substr(16,1));
  return c17 % 2 == 0? '女': '男';
})
```