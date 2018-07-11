### 1，创建一个类，继承`scrapy`的子类：`scrapy.Spider`。或者别的蜘蛛🕷
### 2，定义一个蜘蛛的名字， `name="spidername"` 运行蜘蛛的时候会用到
### 3，定义我们需要爬取的网站
### 4，继承scrapy的一个方法：`start_requests(self)`，这个方法的作用就是通过上面的链接去爬取页面，简单理解就是下载网页
### 5，运行爬虫 

    scrapy crawl spidername

代码参考 [simple_spider.py](https://github.com/jancywen/simple_scrapy_project/blob/master/simple_scrapy_project/spiders/simple_spider.py)