Adding proxy in front of the AI will help us gain more control and visibility on the below

![Pasted image 20261121103012](/images/Pasted image 20261121103012.png)

We can simply  just ask claude to Whenever send a curl commands, use the curl with a proxy. 
```bash
curl -x 127.0.0.1:8080 example.com
# curl with logging
curl -x 127.0.0.1:8080 -c cookies_jar.txt example.com

```

[github.com/sytten/defcon2026](https://github.com/sytten/defcon2026)