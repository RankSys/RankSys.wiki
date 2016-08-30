### Recommendation Lists

As stated in the introduction, our framework considers ranked lists of items as the natural output of recommendation algorithms. In particular, we require the order or recommendation lists to be determined by decreasing order of a scoring function. We therefore define the class `Recommendation` that encapsulates the information about the user that receives the recommendation and a list of item-score pairs that compose the recommendation:
~~~
public class Recommendation<U, I> {
    public Recommendation(U user, List<IdDouble<I>> items) {...}
    public U getUser() {...}
    public List<IdDouble<I>> getItems() {...}
}
~~~

Recommendations can be conveniently stored in files for later access of metrics that evaluate their accuracy, novelty or diversity. For that purpose, we include a `RecommendationFormat` interface, the implementations of which specify the format in which recommendations are written in and read from files:
~~~
public interface RecommendationFormat<U, I> {
    //...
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

### Recommendation Algorithms

Three modules contain the code in the framework that generates recommendation lists:
* RankSys-rec: base interfaces and classes required by the implementations of specific recommendation algorithms.
* RankSys-nn: implementations of memory-based nearest-neighbors algorithms.
* RankSys-mf: implementations of matrix factorization and other latent factors algorithms.

### Generating Recommendations

The module RankSys-rec defines the basic interfaces and classes that are needed to generate recommendations.

The core component here is the `Recommender` interface:
~~~
public interface Recommender<U, I> {
    public Recommendation<U, I> getRecommendation(U u, int maxLength);
    public Recommendation<U, I> getRecommendation(U u, int maxLength, Predicate<I> filter);
    public Recommendation<U, I> getRecommendation(U u, Stream<I> candidates);
}
~~~
This interface considers three different scenarios for generating recommendation lists: free recommendation, in which there is no bound but a maximum length of the resulting list, filtered recommendation, in which a predicate determines which items can be part of a recommendation list, and a candidate ranking, in which the items that compose the resulting recommendation are previously given. A number of abstract classes and interfaces (including [["fast"|Performance and Efficiency]] variants) are provided for conciseness. In this module, we provide two basic recommendation algorithsm, namely `RandomRecommender` implementing random recommendations and `PopularityRecommender`, which recommended the most-popular items according to input preference data.

The second auxiliary component of this module is the `RecommenderRunner` interface, which is used to carry out different evaluation methodologies for offline evaluation. Its different implementations define convenient and consistent manners of using implementations of recommendation algorithms, that is, selecting which method from the `Recommender` interface to use and with which parameters (filters, candidates, etc.).

#### Nearest Neighbors

The module RankSys-nn contains the code that implements memory-based nearest-neighbors algorithms. Basically, these algorithms estimate similarities between users or items and then select a subset of them -- the neighbors -- for each user/item that will be used to determine the recommendations. In RankSys, a variety of similarity functions and neighborhood policies have been implemented generically, ie, they share the same core classes and interfaces.

On the one hand, the similarities implement the `Similarity` interface:
~~~
public interface Similarity {
    public IntToDoubleFunction similarity(int idx);
    public double similarity(int idx1, int idx2);
    public Stream<IdxDouble> similarElems(int idx);
}
~~~
In the current release, we contemplate two types of data: set-like data in which user and item profiles are viewed as sets, and vector-like data, in which user and item profiles are regarded as vectors. For the first case, we provide a `SetSimilarity` abstract class, whereas for the second case we provide the `VectorSimilarity` abstract class. Each abstract class is implemented in turn with two well-known similarity indexes: cosine (resulting in `SetCosineSimilarity` and `VectorCosineSimilarity`) and Jaccard (resulting in `SetJaccardSimilarity` and `VectorJaccardSimilarity`).

On the other hand, the neighborhoods policies implement the `Neighborhood` interface:
~~~
public interface Neighborhood {
    public Stream<IdxDouble> getNeighbors(int idx);
}
~~~
We provide two algorithms in RankSys-nn, namely a top-N `TopKNeighborhood` in which the `N` most-similar users/items are selected as neighbors, or a `ThresholdNeighborhood` in which users/items whose similarity value to a target user/item is above a given threshold are selected as neighbors. There is a third neighborhood policy called `InvertedNeighborhood` that implements our idea of inverted neighborhoods (see Vargas and Castells 2014 in [[References]]) in the RankSys-novelty module, go to [[Novelty-and-Diversity]] for further details. Finally, we provide a `CachedNeighborhood` class that wraps and caches the neighborhoods of one the previous algorithms for their use in item-based recommendations, where a significant speedup can be achieved when storing item neighborhoods.

For convenience and syntactic clarity, user and item-specific interfaces for similarities (`(User|Item)Similarity`) and neighborhoods (`(User|Item)Neighborhood`) are provided.

Finally, we provide two recommendation algorithms that make use of similarities and neighborhoods, namely `UserNeighborhoodRecommender` user-based nearest neighbors and `ItemNeighborhoodRecommender` for item-based nearest neighbors.

#### Matrix Factorization

The module RankSys-mf defines code for supporting matrix factorization algorithms. Matrix factorizations are projections of users and items in low-dimensionality vector spaces. As these algorithms make extensive use of linear algebra operations, we depend here on the [Colt Project](http://dst.lbl.gov/ACSSoftware/colt/). The main component of this module are the `Factorization` class, the `Factorizer` interface and its implementing classes and the `MFRecommender`, which implements the `Recommender` interface.

Currently, we provide three different matrix factorization algorithms which implement the `Factorizer` interface:
* `HKVFactorizer`, the implicit matrix factorization by Hu et al. 2008.
* `PZTFactorizer`, a more efficient, less accurate variant of the previous by Pilászy et al. 2010.
* `PLSAFactorizer`, the probabilistic Latent Semantic Analysis of Hofmann 2004.

#### Factorisation Machines

Factorisation machines (FMs, based on the work of Rendle (TIST 2012)) are a generalisation of matrix factorisation that allow more than just user and items to be factorised. They have been successfully used in context-aware and tag recommendation tasks. At the moment we support two types of FMs, one that minimises a BPR-like error function and another one a RMSE for one class CF (similar to what the HKV and PZT factorisers do). This uses [JavaFM](https://github.com/RankSys/JavaFM), a Java 8 FM library developed by us that can be used independently of RankSys. The RankSys-specific code for this is located in the RankSys-fm module, and there are two examples of its usage in the example in RankSys-examples.

#### Latent Dirichlet Allocation

The module RankSys-lda provides a state-of-the-art implementation of LDA (Blei et al. 2003) by wrapping the ParallelTopicModelling in [Mallet](http://mallet.cs.umass.edu/). This is a multi-threaded, efficient implementation. An example of its usage is provided in the class RecommenderExample in module RankSys-examples.