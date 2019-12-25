## Date and Time

### Typo input, texarea and Wysiwyg Editor fields

**Input or textarea fields (text only):**

```php
JUSebCCK\Events\BeforeStore::typo($config, $fields, 'art_title', 0); // input field

JUSebCCK\Events\BeforeStore::typo($config, $fields, 'art_metadesc', 0); // texarea field
```

**Wysiwyg Editor field (HTML only):**

```php
JUSebCCK\Events\BeforeStore::typo($config, $fields, 'art_html_description');
```

### Check media (video and image)

**Check YouTube or Vimeo video in text:**

```php
// art_description - html field
// art_check_video - text field. Defaul set 0. If check video set as 1

JUSebCCK\Events\BeforeStore::checkVideo($config, $fields, 'art_check_video', 'art_description'); 
```

### Copy field with DateTime data to other field

```php
JUSebCCK\Events\BeforeStore::bindDate($config, $fields, 'art_created', 'art_publish_up');
```



