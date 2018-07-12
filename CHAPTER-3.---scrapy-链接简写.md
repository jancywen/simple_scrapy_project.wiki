scrapy初始Url的两种写法：

一种是直接定义一个方法：star_requests() （[simple_spider.py](https://github.com/jancywen/simple_scrapy_project/blob/master/simple_scrapy_project/spiders/simple_spider.py)）
 
另一种是常量start_urls，并且需要定义一个方法parse()（[simpleUrl_spider.py](https://github.com/jancywen/simple_scrapy_project/blob/master/simple_scrapy_project/spiders/simpleUrl_spider.py)）
