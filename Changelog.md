## [1.200.235](#1-200-235) 2017-03-06
### Fixes
- Fixed error with filters in modal windows not being applicable.
- Fixed non-translated Boolean filters.
- Fixed login and account changing in tenants that contain '.' in their short code.

### Features
- Add Configure Lists button to external entities modeling, both in their list and while editing.
- Implement localization:
    - Dates formatted according to browser location.
    - Values formatted according to browser location.
- Added specific filtering for Value Pair attributes in lists.
- Added specific filtering for Other Entity attributes in lists.
- Added a way to download JSON and C# samples for external entities, to facilitate developing of Remote Query scripts.
- Added a way to define customized From emails in the notifications:
    - Each specific notification can have an email and, optionally, a display name for that email to define where the user receives their emails from.
    - If omitted, uses the default, subscription-wide, From email.

