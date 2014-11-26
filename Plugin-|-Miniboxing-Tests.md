The testing infrastructure allows checking that the critical transformations in the miniboxing plugin work correctly with each change made to the code base. This fact is checked with each pull request or push to the repository:

[![](https://travis-ci.org/miniboxing/miniboxing-plugin.png?branch=wip)](https://travis-ci.org/miniboxing/miniboxing-plugin)

Tests check the plugin functionality. The are grouped in:
 * `<test>.scala` - the test source code, that will be compiled using the plugin
 * `<test>.flags` - (optional) the flags to be passed to the compiler
 * `<test>.check` - (optional) a file that indicates the expected output -- any difference causes the test to fail
 * `<test>.launch` - (optional) used in order to run the compiled program, this file contains the main class and the arguments used in the invocation

### Interesting Tests

Tests are located in [tests/correctness](https://github.com/miniboxing/miniboxing-plugin/tree/wip/tests/correctness/resources/miniboxing/tests/compile). Still, of the approximately 150 tests, some are interesting for showing exactly how the miniboxing transformation works:

 * Tests related to rewiring methods, object creations and parents:
    * [`mb_rewire_method.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_rewire_method.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_rewire_method.check))
    * [`mb_rewire_method_advanced.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_rewire_method_advanced.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_rewire_method_advanced.check))
    * [`mb_rewire_new.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_rewire_new.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_rewire_new.check))
    * [`mb_rewire_spire.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_rewire_spire.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_rewire_spire.check))
    * [`mb_rewire_val.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_rewire_val.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_rewire_val.check))
    * [`mb_tparams_basic.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_tparams_basic.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_tparams_basic.check))
    * [`mb_tparams_rewire_method.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_tparams_rewire_method.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_tparams_rewire_method.check))
    * [`mb_tparams_rewire_new.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_tparams_rewire_new.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_tparams_rewire_new.check))
 * tests related to using the miniboxing runtime
    * [`mb_any_methods.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_any_methods.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_any_methods.check))
    * [`mb_array_ops.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_array_ops.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_array_ops.check))
 * tests related to signatures:
    * [`mb_partial_specialization_basic.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_partial_specialization_basic.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_partial_specialization_basic.check))
    * [`mb_signatures.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_signatures.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_signatures.check))
 * **tests related to the data representation transformation**:
    * [`mb_erasure_torture1.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_erasure_torture1.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_erasure_torture1.check))
    * [`mb_erasure_torture2.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_erasure_torture2.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_erasure_torture2.check))
    * [`mb_erasure_torture3.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_erasure_torture3.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_erasure_torture3.check))
    * [`mb_erasure_torture4.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_erasure_torture4.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_erasure_torture4.check))
    * [`mb_erasure_torture5.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_erasure_torture5.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_erasure_torture5.check))
    * [`mb_erasure_torture6.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_erasure_torture6.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_erasure_torture6.check))
    * [`mb_erasure_torture7.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_erasure_torture7.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_erasure_torture7.check))
    * [`mb_erasure_torture8.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_erasure_torture8.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_erasure_torture8.check))
    * [`mb_erasure_torture9.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_erasure_torture9.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_erasure_torture9.check))
    * [`mb_erasure_torture10.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_erasure_torture10.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_erasure_torture10.check))
    * [`mb_erasure_torture11.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_erasure_torture11.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_erasure_torture11.check))
    * [`mb_erasure_torture12.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_erasure_torture12.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_erasure_torture12.check))
 * tests related to miniboxed class/method nesting:
    * [`mb_nested_class_first.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_nested_class_first.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_nested_class_first.check))
    * [`mb_nested_class_second.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_nested_class_second.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_nested_class_second.check))
    * [`mb_nested_class_third.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_nested_class_third.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_nested_class_third.check))
    * [`mb_nested_class_forth.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_nested_class_forth.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_nested_class_forth.check))
    * [`mb_nested_class_fifth.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_nested_class_fifth.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_nested_class_fifth.check))
    * [`mb_nested_class_sixth.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_nested_class_sixth.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_nested_class_sixth.check))
    * [`mb_nested_specialization_1.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_nested_specialization_1.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_nested_specialization_1.check))
    * [`mb_nested_specialization_2.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_nested_specialization_2.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_nested_specialization_2.check))
    * [`mb_nested_specialization_3.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_nested_specialization_3.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_nested_specialization_3.check))
    * [`mb_nested_specialization_4.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_nested_specialization_4.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_nested_specialization_4.check))
 * tests related to inheritance and parent class rewiring:
    * [`mb_inheritance_parents_first.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_inheritance_parents_first.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_inheritance_parents_first.check))
    * [`mb_inheritance_parents_second.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_inheritance_parents_second.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_inheritance_parents_second.check))
    * [`mb_inheritance_parents_complex.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_inheritance_parents_complex.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_inheritance_parents_complex.check))
    * [`mb_inheritance_parents_third.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_inheritance_parents_third.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_inheritance_parents_third.check))
    * [`mb_inheritance_parents_trait_first.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_inheritance_parents_trait_first.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_inheritance_parents_trait_first.check))
    * [`mb_inheritance_parents_trait_second.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_inheritance_parents_trait_second.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_inheritance_parents_trait_second.check))
    * [`mb_inheritance_parents_generic.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_inheritance_parents_generic.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_inheritance_parents_generic.check))
    * [`mb_inheritance_parents_partial1.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_inheritance_parents_partial1.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_inheritance_parents_partial1.check))
    * [`mb_inheritance_parents_partial2.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_inheritance_parents_partial2.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_inheritance_parents_partial2.check))
 * tests for method specialization (called normalization):
    * [`mb_normalize_1.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_normalize_1.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_normalize_1.check))
    * [`mb_normalize_2.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_normalize_2.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_normalize_2.check))
    * [`mb_normalize_3.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_normalize_3.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_normalize_3.check))
    * [`mb_normalize_4.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_normalize_4.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_normalize_4.check))
    * [`mb_normalize_5.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_normalize_5.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_normalize_5.check))
    * [`mb_normalize_6.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_normalize_6.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_normalize_6.check))
    * [`mb_normalize_7.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_normalize_7.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_normalize_7.check))
    * [`mb_normalize_8.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_normalize_8.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_normalize_8.check))
    * [`mb_normalize_9.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_normalize_9.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_normalize_9.check))
 * tests for method overriding:
    * [`mb_override_1.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_override_1.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_override_1.check))
    * [`mb_override_2.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_override_2.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_override_2.check))
    * [`mb_override_3.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_override_3.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_override_3.check))
    * [`mb_override_4.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_override_4.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_override_4.check))
    * [`mb_override_5.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_override_5.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_override_5.check))
    * [`mb_override_6.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_override_6.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_override_6.check))
    * [`mb_override_7.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_override_7.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_override_7.check))
 * tests for different published examples:
    * [`tutorial.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/tutorial.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/tutorial.check))
    * [`collections-2way.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/collections-2way.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/collections-2way.check))
    * [`collections-no-spec.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/collections-no-spec.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/collections-no-spec.check))
    * [`collections.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/collections.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/collections.check))
    * [`mb_benchmarks_array_base.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_benchmarks_array_base.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_benchmarks_array_base.check))
    * [`mb_benchmarks_array_separate_base.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_benchmarks_array_separate_base.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_benchmarks_array_separate_base.check))
    * [`mb_benchmarks_list.scala`](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_benchmarks_list.scala) ([check file](https://github.com/miniboxing/miniboxing-plugin/blob/wip/tests/correctness/resources/miniboxing/tests/compile/mb_benchmarks_list.check))

### Running the Test Suite

To run the tests, use sbt:
```bash
$ cd ~/Workspace/miniboxing-plugin
$ sbt miniboxing-tests/test
[info] Loading project definition from /mnt/data1/Work/Workspace/dev/miniboxing-plugin/project
[info] Set current project to miniboxing (in build file:/mnt/data1/Work/Workspace/dev/miniboxing-plugin/)
[info] Test run started
[info] Test miniboxing.infrastructure.TestSuite.testCompileOutput started
Picking tests from: /mnt/data1/Work/Workspace/dev/miniboxing-plugin/tests/correctness/../../components/plugin/target/scala-2.11
Picking tests from: /mnt/data1/Work/Workspace/dev/miniboxing-plugin/tests/correctness/resources/miniboxing/tests/compile
Compiling SI-6223.scala                                                ... [ OK ]
Compiling collections-2way.scala                                       ... [ OK ]
Compiling collections-no-spec.scala                                    ... [ OK ]
Compiling collections.scala                                            ... [ OK ]
Compiling gh-bug-1.scala                                               ... [ OK ]
Compiling gh-bug-102.scala                                             ... [ OK ]
Compiling gh-bug-106.scala                                             ... [ OK ]
Compiling gh-bug-107.scala                                             ... [ OK ]
Compiling gh-bug-11.scala                                              ... [ OK ]
Compiling gh-bug-111.scala                                             ... [ OK ]
Compiling gh-bug-111b.scala                                            ... [ OK ]
Compiling gh-bug-112.scala                                             ... [ OK ]
Compiling gh-bug-113.scala                                             ... [ OK ]
Compiling gh-bug-116.scala                                             ... [ OK ]
Compiling gh-bug-117.scala                                             ... [ OK ]
Compiling gh-bug-118.scala                                             ... [ OK ]
Compiling gh-bug-120.scala                                             ... [ OK ]
Compiling gh-bug-122.scala                                             ... [ OK ]
Compiling gh-bug-123d.scala                                            ... [ OK ]
Compiling gh-bug-123d2.scala                                           ... [ OK ]
Compiling gh-bug-126.scala                                             ... [ OK ]
Compiling gh-bug-129.scala                                             ... [ OK ]
Compiling gh-bug-130-a.scala                                           ... [ OK ]
Compiling gh-bug-130-b.scala                                           ... [ OK ]
Compiling gh-bug-130-c.scala                                           ... [ OK ]
Compiling gh-bug-131.scala                                             ... [ OK ]
Compiling gh-bug-132.scala                                             ... [ OK ]
Compiling gh-bug-137-point6.scala                                      ... [ OK ]
Compiling gh-bug-137-pointX.scala                                      ... [ OK ]
Compiling gh-bug-137-pointYa.scala                                     ... [ OK ]
Compiling gh-bug-137-pointYb.scala                                     ... [ OK ]
Compiling gh-bug-138.scala                                             ... [ OK ]
Compiling gh-bug-138b.scala                                            ... [ OK ]
Compiling gh-bug-145.scala                                             ... [ OK ]
Compiling gh-bug-148-collections.scala                                 ... [ OK ]
Compiling gh-bug-148.scala                                             ... [ OK ]
Compiling gh-bug-149.scala                                             ... [ OK ]
Compiling gh-bug-150-warn-1.scala                                      ... [ OK ]
Compiling gh-bug-150-warn-2.scala                                      ... [ OK ]
Compiling gh-bug-150-warn-3.scala                                      ... [ OK ]
Compiling gh-bug-150-warn-4.scala                                      ... [ OK ]
Compiling gh-bug-150-warn-5.scala                                      ... [ OK ]
Compiling gh-bug-150-warn-6.scala                                      ... [ OK ]
Compiling gh-bug-150.scala                                             ... [ OK ]
Compiling gh-bug-150b.scala                                            ... [ OK ]
Compiling gh-bug-18-nested-class-override-1.scala                      ... [ OK ]
Compiling gh-bug-18-nested-class-override-2.scala                      ... [ OK ]
Compiling gh-bug-2.scala                                               ... [ OK ]
Compiling gh-bug-3.scala                                               ... [ OK ]
Compiling gh-bug-34.scala                                              ... [ OK ]
Compiling gh-bug-36.scala                                              ... [ OK ]
Compiling gh-bug-37.scala                                              ... [ OK ]
Compiling gh-bug-39.scala                                              ... [ OK ]
Compiling gh-bug-4.scala                                               ... [ OK ]
Compiling gh-bug-51.scala                                              ... [ OK ]
Compiling gh-bug-53-1.scala                                            ... [ OK ]
Compiling gh-bug-53-2.scala                                            ... [ OK ]
Compiling gh-bug-53-3.scala                                            ... [ OK ]
Compiling gh-bug-55.scala                                              ... [ OK ]
Compiling gh-bug-60.scala                                              ... [ OK ]
Compiling gh-bug-61.scala                                              ... [ OK ]
Compiling gh-bug-63.scala                                              ... [ OK ]
Compiling gh-bug-64-workaround-full.scala                              ... [ OK ]
Compiling gh-bug-64-workaround.scala                                   ... [ OK ]
Compiling gh-bug-64.scala                                              ... [ OK ]
Compiling gh-bug-69.scala                                              ... [ OK ]
Compiling gh-bug-7.scala                                               ... [ OK ]
Compiling gh-bug-71.scala                                              ... [ OK ]
Compiling gh-bug-74.scala                                              ... [ OK ]
Compiling gh-bug-75.scala                                              ... [ OK ]
Compiling gh-bug-76.scala                                              ... [ OK ]
Compiling gh-bug-8.scala                                               ... [ OK ]
Compiling gh-bug-82-1.scala                                            ... [ OK ]
Compiling gh-bug-82-2.scala                                            ... [ OK ]
Compiling gh-bug-82-3.scala                                            ... [ OK ]
Compiling gh-bug-83-1.scala                                            ... [ OK ]
Compiling gh-bug-83-2.scala                                            ... [ OK ]
Compiling gh-bug-84.scala                                              ... [ OK ]
Compiling gh-bug-85-full.scala                                         ... [ OK ]
Compiling gh-bug-85-reduced.scala                                      ... [ OK ]
Compiling gh-bug-88.scala                                              ... [ OK ]
Compiling gh-bug-89.scala                                              ... [ OK ]
Compiling gh-bug-9.scala                                               ... [ OK ]
Compiling gh-bug-90.scala                                              ... [ OK ]
Compiling gh-bug-91.scala                                              ... [ OK ]
Compiling gh-bug-93-full.scala                                         ... [ OK ]
Compiling gh-bug-93-partial.scala                                      ... [ OK ]
Compiling gh-bug-93-red.scala                                          ... [ OK ]
Compiling gh-bug-93-red2.scala                                         ... [ OK ]
Compiling gh-bug-93-red3.scala                                         ... [ OK ]
Compiling gh-bug-93.scala                                              ... [ OK ]
Compiling gh-bug-94.scala                                              ... [ OK ]
Compiling gh-bug-95.scala                                              ... [ OK ]
Compiling gh-bug-98.scala                                              ... [ OK ]
Compiling mb_any_methods.scala                                         ... [ OK ]
Compiling mb_array_ops.scala                                           ... [ OK ]
Compiling mb_benchmarks_array_base.scala                               ... [ OK ]
Compiling mb_benchmarks_array_separate_base.scala                      ... [ OK ]
Compiling mb_benchmarks_list.scala                                     ... [ OK ]
Compiling mb_breeze_1.scala                                            ... [ OK ]
Compiling mb_breeze_2.scala                                            ... [ OK ]
Compiling mb_breeze_3.scala                                            ... [ OK ]
Compiling mb_caseclass_1.scala                                         ... [ OK ]
Compiling mb_duplicator_tpar_si_7626.scala                             ... [ OK ]
Compiling mb_erasure_torture1.scala                                    ... [ OK ]
Compiling mb_erasure_torture10.scala                                   ... [ OK ]
Compiling mb_erasure_torture11.scala                                   ... [ OK ]
Compiling mb_erasure_torture12.scala                                   ... [ OK ]
Compiling mb_erasure_torture2.scala                                    ... [ OK ]
Compiling mb_erasure_torture3.scala                                    ... [ OK ]
Compiling mb_erasure_torture4.scala                                    ... [ OK ]
Compiling mb_erasure_torture5.scala                                    ... [ OK ]
Compiling mb_erasure_torture6.scala                                    ... [ OK ]
Compiling mb_erasure_torture7.scala                                    ... [ OK ]
Compiling mb_erasure_torture8.scala                                    ... [ OK ]
Compiling mb_erasure_torture9.scala                                    ... [ OK ]
Compiling mb_inheritance_parents_complex.scala                         ... [ OK ]
Compiling mb_inheritance_parents_first.scala                           ... [ OK ]
Compiling mb_inheritance_parents_forth.scala                           ... [ OK ]
Compiling mb_inheritance_parents_generic.scala                         ... [ OK ]
Compiling mb_inheritance_parents_partial1.scala                        ... [ OK ]
Compiling mb_inheritance_parents_partial2.scala                        ... [ OK ]
Compiling mb_inheritance_parents_second.scala                          ... [ OK ]
Compiling mb_inheritance_parents_third.scala                           ... [ OK ]
Compiling mb_inheritance_parents_trait_first.scala                     ... [ OK ]
Compiling mb_inheritance_parents_trait_second.scala                    ... [ OK ]
Compiling mb_library_5.scala                                           ... [ OK ]
Compiling mb_library_6.scala                                           ... [ OK ]
Compiling mb_library_7_1.scala                                         ... [ OK ]
Compiling mb_library_7_2.scala                                         ... [ OK ]
Compiling mb_library_8.scala                                           ... [ OK ]
Compiling mb_locals.scala                                              ... [ OK ]
Compiling mb_nested_class_fifth.scala                                  ... [ OK ]
Compiling mb_nested_class_first.scala                                  ... [ OK ]
Compiling mb_nested_class_forth.scala                                  ... [ OK ]
Compiling mb_nested_class_second.scala                                 ... [ OK ]
Compiling mb_nested_class_sixth.scala                                  ... [ OK ]
Compiling mb_nested_class_third.scala                                  ... [ OK ]
Compiling mb_nested_specialization_1.scala                             ... [ OK ]
Compiling mb_nested_specialization_2.scala                             ... [ OK ]
Compiling mb_nested_specialization_3.scala                             ... [ OK ]
Compiling mb_nested_specialization_4.scala                             ... [ OK ]
Compiling mb_normalize_1.scala                                         ... [ OK ]
Compiling mb_normalize_2.scala                                         ... [ OK ]
Compiling mb_normalize_3.scala                                         ... [ OK ]
Compiling mb_normalize_4.scala                                         ... [ OK ]
Compiling mb_normalize_5.scala                                         ... [ OK ]
Compiling mb_normalize_6.scala                                         ... [ OK ]
Compiling mb_normalize_7.scala                                         ... [ OK ]
Compiling mb_normalize_8.scala                                         ... [ OK ]
Compiling mb_normalize_9.scala                                         ... [ OK ]
Compiling mb_old_annot.scala                                           ... [ OK ]
Compiling mb_optimized_spec.scala                                      ... [ OK ]
Compiling mb_override_1.scala                                          ... [ OK ]
Compiling mb_override_2.scala                                          ... [ OK ]
Compiling mb_override_3.scala                                          ... [ OK ]
Compiling mb_override_4.scala                                          ... [ OK ]
Compiling mb_override_5.scala                                          ... [ OK ]
Compiling mb_override_6.scala                                          ... [ OK ]
Compiling mb_override_7.scala                                          ... [ OK ]
Compiling mb_partial_specialization_basic.scala                        ... [ OK ]
Compiling mb_rewire_method.scala                                       ... [ OK ]
Compiling mb_rewire_method_advanced.scala                              ... [ OK ]
Compiling mb_rewire_new.scala                                          ... [ OK ]
Compiling mb_rewire_spire.scala                                        ... [ OK ]
Compiling mb_rewire_val.scala                                          ... [ OK ]
Compiling mb_signatures.scala                                          ... [ OK ]
Compiling mb_spec_hijack_1.scala                                       ... [ OK ]
Compiling mb_spec_hijack_2.scala                                       ... [ OK ]
Compiling mb_spec_hijack_3.scala                                       ... [ OK ]
Compiling mb_spire_1.scala                                             ... [ OK ]
Compiling mb_spire_10.scala                                            ... [ OK ]
Compiling mb_spire_11.scala                                            ... [ OK ]
Compiling mb_spire_13.scala                                            ... [ OK ]
Compiling mb_spire_14.scala                                            ... [ OK ]
Compiling mb_spire_2.scala                                             ... [ OK ]
Compiling mb_spire_3.scala                                             ... [ OK ]
Compiling mb_spire_4.scala                                             ... [ OK ]
Compiling mb_spire_4_1.scala                                           ... [ OK ]
Compiling mb_spire_4_2.scala                                           ... [ OK ]
Compiling mb_spire_5.scala                                             ... [ OK ]
Compiling mb_spire_6.scala                                             ... [ OK ]
Compiling mb_spire_7.scala                                             ... [ OK ]
Compiling mb_spire_8.scala                                             ... [ OK ]
Compiling mb_super_1.scala                                             ... [ OK ]
Compiling mb_tparams_basic.scala                                       ... [ OK ]
Compiling mb_tparams_rewire_method.scala                               ... [ OK ]
Compiling mb_tparams_rewire_new.scala                                  ... [ OK ]
Compiling spec-interop-func-bridge.scala                               ... [ OK ]
Compiling spec-interop-func1.scala                                     ... [ OK ]
Compiling spec-interop-func2.scala                                     ... [ OK ]
Compiling spec-interop-func3.scala                                     ... [ OK ]
Compiling tutorial.scala                                               ... [ OK ]

  193 tests ran, all good :)

[info] Test run finished: 0 failed, 0 ignored, 1 total, 53.023s
[info] Passed: Total 1, Failed 0, Errors 0, Passed 1
[success] Total time: 58 s, completed Nov 26, 2014 5:40:29 AM
```

### Next Steps

You can continue with the following resources:

 * [**Exploring the miniboxing plugin code in Eclipse**](https://github.com/miniboxing/miniboxing-plugin/wiki/Running-|-Exploring-in-Eclipse)
 * [The main page of the DRT virtual machine page](https://github.com/miniboxing/miniboxing-plugin/wiki/Try-|-DRT-Demo-Virtual-Machine)