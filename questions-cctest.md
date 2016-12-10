With the Dockerfiles in https://github.com/PaddlePaddle/Paddle/pull/813, which installs google-test, cmake works, but ctest reports many failures as follows. What is the right way to looking for more details with ctest?

```
root@1006ac5a1c47:/paddle/build# ctest
Test project /paddle/build
      Start  1: test_CommandLineParser
 1/56 Test  #1: test_CommandLineParser ..............   Passed    0.04 sec
      Start  2: test_Logging
 2/56 Test  #2: test_Logging ........................   Passed    0.04 sec
      Start  3: test_Thread
 3/56 Test  #3: test_Thread .........................   Passed    0.22 sec
      Start  4: test_StringUtils
 4/56 Test  #4: test_StringUtils ....................   Passed    0.04 sec
      Start  5: test_CustomStackTrace
 5/56 Test  #5: test_CustomStackTrace ...............   Passed   20.12 sec
      Start  6: test_ThreadBarrier
 6/56 Test  #6: test_ThreadBarrier ..................   Passed    0.08 sec
      Start  7: test_SpinLock
 7/56 Test  #7: test_SpinLock .......................   Passed    0.07 sec
      Start  8: test_SIMDFlags
 8/56 Test  #8: test_SIMDFlags ......................   Passed    0.03 sec
      Start  9: test_CustomStackTracePrint
 9/56 Test  #9: test_CustomStackTracePrint ..........   Passed    0.63 sec
      Start 10: test_ExecViaCpu
10/56 Test #10: test_ExecViaCpu .....................   Passed    0.04 sec
      Start 11: test_SIMDFunctions
11/56 Test #11: test_SIMDFunctions ..................   Passed    0.04 sec
      Start 12: test_TrainingAlgorithm
12/56 Test #12: test_TrainingAlgorithm ..............   Passed    2.38 sec
      Start 13: test_SparseMatrix
13/56 Test #13: test_SparseMatrix ...................   Passed    0.04 sec
      Start 14: test_matrixCompare
14/56 Test #14: test_matrixCompare ..................   Passed    0.04 sec
      Start 15: test_sparseMatrixCompare
15/56 Test #15: test_sparseMatrixCompare ............   Passed    0.03 sec
      Start 16: test_perturbation
16/56 Test #16: test_perturbation ...................   Passed    0.03 sec
      Start 17: test_CpuGpuVector
17/56 Test #17: test_CpuGpuVector ...................   Passed    0.04 sec
      Start 18: test_Allocator
18/56 Test #18: test_Allocator ......................   Passed    0.04 sec
      Start 19: test_Tensor
19/56 Test #19: test_Tensor .........................   Passed    4.70 sec
      Start 20: test_lazyAssign
20/56 Test #20: test_lazyAssign .....................   Passed    1.07 sec
      Start 21: test_FPException
21/56 Test #21: test_FPException ....................   Passed    0.04 sec
      Start 22: test_GpuProfiler
22/56 Test #22: test_GpuProfiler ....................   Passed    0.03 sec
      Start 23: test_BaseMatrix
23/56 Test #23: test_BaseMatrix .....................   Passed    0.03 sec
      Start 24: test_Matrix
24/56 Test #24: test_Matrix .........................   Passed    0.03 sec
      Start 25: test_common
25/56 Test #25: test_common .........................   Passed    5.80 sec
      Start 26: test_ProtoDataProvider
26/56 Test #26: test_ProtoDataProvider ..............   Passed    2.53 sec
      Start 27: test_LayerGrad
27/56 Test #27: test_LayerGrad ......................   Passed   12.39 sec
      Start 28: test_ActivationGrad
28/56 Test #28: test_ActivationGrad .................   Passed    0.04 sec
      Start 29: test_ConvTrans
29/56 Test #29: test_ConvTrans ......................   Passed    0.05 sec
      Start 30: test_ConvUnify
30/56 Test #30: test_ConvUnify ......................   Passed    0.04 sec
      Start 31: test_BatchNorm
31/56 Test #31: test_BatchNorm ......................   Passed    0.14 sec
      Start 32: test_Evaluator
32/56 Test #32: test_Evaluator ......................   Passed    0.33 sec
      Start 33: test_LinearChainCRF
33/56 Test #33: test_LinearChainCRF .................   Passed    0.30 sec
      Start 34: test_MultinomialSampler
34/56 Test #34: test_MultinomialSampler .............   Passed    0.90 sec
      Start 35: test_PyDataProvider
35/56 Test #35: test_PyDataProvider .................***Failed    0.02 sec
      Start 36: test_RecurrentLayer
36/56 Test #36: test_RecurrentLayer .................   Passed    0.04 sec
      Start 37: test_WarpCTCLayer
37/56 Test #37: test_WarpCTCLayer ...................***Exception: Other  0.07 sec
      Start 38: test_RecurrentGradientMachine
38/56 Test #38: test_RecurrentGradientMachine .......***Failed    0.02 sec
      Start 39: test_NetworkCompare
39/56 Test #39: test_NetworkCompare .................***Failed    0.02 sec
      Start 40: test_PyDataProvider2
40/56 Test #40: test_PyDataProvider2 ................***Failed    0.02 sec
      Start 41: socket_test
41/56 Test #41: socket_test .........................   Passed    1.98 sec
      Start 42: test_ProtoServer
42/56 Test #42: test_ProtoServer ....................   Passed    0.10 sec
      Start 43: test_ParameterServer2
43/56 Test #43: test_ParameterServer2 ...............   Passed   33.77 sec
      Start 44: test_Prediction
44/56 Test #44: test_Prediction .....................***Failed    0.02 sec
      Start 45: test_Compare
45/56 Test #45: test_Compare ........................***Failed    0.02 sec
      Start 46: test_Trainer
46/56 Test #46: test_Trainer ........................***Failed    0.02 sec
      Start 47: test_TrainerOnePass
47/56 Test #47: test_TrainerOnePass .................***Failed    0.02 sec
      Start 48: test_CompareTwoNets
48/56 Test #48: test_CompareTwoNets .................***Failed    0.02 sec
      Start 49: test_CompareTwoOpts
49/56 Test #49: test_CompareTwoOpts .................***Failed    0.02 sec
      Start 50: test_CompareSparse
50/56 Test #50: test_CompareSparse ..................***Failed    0.02 sec
      Start 51: test_recurrent_machine_generation
51/56 Test #51: test_recurrent_machine_generation ...***Failed    0.02 sec
      Start 52: test_PyDataProviderWrapper
52/56 Test #52: test_PyDataProviderWrapper ..........***Failed    0.02 sec
      Start 53: test_config_parser
53/56 Test #53: test_config_parser ..................***Failed    0.02 sec
      Start 54: test_swig_api
54/56 Test #54: test_swig_api .......................   Passed    8.06 sec
      Start 55: layers_test
55/56 Test #55: layers_test .........................***Failed    0.02 sec
      Start 56: test_layerHelpers
56/56 Test #56: test_layerHelpers ...................   Passed    6.52 sec

71% tests passed, 16 tests failed out of 56

Total Test time (real) = 103.64 sec

The following tests FAILED:
	 35 - test_PyDataProvider (Failed)
	 37 - test_WarpCTCLayer (OTHER_FAULT)
	 38 - test_RecurrentGradientMachine (Failed)
	 39 - test_NetworkCompare (Failed)
	 40 - test_PyDataProvider2 (Failed)
	 44 - test_Prediction (Failed)
	 45 - test_Compare (Failed)
	 46 - test_Trainer (Failed)
	 47 - test_TrainerOnePass (Failed)
	 48 - test_CompareTwoNets (Failed)
	 49 - test_CompareTwoOpts (Failed)
	 50 - test_CompareSparse (Failed)
	 51 - test_recurrent_machine_generation (Failed)
	 52 - test_PyDataProviderWrapper (Failed)
	 53 - test_config_parser (Failed)
	 55 - layers_test (Failed)
Errors while running CTest
```