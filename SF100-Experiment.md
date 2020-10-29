# Experimental Projects and Their Required Platform
Evosuite provides SF100 dataset as a standard benchmark to run experiment. 
Readers can check https://www.evosuite.org/experimental-data/sf100/ for more details.
In this dataset, each project is specified with a configuration file in $project_name$/evosuite-files/evosuite.properties, which adds required libraries into classpath.
However, different operation systems use different file separator, e.g., Linux system uses `:` while Windows system uses `;`.
Here, Evosuite++ provides a Java application (in `ConfigurationTransformer`) to translate between Linux and Windows.