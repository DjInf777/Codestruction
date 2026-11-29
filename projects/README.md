# Projects

One folder per repo built with codestruction. The dashboard creates it when the setup form is submitted.

```
projects/<repo>/
├── profile.md        setup form output (templates/profile.md)
├── state.md          current stage, branch, open PR, target branch
├── decisions/        S<stage>-D<nn>.md
├── directives/       every directive sent, in order
├── reviews/          one file per PR review
└── reports/          the builder's stage reports
```

Folders appear when their first file is written, never empty.
