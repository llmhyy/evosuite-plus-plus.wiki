# Debugging Test Generation
1. Timeout for running a test
Properties.TIMEOUT allows us to debug the instrumented code, otherwise, eclipse debugger will stuck. We can set breakpoints in org.evosuite.testcase.execution.ExecutionTracer to check running details.

# Permission of SUT (Software under Test)
Some functions of the SUT are about GUI and audio. Evosuite (and Evosuite++) does not allow the SUT to have such permission by setting `MSecurityManager`. We can modify the code in `MSecurityManager` to allow more permissions for SUT.

# Dynamic Instrumentation
The class for static instrumentation: `org.evosuite.instrumentation.BytecodeInstrumentation`.
It is common that we need to instrument more branches than expected during runtime. However, it is challenging to modify the bytecode of a Java class which have been loaded into JVM. Here, we support this function by creating new classloaders. Each time we require new instrumentation for certain class or method, we create a new classloader, and force evosuite++ to run test cases under this classloader. A typical example is we apply TestCaseLegitimizer (org.evosuite.testcase.synthesizer.TestCaseLegitimizer) to legitimize a test case so that its invoked target method is reachable.

Readers can check the commit `a2300be` for examples.

# Continuous Integration
1. When running evosuite in Travis, we need to suppress log4j trace by setting the logback.xml file in src/test/resources.
2. In Evosuite++, we use JFX to visualize the debugging process, thus only oraclejdk8 is supported (not openjdk8) for maven compiling.

# Functions of Evosuite++
## Addressing Flag Problem
To be continued...

## Smart Mutation
To be continued...

## Smart Object Construction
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
        
- Debugging Smart Object Construction.

We also provide a visualization facilities for debugging the object construction graph given branch. Given an example, as long as we set `ConstructionPathSynthesizer.debuggerFolder` as your customized address and the second parameter of `generateCode()` method to be true. An example is showed as follows:
```
        @Test
	public void testConstructionException() throws ClassNotFoundException, RuntimeException {
		
//		Properties.RANDOM_SEED = 1599466414837l;
		
		setup();
		
		String projectId = "84_ifx-framework";
		String className = "net.sourceforge.ifxfv3.beans.ChkOrdCanRs_TypeSequence2";
		String methodName = "equals(Ljava/lang/Object;)Z";
		int lineNumber = 97;
		
		String defaultClassPath = System.getProperty("java.class.path");
		StringBuffer buffer = new StringBuffer();
		List<String> classPaths = SFBenchmarkUtils.setupProjectProperties(projectId);
		for(String classPath: classPaths) {			
//			ClassPathHandler.getInstance().addElementToTargetProjectClassPath(classPath);
			buffer.append(File.pathSeparator + classPath);
		}
		
		String newPath = defaultClassPath + buffer.toString();
		System.setProperty("java.class.path", newPath);
		
		Properties.TARGET_CLASS = className;
		Properties.TARGET_METHOD = methodName;

		ArrayList<Branch> rankedList = buildObjectConstructionGraph4SF100(classPaths);

		Branch b = searchBranch(rankedList, lineNumber);
		System.out.println(b);
		ConstructionPathSynthesizer.debuggerFolder = "D:\\linyun\\test\\";
		generateCode(b, true, false);
	}
```
//Aaron todo finish the rest.