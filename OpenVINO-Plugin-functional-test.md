Functional test is one of OpenVINO testing framework. It is used to verify public Inference Engine API. You can find high level description from https://github.com/openvinotoolkit/openvino/wiki/InferenceEngineTestsInfrastructure. Plugin tests are more dependent to plugin and it requires plugin runtime during the test. The test consists of several functional tests as below. If you are working on enabling new operation support in plugin, you need to check single layer test and add new test case.
* Behavior test: Check basic behavior of plugin related IE API
* Execution graph info: Check 
* Low precision transformation
* Ngraph conversion test
* Single layer test: Check inference result of plugin about single op layer is same with reference or now.
* Subgraph test


	2. Let's dive into GPU plugin Functional test folder structure. All of them are under {OPENVINO_ROOT}/src/tests/functional folder.
		a. Shared test classes folder is common test classes for all plugins.
			i. src/tests/functional/shared_test_classes
		b. Shared
			i. src/tests/functional/plugin/shared
			ii. gtest main and Common test definitions for all plugins
		c. GPU plugin
			i. Instances for GPU plugin. Those instances are using test classes from shared_test_classes.
				1) src/tests/functional/plugin/gpu/shared_tests_instances
			ii. GPU specific single layer test which contains test class, instance and definition
				1) src/tests/functional/plugin/gpu/single_layer_tests
		d. conformance
			i. src/tests/functional/plugin/conformance
			ii. Conformance suit is a set of tests with parameters independent from plug-in specific and limitations. For more details, please refer https://github.com/openvinotoolkit/openvino/wiki/Operation-Conformance-tests
	3. Running options
		a. Full test
			i. >./gpuFuncTests
		b. Test case filtering with word
			i. >./gpuFuncTests --gtest_filter=*smoke*
		c. Test case filtering with test suite name
			i. >./gpuFuncTests --gtest_filter=*smoke_Convolution2D_ExplicitPadding*
		d. Test case filtering with test class name
			i. >./gpuFuncTests --gtest_filter=*ConvolutionLayerTest*
		e. Test case filtering with exclusion. Minus(-) option means excluding the test cases of following keyword.
			i. >./gpuFuncTests --gtest_filter=*smoke*:-*smoke_Convolution2D_ExplicitPadding*
		f. Test result output to file
			i. >./gpuFuncTests --gtest_filter=*smoke* --gtest_output=xml:TEST-gpuFuncTests.xml
	4. Skip test config
		a. Each test case could be listed in skip test config. For example, specific test case could fail until new feature implementation. Then we can add it into the skip test config and make overall test performed without failure.
		b. src/tests/functional/plugin/gpu/shared_tests_instances/skip_tests_config.cpp
