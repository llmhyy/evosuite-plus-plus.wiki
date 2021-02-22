1. What if Evosuite++ cannot find the target method/class?

A: We can check and debug `org.evosuite.executionmode.TestGeneration.generateTests(Strategy strategy, String target, List<String> args)` for more details.

2. What if Evosuite++ finish in no time and report zero coverage?

A: We can check whether the classpath is set correctly by looking into
`org.evosuite.executionmode.TestGeneration.executeTestGeneration(Options options, List<String> javaOpts, CommandLine line)`

3. How can we force Evosuite to reuse (or not reuse) existing variable when generating test case?

A: We can modify the value of `Properties.PRIMITIVE_REUSE_PROBABILITY`. A value of 1 will force Evosuite to always reuse an existing variable, while a value of 0 will force Evosuite to not reuse any existing variables.
