### Prerequisites

1. Make sure Drafter builds on your platform and that all tests are go
2. If needed, add Drafter' master branch to your binding's repository `git submodule add https://github.com/apiaryio/drafter.git`. Always make sure to use the latest release on the branch `master`.

### Interface to wrap

1. Wrap API Blueprint AST - [Blueprint.h](https://github.com/apiaryio/snowcrash/blob/master/src/Blueprint.h)
2. Wrap API Blueprint Source maps - [BlueprintSourcemap.h](https://github.com/apiaryio/snowcrash/blob/master/src/BlueprintSourcemap.h)
3. Wrap the parser entry point - [drafter.h](https://github.com/apiaryio/drafter/blob/master/src/drafter.h)
4. Wrap the parser report - [reporting.h](https://github.com/apiaryio/drafter/blob/master/src/reporting.h)

Or

You can use the [C interface](https://github.com/apiaryio/drafter/blob/master/README.md#c-interface) described in the README.

### Let us know

Add your binding to Drafter [README.md](https://github.com/apiaryio/drafter/blob/master/README.md) and submit a pull request.


