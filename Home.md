Welcome to the pythonTutor wiki!

```python
website_info = db.hget('scan_report:website_info', website_key)
"website_urls": website_info.get('urls', '').split(',')

"website_urls": list(map(lambda url: 'https://' + url if not url.startswith('https://') and not url.startswith('http://') else url, payload.get('website_urls', ['']) )),


例外 
如果傳來是 空白則是 https://
如果傳來是不符url格式 並沒有 http:// or https:// 則一律加 https://
```