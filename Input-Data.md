In the current version of RankSys we consider two types of input data: preferences from users to items - in the form of ratings, play counts, etc. - and feature information about the items - genres, language, etc. In both cases, the data can be interpreted as pairs of entities - user-item pairs and item-feature pairs, respectively - for which we may have some additional information - such as ratings, play counts or weights. In this section, we provide a description of the interfaces and classes employed to represent the input data of our recommendation platform that are part of the RankSys-core module.

As identified in the previous paragraph, our framework considers three different sets of entities, namely users, items and features, whose pairs define the input data of our recommendation algorithms. For each of these entities, we consider an index-like interface that allows us to keep track of its members. For example, the set of users of our system is accessed by means of classes that implement the following interface `UserIndex`:
~~~
public interface UserIndex<U> {
    public boolean containsUser(U u);
    public int numUsers();
    public Stream<U> getAllUsers();
}
~~~
Analogous interfaces have been defined for the sets of items (`ItemIndex`) and features (`FeatureIndex`). These interfaces are extendend with their respective [["fast"|Performance and Efficiency]] versions in the RankSys-fast module (`Fast(User|Item|Feature)Index`). In particular, the effective implementations of these index-like interfaces directly implement the [["fast"|Performance and Efficiency]] interface as well (`SimpleFast(User|Item|Feature)Index`). Conveniently, many other interfaces and classes may extend these index-like interfaces (actually, encapsulate `SimpleFast(User|Item|Feature)Index`) for easily accessing the entities.

The preference data from users to items, which is the main information used in collaborative filtering algorithms, is handled by means of classes implementing the interface `PreferenceData`, which extends the `UserIndex` and `ItemIndex` interfaces and adds methods to access the information regarding the interactions between users and items:
~~~
public interface PreferenceData<U, I> extends UserIndex<U>,
 ItemIndex<I> {
    public int numUsersWithPreferences();
    public int numItemsWithPreferences();
    public int numUsers(I i);
    public int numItems(U u);
    public int numPreferences();
    public Stream<U> getUsersWithPreferences();
    public Stream<I> getItemsWithPreferences();
    public Stream<IdPref<I>> getUserPreferences(U u);
    public Stream<IdPref<U>> getItemPreferences(I i);
}
~~~
The `IdPref` class, returned by the `get(User|Item)Preferences` methods, looks like this:
~~~
public class IdPref<T> {
    public final T id;
    public final double v;
    //...
}
~~~
where `id` is a user or item, `v` is a numerical value expressing the degree of the preference (rating, play count, etc.). Implementations of `PreferenceData` can be backed by in-memory structures or by a database. Since v0.1, we provide a simple `SimplePreferenceData` class that implements this interface by simply storing the user-item pairs in two different hash tables indexed by user and item, respectively. Since v0.3, we extend this interface with its [["fast"|Performance and Efficiency]] version `FastPreferenceData`, which is implemented by the `SimpleFastPreferenceData` class. Since v0.4, we provide implementations of `FastPreferenceData` for rating and binary data that utilise state-of-the-art compression techniques, see [[Compression]] for more information.

The information about item features, which can be used by content-based recommendation algorithms or our novelty and diversity metrics and re-ranking techniques, is managed in our framework by an interface `FeatureData` similar to `PreferenceData`, which is defined as follows:
~~~
public interface FeatureData<I, F, V> extends ItemIndex<I>,
 FeatureIndex<F> {
    int numItemsWithFeatures();
    int numFeaturesWithItems();
    Stream<I> getItemsWithFeatures();
    Stream<F> getFeaturesWithItems();
    Stream<IdObjectPair<I, V>> getFeatureItems(final F f);
    Stream<IdObjectPair<F, V>> getItemFeatures(final I i);
    int numFeatures(I i);
    int numItems(F f);
}
~~~
Analogously to the user-item data, we provide since v0.1 a hash table-backed implementation of this interface in the class `SimpleFeatureData`, a [["fast"|Performance and Efficiency]] interface `FastFeatureData` extending `FeatureData` and its implementation in the `SimpleFastFeatureData` class.


