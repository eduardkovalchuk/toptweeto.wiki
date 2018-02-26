###   Welcome to the toptweeto wiki!

  Here is a short description of toptweeto construction and how it works.

![](https://github.com/eduardkovalchuk/toptweeto/blob/develop/img/diagram.png)

  Crawler is responsible for collection information from twitter.com.

  Puppeteer is a "hub" that connects all parts and regulates main processes of toptweeto. Data collected from twitter goes through puppeteer to DB connector. All basic API operations are made through puppeteer.

  DB connector is an abstraction above database.

  API corresponds for regulations and all basic operations from outside the toptweeto.
