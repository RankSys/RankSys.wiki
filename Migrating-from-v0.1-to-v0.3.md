Main changes from v0.1 to v0.3. Many things have been added, mainly:
- RankSys-fast: fast sub-classes/interfaces of core components.
- RankSys-novdiv, RankSys-novelty, RankSys-diversity: more metrics and diversification algorithms under a new structure of modules and packages replacing the old RankSys-diversity module.
- RankSys-rec, RankSys-nn, RankSys-mf: collaborative filtering recommendation algorithms! No need to use other frameworks anymore ;-)


Some things have changes from v0.1 as well. If you have code that depends on that version, you can make the transition to v0.3 tanking into account the following changes:
* Big move of maven modules and packages. You might need to update your imports.
* IdDoublePair renamed to IdDouble.
* IdValuePair renamed to IdObject.
* PersonalizableModel renamed to UserModel.
* PersonalizableModel.UserModel renamed to UserModel.Model.
* es.uam.eps.ir.ranksys.core.data package renamed to es.uam.eps.ir.ranksys.core.preference.
* RecommenderData renamed to PreferenceData, with important changes:
 * IdPref replaces IdObject when returning preference data in PreferenceData.
 * numUsers() returns the total number of users, numUsersWithPreferences() only those with preferences. Item for numItems().
 * getAllUsers() returns a stream with all the users, getUsersWithPreferences() only the users with preferences. Idem for getAllItems().
* DoubleParser class to parse without boxing/unboxing.

Did I miss anything important? Please share!
