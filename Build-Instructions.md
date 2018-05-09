Flink-crawler requires **Java 1.8**.

The current version of **Flink** used is version **1.4**.

Flink-crawler currently relies on the (unreleased) snapshot version of crawler-commons [http-fetcher](https://github.com/crawler-commons/http-fetcher). 

Checkout the master branch of http-fetcher and build and install it to your local .m2 repo:

```
git clone https://github.com/crawler-commons/http-fetcher.git
cd http-fetcher
mvn install
```

To build flink-crawler, checkout the master branch of the flink-crawler project and run Maven wth the `package` goal:

```
git clone https://github.com/ScaleUnlimited/flink-crawler.git
mvn package
```

To build an eclipse project you can execute `mvn eclipse:eclipse`
