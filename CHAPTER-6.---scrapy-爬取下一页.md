爬取下一页就是找到下一页的链接，交由爬虫去爬取，如何实现链接提交才是最关键的。

`scrapy`给我们提供了这么一个方法：`scrapy.Request()` 这个方法还有许多参数，后面我们慢慢说，这里我们只使用了两个参数； 一个是：我们继续爬取的链接（`next_page`），这里是下一页链接，当然也可以是内容页； 另一个是：我们要把链接提交给哪一个函数(`callback=self.parse`)爬取

    next_page = response.css('li.next a::attr(href)').extract_first()
    if next_page is not None:
        next_page = response.urljoin(next_page)
        yield scrapy.Request(next_page, callback=self.parse)

参考代码：[nextPageSpider.py](https://github.com/jancywen/simple_scrapy_project/blob/master/simple_scrapy_project/spiders/nextPageSpider.py)