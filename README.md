# 万物点读机 · Florence呀

用手机的系统浏览器打开 [万物点读机](https://gflorence1.github.io/WordSnap/)，不用登录。先点客厅里的圆点听英语，再点「找一找」。想加篮子，点「圈一圈」，框住篮子，再选 basket。识别结果可以纠错。

首页客厅沿用已识别的示例。换图或圈选会载入约 71 MB 识别资源，建议连 Wi-Fi。照片由浏览器处理，点星星才会保存到当前浏览器。朗读使用系统的英文语音，部分设备需要另装语音包或联网。建议用没有人脸和住址的照片。首次若加载失败，检查网络和浏览器支持，刷新再试。

模块采用 [YOLOX-Tiny](https://github.com/Megvii-BaseDetection/YOLOX)、[TinyCLIP](https://huggingface.co/wkcn/TinyCLIP-ViT-39M-16-Text-19M-YFCC15M) 和 [ONNX Runtime Web](https://github.com/microsoft/onnxruntime)。示例来自 [Unsplash](https://unsplash.com/license)，照片作者和来源在页面使用说明中。TinyCLIP 的图像编码器与 199 条固定词向量经转换量化，拆分为六段在浏览器拼接。软件许可见 [NOTICE](NOTICE.txt)。
