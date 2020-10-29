# Method Retrieval (with condition)
Evosuite++ provides a function to retrieve methods under specific condition. 
For example, we would like to find all the methods in SF100 dataset which contains at least two branches.
To this end, we need to define an option in `evosuite.shell.listmethod.MethodFilterOption`.
Evosuite++ has already provided a set of filters, for example `MethodFilterOption.HAS_BRANCH`, `MethodFilterOption.CALLS_INT_METHOD` (find target methods with method call), etc.
By default, users just need to run `ListMethodsBatch.justRun()` in `shell` project.

If any users is interested in extending their own filter, they need to 
- add a new option in `MethodFilterOption`, 
- extend a case in `MethodFilterOption.getCorrespondingFilter()`, and
- create an implementation for `IMethodFilter` interface.

# Experimental Projects and Their Required Platform
Evosuite provides SF100 dataset as a standard benchmark to run experiment. 
Readers can check https://www.evosuite.org/experimental-data/sf100/ for more details.
In this dataset, each project is specified with a configuration file in $project_name$/evosuite-files/evosuite.properties, which adds required libraries into classpath.
However, different operation systems use different file separator, e.g., Linux system uses `:` while Windows system uses `;`.
Here, Evosuite++ provides a Java application (in `ConfigurationTransformer`) to translate between Linux and Windows.