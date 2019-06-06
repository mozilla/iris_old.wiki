Iris is able to test against live web sites. However, it's not a good idea to depend on the behavior of content that is not under Iris' control. Therefore, you should consider using your own local content in a test case. There are two main options - **local files** and **local web**.

* A **local file** is a dependent file that lives in a reserved location relative to your Iris test. For example, if your test `tests/history/history_menu.py` wishes to access a local file called `foo.jpg`, it would then be located at `tests/history/assets/history_menu/foo.jpg`. You should place the asset(s) there, and create the directory if it does not exist. Also, you do not need to hard-code this location in your test. For convenience, the `BaseTest` class has a method accessible via `self.get_asset_path(file_name)` that will return the fully-qualified path for you. 

* A **local web file** is a dependent file that lives in a reserved location in a local directory that is served via a local web server. If your test `tests/history/history_menu.py` wishes to access a file called `foo.jpg`, it would then be placed at `/iris/local_web/tests/history/history_menu/foo.jpg`. Using a similar API, it will return a path to the asset as a URL via HTTP. The test should call `self.get_web_asset_path(file_name)` and the fully-qualified URL will be returned.

## Which one should I use?

You can use either, but keep in mind that most test scenarios involve web content. Firefox can treat content differently if it comes from the web versus the local file system. While it might not make a difference for many tests, it is probably best to use the local web server. 

Here are some code snippets that might appear in an Iris test that use both APIs.

```
# test lives at experiments/my_first_test.py

test_page_web = self.get_web_asset_path('test.htm')
navigate(test_page_web)

# This is equal to:
# http://127.0.0.1:2000/tests/experiments/my_first_test/test.htm

test_page_local = self.get_asset_path('test.htm')
navigate(test_page_local)

# This is equal to the local file path, varies by platform:
# file:///Users/USER_NAME/iris/iris/tests/experiments/assets/my_first_test/test.htm
```