# Installation

## 1. Basic (Download module)

### 1.1. By cloning 

Clone this project into your `./vendor/` directory.

### 1.2. With composer

Add this project in your composer.json:
```json
{
    ...
    "require": {
        "zendframework/zendframework": "2.3.*",
        "dudapiotr/zftable": "dev-master"
    }
}
```


### 2. Post installation

#### 2.1 Enabling module

Enabling it in your `application.config.php`file.

    <?php
    return array(
        'modules' => array(
            // ...
           'ZfTable',
        ),
        // ...
    );

#### 2.1 Copying required files

* Look at ..vendor\dudapiotr\zftable\src\ZfTable\Public folder. There are css, js and img folder. Most of them are optional, but if you install this module first time please copy all files to Your Public folder (zfproject/public/)

2. From public directory (in sources) copy optional files (js, css and images) to your public.
All files are optional (zf-table.js is need to use own engine, but also can use dataTables engine)