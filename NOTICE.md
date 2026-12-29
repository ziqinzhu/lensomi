# NOTICE · 素材、商标与模拟边界说明

## 1. 内嵌示例摄影作品素材（不随代码 MIT 授权）

`index.html` 中内嵌了多组用于展示镜头光学与色彩风格的示例摄影图像（以 base64 数据形式随应用分发）：

- **允许的使用方式**：作为 Lensomi 应用的一部分，在本地浏览器或部署站点中原样展示、教学演示与个人学习使用。
- **不随代码 MIT 许可证授权的部分**：上述示例照片素材的著作权归其各自权利人所有，**不包含在代码 MIT License 的再许可范围内**。
- 未经相关权利人许可，**不得从本项目中单独提取这些示例照片用于商业图库售卖、广告印刷、AI 训练数据集转售，或重新打包成其他产品素材出售**。
- 若你希望在自己的项目中使用这些示例照片，请通过 GitHub 仓库 Issue 联系维护者确认授权。

## 2. 商标指代与无背书声明

应用中出现的相机或胶片品牌名称（例如徕卡 Leica、富士 Fujifilm、理光 Ricoh、尼康 Nikon、哈苏 Hasselblad、佳能 Canon、宾得 Pentax、奥林巴斯 Olympus、适马 Sigma、柯达 Kodak 等，如有个别提及）仅用于**指示色彩风格的参考方向与审美特征**（指示性合理使用）：

- 所有相关商标与品牌名称的权利归各自所有者所有。
- **Lensomi 与上述任何相机或胶片制造商均无隶属、合作或官方背书关系**，也不代表这些厂商官方校色文件或官方色彩科学的精确复刻。

## 3. 风格化模拟与实拍的边界

- Lensomi 通过几何光学模型与风格化色彩映射模拟视角、景深、虚化与色彩倾向，服务于摄影学习与直觉理解。
- **不保证与任何具体镜头、机身或胶片的实际拍摄结果百分百一致。** 实际成像受镜头个体差异、光学结构、镀膜、传感器响应、光源光谱、白平衡、后期处理等多种因素影响。
- 本工具输出的模拟画面不构成器材选购的绝对评测结论，亦不构成任何投资或专业商业摄影的交付标准。

## 4. 许可证适用范围与第三方开源组件归属

- 根目录 `LICENSE` 中的 MIT 许可证适用于 Lensomi 的软件代码（HTML / CSS / JavaScript 逻辑）与文档本身；内嵌示例照片素材按上文第 1 条单独保留权利。
- 二维码生成库：[`qrcode-generator`](https://github.com/kazuhikoarase/qrcode-generator)（v1.4.4，已内嵌于 `index.html`）
  - 上游地址：https://github.com/kazuhikoarase/qrcode-generator
  - 许可证：MIT License，完整许可文本与版权声明如下：

```text
MIT License

Copyright (c) 2009 Kazuhiko Arase

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
