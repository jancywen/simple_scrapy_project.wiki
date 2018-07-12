通过getattr()方法获取爬取时传过来的参数

    tag = getattr(self, 'tag', None)  # 获取tag值，也就是爬取时传过来的参数

运行爬虫时出入响应的参数即可

    scrapy crawl argsSpider -a tag=爱情

参考代码：[args_spider.py](https://github.com/jancywen/simple_scrapy_project/blob/master/simple_scrapy_project/spiders/args_spider.py)