# 启动终端
使用 `scrapy shell` 启动

    scrapy shell <url>
<url> 是要爬取的网址

# 使用终端
## 可用的快捷命令
* `shelp()` - 打印可用对象及快捷命令的帮助列表
* `fetch(request_or_url)` - 根据给定的请求(request)或URL获取一个新的response，并更新相关的对象
* `view(response)` - 在本机的浏览器打开给定的response。 其会在response的body中添加一个 <base> tag ，使得外部链接(例如图片及css)能正确显示。 注意，该操作会在本地创建一个临时文件，且该文件不会被自动删除。

## 可用Scrapy对象
Scrapy终端根据下载的页面会自动创建一些方便使用的对象
* `crawler` - 当前 `Crawler` 对象
* `spider` - 处理URL的spider
* `request` - 最近获取到的页面的 `Request` 对象
* `response` - 包含最近获取到的页面的 `Response` 对象
* `sel` - 根据最近获取到的response构建的 `Selector` 对象。
* `settings` - 当前的 `Scrapy settings`
* `item` - 

## 终端会话样例

    scrapy shell 'http://lab.scrapyd.cn'
接着终端获取URL内容并打印可用的对象及快捷命令(注意到以 `[s]` 开头的行):

    [s] Available Scrapy objects:
    [s]   scrapy     scrapy module (contains scrapy.Request, scrapy.Selector, etc)
    [s]   crawler    <scrapy.crawler.Crawler object at 0x10cd27a20>
    [s]   item       {}
    [s]   request    <GET http://lab.scrapyd.cn>
    [s]   response   <200 http://lab.scrapyd.cn>
    [s]   settings   <scrapy.settings.Settings object at 0x10d8b07f0>
    [s]   spider     <DefaultSpider 'default' at 0x10db7ab00>
    [s] Useful shortcuts:
    [s]   fetch(url[, redirect=True]) Fetch URL and update local objects (by default, redirects are followed)
    [s]   fetch(req)                  Fetch a scrapy.Request and update local objects 
    [s]   shelp()           Shell help (print this help)
    [s]   view(response)    View response in a browser

提取 `title` 

    >>> response.css('title')
    [<Selector xpath='descendant-or-self::title' data='<title>SCRAPY爬虫实验室 - SCRAPY中文网提供</title>'>]

## 在 spider 中启动 shell 来查看 response 

如果想在`spider`的某个位置中查看被处理的`response`， 以确认期望的response到达特定位置。

可以通过 `scrapy.shell.inspect_response` 函数来实现。

代码示例

    import scrapy

    class shell_sample(scrapy.Spider):
        name = 'shell_sample'
        start_urls = ['http://lab.scrapyd.cn/page/1/',
                      'http://lab.scrapyd.cn/page/2/']

        def parse(self, response):
        
            if "2" in response.url:
                from scrapy.shell import inspect_response
                inspect_response(response, self)


当运行`scrapy`时，终端会打印如下代码

    2018-07-11 11:09:16 [scrapy.core.engine] DEBUG: Crawled (200) <GET http://lab.scrapyd.cn/page/1/> (referer: None)
    2018-07-11 11:09:16 [scrapy.core.engine] DEBUG: Crawled (200) <GET http://lab.scrapyd.cn/page/2/> (referer: None)
    [s] Available Scrapy objects:
    [s]   scrapy     scrapy module (contains scrapy.Request, scrapy.Selector, etc)
    ...
在浏览器中查看一下

    view(response)

`Ctrl-D`(Windows下`Ctrl-Z`)退出爬虫

参考代码：[shell_sample_spider.py](https://github.com/jancywen/simple_scrapy_project/blob/master/simple_scrapy_project/spiders/shell_sample_spider.py)