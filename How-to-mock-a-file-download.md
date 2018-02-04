### Create a configuration similar to below

* if support post, you just need to add "method" as "post" in request section

````
{
    "comment" : "'path' is a relative path to current mock json file with the file name, 'downloadFileName' is the filename that will appear as attachment",
    "request" : {
        "path": "testDownload"
    },
    "response" : {
        "status" : 200,
        "file" : {
            "path" : "sample.pdf",
            "downloadFilename" : "test.pdf"
        }
    }
}
````

** Please note: **
Your original download file should be put to relative path to your mock configuration files.
One of best practices is that you will organize your specific download mock data into a separate folder, then you can have either just one configuration and one file or have multiple mock data configurations and multiple sample download files. 


downloadFilename is the name that used for attachment, and you will see this name when download in the browser.



** What if you just want a static file server? **
If you just want some images or html files to be served, you don't need to use this mock server, instead, simply put your assets under your angular project assets folder, and it will do the job for you.
Assets are not MOCK DATA, they are part of application production code.