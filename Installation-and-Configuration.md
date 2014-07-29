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

* Add all required scripts (css nad js ) to Your layout - My configuration looks like that:

<!-- CSS SCRIPTS -->
        <?php echo $this->headLink(array('rel' => 'shortcut icon', 'type' => 'image/vnd.microsoft.icon', 'href' => $this->basePath() . '/img/favicon.ico'))
                        
                //->prependStylesheet($this->basePath() . '/css/bootstrap-2.2.2/DT_bootstrap.css')
                //->prependStylesheet($this->basePath() . '/css/bootstrap-2.2.2/bootstrap-responsive.min.css')
                //->prependStylesheet($this->basePath() . '/css/bootstrap-2.2.2/bootstrap.min.css')
                
                ->prependStylesheet($this->basePath() . '/css/bootstrap-3.0.0/bootstrap.min.css')
                ->prependStylesheet($this->basePath() . '/css/style.css')
                ->prependStylesheet($this->basePath() . '/css/zf-table/zf-table.css')
                
                
       ?>

        <!-- JS SCRIPTS -->
        <?php echo $this->headScript()
                                      ->appendFile($this->basePath() . '/js/jquery.min.js') 
                                      ->appendFile($this->basePath() . '/js/jquery.dataTables.min.js')    
                                      ->appendFile($this->basePath() . '/js/zf-table.js')  
                                      ->appendFile($this->basePath() . '/js/DT_bootstrap_3.js')  
                                      //->appendFile($this->basePath() . '/js/DT_bootstrap_2.js')  
                
        ?>

"//" for enabling and disabling funcionality like switching between Bootstrap 2 and 3

