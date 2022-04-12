Functional test is one of OpenVINO testing framework. It is used to verify public Inference Engine API. You can find high level description from https://github.com/openvinotoolkit/openvino/wiki/InferenceEngineTestsInfrastructure. Plugin tests are more dependent to plugin and it requires plugin runtime during the test. The test consists of several functional tests as below. If you are working on enabling new operation support in plugin, you need to check single layer test and add new test case.
* Behavior test: Check basic behavior of plugin related IE API
* Execution graph info: Check graph handling features of plugin
* Low precision transformation: Check low precision transformation features in plugin
* Single layer test: Check inference result of plugin about single op layer is same with reference or now.
* Subgraph test: Check inference result of plugin about combinations of single op layer


Plugins Functional test folder structure are under {OPENVINO_ROOT}/src/tests/functional folder except Template plugin.
* Shared test classes folder is common test classes for all plugins. It consists of common layer test utilities, test classes of single layer and subgraph. Because the classes are designed for common usage in plugins, some plugin has own single layer test classes which are designed for specific plugin device.
> src/tests/functional/shared_test_classes
* Shared folder has gtest main and common test definitions for all plugins.
> src/tests/functional/plugin/shared
* GPU plugin folder consists of instances of common functional tests, single layer and subgraph tests. You can find instances of test classes from shared_test_classes for GPU plugin in below folder. If you want to add more test cases of some op single layer test, you can add them here.
> src/tests/functional/plugin/gpu/shared_tests_instances
* GPU specific single layer tests are located in separate folder. They were added when tests from shared_test_classes have not enough coverage or cannot run on GPU plugin due to device limitation.
> src/tests/functional/plugin/gpu/single_layer_tests
Conformance test provides plugin's real quality metric statistic. It executes single operation/subgraph tests(IR files) which are parsed from real models (OMZ, DL Benchmark scopes) and reports coverage of op on specific plugin. For more details, please refer https://github.com/openvinotoolkit/openvino/wiki/Operation-Conformance-tests
> src/tests/functional/plugin/conformance

Functional test is using google gtest and you can use running options from gtest.
* Full test
> $./gpuFuncTests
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
