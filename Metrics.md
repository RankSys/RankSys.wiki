The common infrastructure for metrics is defined in the RankSys-metrics module. It consists of two different interfaces for metrics and some common components for defining rank and relevance-awareness in metrics.

We distinguish two types of metrics that evaluate the output of recommendation algorithms: user-side metrics that evaluate the ability of a particular recommendation to satisfy the needs of the user that receives it, and business or system-side metrics that evaluate the overall effectiveness of a set of recommendations issued to a community of users.
For user-side metrics, implementations simply have to comply with the following `RecommendationMetric` interface:
~~~
public interface RecommendationMetric<U, I> {
    public double evaluate(Recommendation<U, I> recommendation);
}
~~~
This simple interface provides a numerical value for each recommendation. Its implementations are expected to be immutable, i.e. calculating the result of a recommendation does not change the internal state of the instance of the class. This allows instances of `RecommendationMetric` to be called concurrently. As examples, we include in RankSys-metrics implementations of five widely used accuracy metrics for ranking tasks, namely precision, recall, F-score, average precision, reciprocal rank, k-call and nDCG, which are implemented in the classes `Precision`, `Recall`, `F-score`, `AveragePrecision`, `ReciprocalRank`, `KCall` and `NDCG`, respectively.

System-side metrics have to implement the following, mutable `SystemMetric` interface:
~~~
public interface SystemMetric<U, I> {
    public void add(Recommendation<U, I> recommendation);
    public void combine(SystemMetric<U, I> other);
    public double evaluate();
    public void reset();
}
~~~
This interface is considerably different to the `RecommendationMetric` interface and has been designed so that the value of the metric can be computed by means of a [*mutable reduction*](http://docs.oracle.com/javase/8/docs/api/java/util/stream/package-summary.html\#MutableReduction) of the recommendations provided, thus allowing the calculation of a metric for a system in a parallel fashion. As an example, we provide in RankSys-metrics a `AverageRecommendationMetric` class that calculates the average value across users of any instance of `RecommendationMetric`.

Additionally, the module RankSys-metrics provides generic models to take into account the ranking and relevance of the items in recommendations. The ranking model defined in the interface `RankingDiscountModel` defines a discount function based on the rank of an item in a recommendation:
~~~
public interface RankingDiscountModel {
    public double disc(int k);
}
~~~
Implementations of this interface can be plugged into metrics to consider different ranking discounts. We provide four different classes that implement this interface: `NoDiscountModel` for ignoring any rank position discount, `LogarithmicDiscountModel` as in nDCG, `ExponentialDiscountModel` as in RBP (Moffat and Zobel 2008) and `ReciprocalDiscount` as in ERR (Chapelle et al. 2009).
The relevance model considers the perception of the users about the relevance of the recommended items. It is defined in the abstract class `RelevanceModel`, which extends an auxiliary `PersonalizableModel` class that allows the caching of the resulting user relevance models:
~~~
public abstract class RelevanceModel<U, I> extends
 UserModel<U> {
    //...
    protected abstract UserRelevanceModel<U, I> get(U user);
    //...
    public interface UserRelevanceModel<U, I> extends Model<U> {
        public boolean isRelevant(I item);
        public double gain(I item);
    }
}
~~~
As it can be observed, the abstract class `RelevanceModel` defines an interface `UserRelevanceModel` that has two methods to determine whether an item is found relevant to a user and the gain that is obtained when recommending it. An extension to this interface is defined in `IdealRelevanceModel` to retrieve the set of all items that the user finds relevant, which is useful in metrics that are normalized by the maximum possible score, such as nDCG. We include in this module three instantiable relevance models: `NoRelevanceModel` to ignore the relevance of items, `BinaryRelevanceModel` which applies a threshold on a test partition of the user-item interaction data to determine the relevance of the recommended items and `BackgroundBinaryRelevanceModel`, which is an extension of the previous allowing a fixed background relevance score for user-item pairs that do not appear in the test partition. Some of the metrics provided in this module or the novelty and diversity metrics in RankSys-diversity define their own custom relevance models depending on the definition of the metric they are implementing.
