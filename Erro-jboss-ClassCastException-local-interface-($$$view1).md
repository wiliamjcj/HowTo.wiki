21:46:27,255 ERROR [stderr] (http--127.0.0.1-8080-1) java.lang.ClassCastException: com.monzware.emms.MetricServiceLocal$$$view1 cannot be cast to com.monzware.emms.MetricServiceLocal

**solução**: trocar para remoto

It's because you're using local interfaces. When using local interfaces, you may only have one copy of the interface class (that's what makes it local). Switch to using remote interfaces (or, use Class-Path to get your local interfaces instead of duplicating them) and the problem should disappear.

https://issues.jboss.org/browse/AS7-1658