# Debugging Test Generation
1. Timeout for running a test
Properties.TIMEOUT allows us to debug the instrumented code, otherwise, eclipse debugger will stuck. We can set breakpoints in org.evosuite.testcase.execution.ExecutionTracer to check running details.

2. The class for instrumentation: org.evosuite.instrumentation.BytecodeInstrumentation

# Dynamic Instrumentation
It is common that we need to instrument more branches than expected during runtime. However, it is challenging to modify the bytecode of a Java class which have been loaded into JVM. Here, we support this function by creating new classloaders. Each time we require new instrumentation for certain class or method, we create a new classloader, and force evosuite++ to run test cases under this classloader. A typical example is we apply TestCaseLegitimizer (org.evosuite.testcase.synthesizer.TestCaseLegitimizer) to legitimize a test case so that its invoked target method is reachable.

Readers can check the commit `a2300be` for examples.

# Continuous Integration
1. When running evosuite in Travis, we need to suppress log4j trace by setting the logback.xml file in src/test/resources.
2. In Evosuite++, we use JFX to visualize the debugging process, thus only oraclejdk8 is supported (not openjdk8) for maven compiling.

# Addressing Flag Problem
To be continued...

# Smart Mutation
To be continued...

# Smart Object Construction
This feature allows evosuite++ to automatically generate a test template which is evolved specifically to cover certain branches.
- Debugging a SF100 Java method.
programmers can check SF100OverallTest.testBugExample() to add the project-id and method signature.
```
        @Test
	public void testBugExample() {
		String projectId = "83_xbus";
		String[] targetMethods = new String[]{
				"net.sf.xbus.protocol.xml.XBUSXMLMessage#synchronizeResponseFields(Lnet/sf/xbus/base/xbussystem/XBUSSystem;)V"
				};
		
		int repeatTime = 1;
		int budget = 100;
		Long seed = null;
		
		String fitnessApproach = "branch";
		
		boolean aor = true;
		CommonTestUtil.evoTestSingleMethod(projectId,  
				targetMethods, fitnessApproach, repeatTime, budget, true, 
				seed, aor, "generateMOSuite", "MOSUITE", "DynaMOSA");
		
		System.currentTimeMillis();
	}
```
        