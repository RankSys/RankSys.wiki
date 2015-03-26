# Input Data

In the current version of RankSys we consider two types of input data: interactions between users and items - in the form of ratings, play counts, etc. - and feature information about the items - genres, language, etc. In both cases, the data can be interpreted as pairs of entities - user-item pairs and item-feature pairs, respectively - for which we may have some additional information - such as ratings, play counts or weights. In this section, we provide a description of the interfaces and classes employed to represent the input data of our recommendation platform that are part of the RankSys-core module.

As identified in the previous paragraph, our framework considers three different sets of entities, namely users, items and features, whose pairs define the input data of our recommendation algorithms. For each of these entities, we consider an index-like interface that allows us to keep track of its members. For example, the set of users of our system is accessed by means of classes that implement the following interface `UserIndex`:
~~~
public interface UserIndex<U> {
    public boolean containsUser(U u);
    public int numUsers();
    public Stream<U> getAllUsers();
}
~~~
Analogous interfaces have been defined for the sets of items (`ItemIndex`) and features (`FeatureIndex`). In the current version, we do not provide direct implementations of these interfaces, but extend them in our input data interfaces as we describe next.

The interaction data between users and items, which is the main information used in collaborative filtering algorithms, is handled by means of classes implementing the interface `RecommenderData`, which extends the `UserIndex` and `ItemIndex` interfaces and adds methods to access the information regarding the interactions between users and items:
~~~
public interface RecommenderData<U, I, V> extends UserIndex<U>,
 ItemIndex<I> {
    public int numUsers(I i);
    public int numItems(U u);
    public int numPreferences();
    public Stream<IdValuePair<I, V>> getUserPreferences(U u);
    public Stream<IdValuePair<U, V>> getItemPreferences(I i);
}
~~~
Note that the type of feedback is left as a generic type `V`, which allows to consider every type of possible feedback data such as ratings, play counts or series of timestamps. Implementations of this `RecommenderData` can be backed by in-memory structures or by a database. We provide a simple `SimpleRecommenderData` class that implements this interface by simply storing the user-item pairs in two different hash tables indexed by user and item, respectively.

The information about item features, which can be used by content-based recommendation algorithms or our novelty and diversity metrics and re-ranking techniques, is managed in our framework by an interface `FeatureData` similar to `RecommenderData`, which is defined as follows:
~~~
public interface FeatureData<I, F, V> extends ItemIndex<I>,
 FeatureIndex<F> {
    Stream<IdValuePair<I, V>> getFeatureItems(final F f);
    Stream<IdValuePair<F, V>> getItemFeatures(final I i);
    int numFeatures(I i);
    int numItems(F f);
}
~~~
Analogously to the user-item data, we provide a hash table-backed implementation of this interface in the class `SimpleFeatureData`.