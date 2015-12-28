### [Unreleased]

#### Added:

- settings_template.py with comments;

#### Changed:

- Event class: new properties (created, updated, start, end); new methods (is_successor, merge, backup, add_slice).

### [v1.0.0 Oxenaforda] - 2015-12-25

#### Added:

- CollectorEmulator class: emulator for real-time messages Collector for online clustering testing. Using fast_forward ratio it's possible to adjust the speed.

#### Changed:

- EventDetector class: grid approach for outliers detection deprecated. Instead kNN distance is used (via bunch of KDTrees: so-called KDForest (-_-) ).

#### Fixed:

- Entropy calculations in Event class: groupby from itertools require sorting.

#### Removed:

- All grid-related calcualtions and functions.