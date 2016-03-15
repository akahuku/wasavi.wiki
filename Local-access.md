How to access your local files
==============================

## Google Chrome

wasavi 0.6.598 or later can access local files on your machine by using [Local file operator for wasavi](https://chrome.google.com/webstore/detail/local-file-operator-for-w/dkbdmkncpnepdbaneikhbbeiboehjnol) (hereafter called LFO). **This function is still experimental**. If there is a problem, please make an [issue](https://github.com/akahuku/wasavi/issues).

* Install [LFO](https://chrome.google.com/webstore/detail/local-file-operator-for-w/dkbdmkncpnepdbaneikhbbeiboehjnol)  from Google Web Store. Or see [the source code](https://github.com/akahuku/lfo-wasavi) of this small app.
* Run LFO. Following window would open:
![Local file operator for wasavi](http://appsweets.net/wasavi/LFO.png?1)  
Then, push `Change...` button and set any directory on your local drive. The directory will be root for wasavi.
* Use local file path with `file:` prefix in wasavi:  
![prefixed file path](http://appsweets.net/wasavi/LFO-file-scheme.png?1)  
Or set `file:` prefix to default in options page:  
![preferred file system](http://appsweets.net/wasavi/LFO-preferred-fs.png?1)

## Firefox

wasavi 0.6.598 or later can access local files on your machine. Root directory of local file system is also root just as it is for wasavi. Topics about `file:` prefix are same as Chrome.

## Presto Opera

Unfortunately, wasavi for Presto Opera can not access local files.