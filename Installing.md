In order to install the shard (i.e. library), you will need to first add it to your `shards.yml` file:

```yaml
dependencies:
  owocr:
    github: whats-this/owocr
    branch: master
```

You'll now need to run either one of these commands:

 - `crystal deps`
 - `shards update`

At last, check how to create a client instance and use it in the navigation bar.