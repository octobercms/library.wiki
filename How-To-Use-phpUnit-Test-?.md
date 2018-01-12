### You want to contribute But don't know how to Unit-test, Just follow this guide.

> used example commands for better explanation 

#### 1. First you need to clone this repository. ( or may be if you already done this step, then ignore this step)


```bash
git clone https://github.com/octobercms/library.git library
```

This command will clone this repository in to **library** folder

#### 2. Then you need to go inside this folder and install all dependency using `composer`. 

```bash
cd library
composer install
```

It will install all the `dependency` for `octobercms/library` and create `vendor` folder, **it will also install `phpunit`
for you for this repository, so its not needed to install `phpunit` additionally.** 


#### 3. Now just go inside your `tests` folder and execute `phpunit` command

**for mac / linux**

````bash
cd tests
./../vendor/bin/phpunit
````

**for windows**

````bash
cd tests
.\..\vendor\bin\phpunit.bat
````

> It will automatically execute all the test cases for the current `tests` folder and show its summary.

you can add new test cases here and execute them easily.


