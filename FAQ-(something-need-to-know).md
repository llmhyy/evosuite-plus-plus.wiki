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
After running the above method, the debugger folder should contain a folder with the name of the branch analyzed, which is `I87 Branch 25 IFNE L97` in this example. This folder will contain text files of the test cases generated after each node, and multiple graph images which differ in the node that is highlighted. For example referring to the screenshot below, the `2-ChkOrdCanRs_TypeSequence2#equals#28.txt` file contains the initial test case generated after exploring the graph node with ID 28. The graph node with ID 28 is highlighted in the graph image `I87 Branch 25 IFNE L97#28.png`.

![debug_folder_files](https://user-images.githubusercontent.com/40322372/97604634-ae597d80-1a48-11eb-80fb-f27765277b4f.png)

To better visualize the changes to each test case at different stages, we provide a visualization tool that can be run by executing the JUnit test `StartVisualizer.startVisualizer()` in Evosuite. On start, you will be prompted to choose the test case text file that you would like to start visualizing as shown in the screenshot below. This test case text file should be in the debugger branch folder, which is `I87 Branch 25 IFNE L97` in this example.

![visualizer_start](https://user-images.githubusercontent.com/40322372/97605833-178dc080-1a4a-11eb-8399-f0e7bbd7803c.png)

We chose the first test case generated, `0-initial.txt`. This test case is displayed on the left, while the test case displayed on the right is the next test case mutated after exploring a certain node in the graph. This explored node has ID 28 which is highlighted in the graph at the bottom of the visualizer. You can use this visualizer to easily identify the differences Evoobj made to the test cases after exploring a node in the dataflow graph.

![visualizer_first_testcase](https://user-images.githubusercontent.com/40322372/97606158-6fc4c280-1a4a-11eb-8203-5b1503313d7a.png)

You can click the _Prev_ and _Next_ buttons on the top right to look at the previous or next test cases, which will cause the test cases and graph image displayed to be modified accordingly. The _File_ button on the top left allows you to manually pick another test case to visualize. Lastly, feel free to resize the various windows in the visualizer as the UI is responsive.