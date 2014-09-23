If you're a longtime Guice & Jersey user then you've probably come across the issue with Jersey 2.0.

The root of all the trouble is [JERSEY-2551](https://java.net/jira/browse/JERSEY-2551). A lot of HK2 is written with [SPIs](http://en.wikipedia.org/wiki/Service_provider_interface) and extensibility in mind but deep down it's hard-coded to some `private static final` factories that cannot be changed with no other means than brute-force reflection. Issue JERSEY-2551 has been fixed in Jersey 2.11+ and this library supports older versions (e.g. 2.9.x) and 2.11+.
