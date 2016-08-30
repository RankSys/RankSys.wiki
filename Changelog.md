## v0.4.3
* RankSys-formats: a module containing code for reading from and writing to files to that specific file formats are de-coupled from the rest of the project.
* RankSys-fm: support for factorisation machines for recommendations tasks using JavaFM.
* Using jOOL for replacing most custom pairs and tuples.
* Subclasses of FastPreferenceData have been generalised so that they can now represent sub-classes of IdxPref and IdPref.
* IteratorsAbstractFastPreferenceData and StreamsAbstractFastPreferenceData added to conveniently implement iterator and stream-based methods using each other.
* PointWisePreferenceData, sub-class of PreferenceData supporting access to single user-item pairs.
* PreferenceSampler for sampling user-item preferences.
* Added some unit tests in different modules.
* AspectModel added by @jacekwasilewski.
* Various bugs and fixes (check the Issues menu).

## v0.4.2

* Added the RankSys-lda module, state-of-the-art LDA for collaborative filtering.
* Fixed a bug in RatingCODECPreferenceData.
* Solved issues and pull requests: #13, #14, #15 and #16.
 * More probabilities in IntentModel.
 * Fixed AverageRecommendationMetric.
* Added LDA recommender in RecommenderExample
* Added CPR diversity metric and PM re-ranking.
* Added K-call metric.

## v0.4.1

* Added DitheringReranker.
* Fixed issue #10 (thanks to @jacekwasilewski).
* Merged FastPreferenceData and FasterPreferenceData to solve issue #11.

## v0.4

See [[Migrating from v0.3 to v0.4]]

## v0.3

See [[Migrating from v0.1 to v0.3]]
