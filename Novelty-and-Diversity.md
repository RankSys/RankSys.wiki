Three modules contain the implementations of an array of novelty and diversity metrics and re-ranking strategies:
* RankSys-novdiv: common resources for novelty and diversity metrics and enhancement techniques.
* RankSys-diversity: diversity metrics and enhancement techniques.
* RankSys-novelty: novelty metrics and enhancement techniques.

The metrics implement the interfaces defined in the module RankSys-metric, while the re-ranking methods share a common set of interfaces and classes defined in this module. In this section, we provide a description of the common re-ranking interfaces and classes and an overview of the different novelty and diversity models grouped in the different packages of the module.

### Re-ranking Strategies

The novelty and diversity enhancement algorithms take the form of re-ranking operations on the output of baseline recommendations. Two types of re-ranking are supported: one that is the result of a direct re-scoring of the scores provided by the original recommendation ranking, and a greedy selection in which some set-wise magnitude is maximized by iteratively selection those items that maximize it. In both cases, in RankSys-novdiv we provide a high-level interface `Reranker` which, given an original recommendation, returns another recommendation that is a re-ranking of the first:
~~~
public interface Reranker<U, I> {
    public Recommendation<U, I> rerankRecommendation
    	(Recommendation<U, I> recommendation);
}
~~~

We provide an abstract class `PermutationReranker` that, rather than returning a `Recommendation` object, returns the permutation that results from the re-ranking.
The purpose of this `PermutationReranker` is to have a more compact representation of re-rankings. By saving only the permutation that defines the recommendation, we can efficiently store in disk or keep in memory many re-rankings of a single recommendation baseline.
As a direct instantiable implementation of this `PermutationReranker`, we include a `RandomReranker` which returns randomly generated permutations. Re-ranking strategies based on direct re-scoring of a recommender's output also implement directly this interface. Re-ranking methods based on greedy selection extend the abstract class `GreedyReranker`, which performs a greedy selection based on an objective function that is updated after each step of the selection. Since most of our greedy re-ranking algorithms are themselves based on a linear combination of the original recommender's scores and some novelty component, we provide an abstract `LambdaReranker` class that performs a normalized linear combination of the original scoring and the novelty component.

### Item Novelty Metrics and Re-Ranking Strategies

The unified framework for novelty and diversity defined in (Vargas and Castells 2011, Vargas 2015 - Chapter 4) is implemented in package `es.uam.eps.ir.ranksys.novdiv.itemnovelty` of the RankSys-novdiv module. This package includes a generic `ItemNovelty` interface for personalized novelty models, which is the base for the abstract `ItemNoveltyMetric` class for metrics and the abstract `ItemNoveltyReranker` class for direct re-ranking strategies:
~~~
public abstract class ItemNovelty<U, I> extends
 UserModel<U> {
    ...
    public UserItemNoveltyModel<U, I> getUserModel(U u) {...}
    public interface UserItemNoveltyModel<U, I> extends Model<U> {
        public double novelty(I i);
    }
}
~~~

In the current version of the framework, Long-Tail novelty, Unexpectedness, Sales Novelty and Temporal Novelty metrics and re-ranking strategies extend this item novelty model (more details below). For convenience, the rest of the novelty and diversity perspectives are defined separately.

### The Binomial Diversity Framework

The metrics and re-ranking strategies of the Binomial framework proposed in (Vargas et al. 2014, Vargas 2015 - Chapter 6) are found in package `es.uam.eps.ir.ranksys.diversity.binom`. All of them use the `BinomialModel` class, which implements the binomial probability model that defines the coverage and redundancy scores for a given recommendation list size. Metrics and re-ranking strategies for coverage, redundancy and joint diversity are included in this package.

### Intra-List Distance

For better readability of the code, the intra-list distance-based metrics and re-ranking algorithms in (Vargas and Castells 2011, Vargas 2015 - Chapter 4) do not extend from the previous item novelty model package and are separated in its own package `es.uam.eps.ir.ranksys.diversity.distance`. This package defines an `ItemDistanceModel` for considering different definitions for the distance between items:
~~~
public interface ItemDistanceModel<I> {
    public double dist(I i, I j);
}
~~~
We include an abstract class `FeatureItemDistanceModel` that takes a `FeatureData` object to compute the distance between items by means of their features. Two distance functions based on Jaccard and cosine similarity are implemented by extending `FeatureItemDistanceModel`. On top of this distance models, the `EILD` class provides the implementation of the EILD metric and, respectively, the `MMR` class implements the corresponding re-ranking strategy.

### Intent-Aware Diversity

Our adaptation of the Intent-Aware metrics and diversification techniques in (Vargas et. al 2011, Vargas 2015 - Chapter 5) is contained in the package `es.uam.eps.ir.ranksys.diversity.intentaware`. The basis of this package are the `IntentModel` and `AspectModel` abstract classes, which represent the concept of user intents and item aspects. 

`FeatureIntentModel` class defines user intents based on user profile and item-feature associations. `ScoresAspectModel` and `ScoresRelevanceAspectModel` classes provide two implementations based on recommendation scores and item-features. `ScoresAspectModel ` transforms baseline scores into probabilities of items being selected, `ScoresRelevanceAspectModel` transforms baseline scores into probabilities of item being relevant, given a user is interested in a certain aspect.

Another option for calculating intent and aspect models is to infer them from historical data. The PLSA (Hofmann 2004) algorithm learns abstract, latent aspects based on user-item interactions. c-PLSA (Wasilewski and Hurley 2016) follows the same idea but it constrains PLSA to use explicit aspects similarly as e.g. `FeatureIntentModel`. `PLSAIAFactorizationModelFactory` and `CPLSAIAFactorizationModelFactory` classes can be used to learn intent and aspect models. Current implementation learns probabilities of selecting items, not of items being relevant.

Sub-classes of `IntentModel`, `AspectModel` are used in the implementations of the metrics ERR-IA (Agrawal et al. 2009) and &alpha;-nDCG (Clarke et al. 2008) and the xQuAD diversification method (Santos et al. 2010) provided in this package. An extension of xQuAD method is available - `AlphaXQuAD` - where the impact of redundancy term can be controlled similarly as in the &alpha;-nDCG metric.

### Sales Diversity

Rank and relevance-unware Sales Diversity metrics in (Castells et al. In press, Vargas 2015 - Chapter 4) are implemented in the package `es.uam.eps.ir.ranksys.diversity.sales.metrics`. Since these are business-side metrics, they implement the interface `SystemMetric`. In particular, the implemented metrics are Aggregate Diversity, Entropy, Gini Index and Gini-Simpson Index. Since the three last metrics are based on the number of times each item is recommended to the community of users, they conveniently extend the abstract `AbstractSalesDiversityMetric` class that implements the count of how many items each item is recommended to users.

### Inverted Neighborhoods

The inverted recommendation algorithms of (Vargas and Castells 2014) are provided in the `es.uam.eps.ir.ranksys.novelty.inverted` package. It includes the inverted neighborhoods (`InvertedNeighborhood`) and the bayesian probabilistic reformulation (`AlphaBayesRuleReranker`).

### Long-Tail Novelty

The Long-Tail novelty metrics and re-ranking strategies described in Vargas and Castells 2011, Vargas 2015 - Chapter 4) are implemented in the `es.uam.eps.ir.ranksys.novelty.longtail`. Currently two item novelty models are defined here: popularity complement (PC) and free discovery (FD).

### Sales Novelty

The inter-user discovery complement (ISDC) item novelty model, together with its resulting metric and re-ranking strategy can be found in the `es.uam.eps.ir.ranksys.novelty.sales`.

### Temporal Diversity

The temporal discovery (TD) item novelty model, together with its resulting metric and re-ranking strategy can be found in the `es.uam.eps.ir.ranksys.novelty.temporal`.

### Unexpectedness

The profile distance (PD) item novelty model, together with its resulting metric and re-ranking strategy can be found in the `es.uam.eps.ir.ranksys.novelty.unexp`.


