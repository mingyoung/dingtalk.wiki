## 使用前

**⚠️ 配合[钉钉官方文档](https://open-doc.dingtalk.com/)一起食用效果更佳 :)**

## 实例化

```php
use EasyDingTalk\Application;

$options = [
    'corp_id' => 'ding1234567890',
    'corp_secret' => 'chpHdUyCOm3NwkxnnOenCnppsSmEr',
];

$app = new Application($options);
```