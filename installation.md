### composer 安装

```
composer require dingdayu/baidu-bce-ocr-sdk
```

然后引用

```
require "./vendor/autoload.php";
date_default_timezone_set('UTC');

$tempfile = "./love.png";
$file_content = file_get_contents($tempfile);
$ret = \BadiduBCE\OCR::general($file_content);
var_dump($ret);
```

### 直接下载安装

> 前往 [releases](https://github.com/dingdayu/baidu-bce-ocr-sdk/releases) 下载最新版，并移动到对应位置！

```
require "./vendor/dingdayu/baidu-bce-ocr-sdk/autoload.php"; // 注意替换此处路径
date_default_timezone_set('UTC'); // 设置当前时区为UTC

$tempfile = "./love.png";
$file_content = file_get_contents($tempfile); // 读取文件，另可用fopen
$ret = \BadiduBCE\OCR::general($file_content);
var_dump($ret);
```