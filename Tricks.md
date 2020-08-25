- Properties.TIMEOUT allows us to debug the instrumented code, otherwise, eclipse debugger will stuck.
We can set breakpoints in org.evosuite.testcase.execution.ExecutionTracer

- The class for instrumentation: org.evosuite.instrumentation.BytecodeInstrumentation


|Algorithm                |-Option	        |-Dstrategy	            |-Dalgorithm |
|-------------------------|---------------------|---------------------------|------------|
|Monotomic GA	          |generateSuite	|Evosuite	            |MONOTONIC_GA|
|DynaMOSA	          |generateMOSuite	|MOSUITE	            |DynaMOSA    |
|MOSA	                  |generateMOSuite 	|MOSUITE	            |MOSA        |
|Random	                  |generateTests	|ONEBRANCH	            |random      |
|DSE	                  |generateSuiteUsingDSE|DSE	                    |/           |
|Hybrid Data Collector	  |generateTests	|EMPIRICAL_HYBRID_COLLECTOR |/           |
|Learning-based Hybrid	  |generateTests	|LEARNING_BASED_HYBRID	    |/           |