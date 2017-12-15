Workflow:
1. Get stable DynaSim version
1. Automatically generate test data once
    1. Automatically generate the data with ['dsUnitMake_autogenData.m'](https://github.com/DynaSim/unit-test/blob/master/dsUnitMake_autogenData.m).
1. Do DynaSim development. As new functions and features are added...
    1. Add code from [function template](https://github.com/DynaSim/DynaSim/wiki/Unit-Testing-Function-Template) to new DynaSim functions.
    1. Regenerate the data for the new functions
1. Run unit tests using ['dsUnitRun_all.m'](https://github.com/DynaSim/unit-test/blob/master/dsUnitRun_all.m).

Here is a `matlab.unittest` [testing template](https://github.com/DynaSim/unit-test/blob/master/dsUnitTemplate.m).