## Notable code deletions

To allow finding code in the git history.

1. [2020-08-22 remove 2 rare events][rare-trim-2] Removes rare test events that are no longer happening: `uiagentWarning`, `appIsNotReadyToBeLaunched`. Had to restore retry launching, as it is still needed to avoid https://github.com/sparta-science/connect/issues/17

[rare-trim-2]: https://github.com/sparta-science/connect/commit/e80adea8b45e01f122fe815800c4b312e4a7ce7c#diff-33a04e3428e597d8d5bf5d4317d6cb60L46-L51