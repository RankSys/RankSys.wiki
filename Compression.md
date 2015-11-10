The module RankSys-compression contains the code that was use for the paper "Analysing compression techniques for In-Memory Collaborative Filterin" (check the [References] section).

This module contains implementations of the FasterPreferenceData interface (see [Input-Data]) that use state-of-the-art integer compression techniques to significantly reduce the memory footprint of preference data stored in main memory. Three classes imlpementing the FasterPreferenceData are included in this module:
* AbstracCODECPreferenceData: abstract implementation that applies integer compression techniques to the lists of user/item ids.
* BinaryCODECPreferenceData: implements the previous abstract class for the case of binary preference data.
* RatingCODECPreferenceData: implements the previous abstract class for the case of rating preference data.

Check the CompressionExample in RankSys-example and the separate project [recsys2015](http://github.com/saulvargas/recsys2015) to see examples of usage of this module.
