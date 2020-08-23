## Notable code deletions

To allow finding code in git history.

1. [2020-08-22 retry launch][retry-launch] app under test as it no longer fails in UITests. Also removes rare test events that are no longer happening: `uiagentWarning`, `appIsNotReadyToBeLaunched`

[retry-launch]: https://github.com/sparta-science/connect/commit/e80adea8b45e01f122fe815800c4b312e4a7ce7c#diff-33a04e3428e597d8d5bf5d4317d6cb60L46-L51