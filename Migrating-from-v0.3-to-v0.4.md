Main changes from v0.3 to v0.4:
- Change of license, from GPL3 to MPL2.
- RankSys-compression: state-of-the-art compression techniques for PreferenceData implementations.
- The groupId of RankSys changes to org.ranksys.
- From v0.4 onwards, new code will be added under the org.ranksys package systems.

Other significant changes:
- IdPref, PreferenceData and derivatives do not keep anymore "other information" O for user-item preferences. Extend this interface in case you need this.
- Stats can be resetted for re-usability.
- Added IntParser, string parser to primitive int, with a default "dip" parser.
- Added ArrayDoubleIterator, a double iterator that wraps a double[].
- Added ArrayIntIterator, an int iterator that wraps a int[].
- Added FasterPreferenceData, an even faster access to user-item preference data.
- Added a notSelf filter to Filters and FastFilters for user recommendation, so that a recommender avoids, for a target user, to be recommended herself.
- Added a FastEsembleRecommender that aggregates the scores of several underlying recommenders.
- Added ReciprocalRank metric.
- ALSFactorizer does not log the error with the default logging level INFO but with level FINE (thanks to @jacekwasilewski). 
- SetCosineSimilarity and VectorCosineSimilarity include a boolean parameter "dense" in the constructor. If dense = true, they will use simple arrays for their internal calculations. Otherwise, a map will be used instead.
- Added Recall metric (by @jacekwasilewski).
- IntentModel is now an abstract class, the previous feature-based IntentModel is now FeatureIntentModel (thanks to @jacekwasilewski).
- Added some unit test for FeatureIntentModel using the Spock framework (by @jacekwasilewski).
- Caching disabled by default in user-models in the examples (thanks to @jacekwasilewski).
- More examples of re-rankers (by @jacekwasilewski).
- Updated version of fastutil from 6.6.3 to 7.0.6.

Minor changes can be seen in the commits between v0.3 and v0.4.

Did I miss anything important? Please share!
