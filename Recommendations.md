# Recommendations

As stated in the introduction, our framework considers ranked lists of items as the natural output of recommendation algorithms. In particular, we require the order or recommendation lists to be determined by decreasing order of a scoring function. We therefore define the class `Recommendation` that encapsulates the information about the user that receives the recommendation and a list of item-score pairs that compose the recommendation:
~~~
public class Recommendation<U, I> {
    public Recommendation(U user, List<IdDoublePair<I>> items) {...}
    public U getUser() {...}
    public List<IdDoublePair<I>> getItems() {...}
}
~~~

Recommendations can be conveniently stored in files for later access of metrics that evaluate their accuracy, novelty or diversity. For that purpose, we include a `RecommendationFormat` interface, the implementations of which specify the format in which recommendations are written in and read from files:
~~~
public interface RecommendationFormat<U, I> {
    ...
    public Writer<U, I> getWriter(OutputStream out) throws IOException;
    public interface Writer<U, I> extends Closeable {
        public void write(Recommendation<U, I> recommendation) throws
         IOException;
    }
    //...
    public Reader<U, I> getReader(InputStream in) throws IOException;
    public interface Reader<U, I> {
        public Stream<Recommendation<U, I>> readAll() throws
         IOException;
    }
}
~~~
As it can be observed, the `RecommendationFormat` interface is in turn composed of two different interfaces for reading and writing that have to be reciprocal, that is, the first needs to be able to read the format used by the second. We provide a `SimpleRecommendationFormat` class that implements this interface by printing in plain text files sets of recommendations as user-item-score triplets sorted by decreasing score for each user.
