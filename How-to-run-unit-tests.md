To view unit test results:

1. Add the nginx web server to your container and configure to show test results:

```
apt install nginx
cd /var/www
rm -fr html
ln -s /workspace/<whatever-your-workspace-name-is>/build/reports/tests/test html
service nginx restart
```

2. Now, goto your container settings and add the following to the _Init Script_:
```
service nginx start
```

3. From the URL/Port section of the container settings, copy the link shown and paste into a browser tab. Your should see test results