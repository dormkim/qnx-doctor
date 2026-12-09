# English-only edit (2026-12-09) and the seal hashes

The hackathon asks for all submitted materials in English. On 2026-12-09 the remaining Korean text was
translated or removed. Inside the sealed sets this touched only comments, one `_note` string in
`sealed_v4_1117/answers/labels.json`, and file references in prose. No label, expected answer, score or
harness logic changed.

The sha256 values in each `SEAL.md` describe the files as sealed, at commit `3cdb5d1` (before this edit).
To check a seal, use that commit:

    git worktree add /tmp/qd-sealed 3cdb5d1

To see that this edit is text-only, read the diff:

    git diff 3cdb5d1 -- bench/sealed_v4_1117 bench/sealed_v5_1118 bench/sealed_v6_1123

Removed files were Korean-language duplicates of English documents kept in the repo:
`docs/analysis_sealed3_1117.md` and `RESULT_1118.md` in `sealed_v4_1117` and `sealed_v5_1118`.
