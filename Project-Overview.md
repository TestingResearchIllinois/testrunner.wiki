# Overview

There are two primary concepts in this project: Test Plugins, and Runners.

Test Plugins are used to hook into the Maven build process and mimic the environment provided by Surefire so that test results are as reliable as possible.

Runners govern the execution of tests, collecting results into a convenient format.

# Test Plugins

Test Plugins are the entry point into your custom code. You need to implement the following interface:

```java
public abstract class TestPlugin {
    public TestPlugin() {}

    public abstract void execute(final MavenProject project);
}
```

Essentially `execute` will function as the `main` for your TestPlugin.

# Runners

## Overview
Runners have one primary function:

```scala
def run(testOrder: Stream[String]): Try[TestRunResult]
```

This allows runners to execute a stream of tests (or a standard Java list, via `Runner.runList`) in an order, returning the result. If some error occurred, this result will be the exception that occurred. Otherwise, it will contain a TestRunResult, as described [below](#Test Run Result).

They do **not** execute the tests themselves, but instead create a separate process which runs an [Executor](#Executors). The various options governing this child process (e.g., environment variables, Java options) may be controlled via the [ExecutionInfo](#ExecutionInfo).

## Creating a Runner 

The simplest method of creating a Runner is to use the Runner factory:

```scala
val runner = RunnerFactory.from(project)
```

In general, each Runner should have a corresponding RunnerProvider, with the following definition:
```
trait RunnerProvider[A <: Runner] {
    def withFramework(project: MavenProject, framework: TestFramework): A
```

RunnerProviders may be used to create specific types of test runners. Currently the only supported framework is JUnit. This may change in the future, which is why it is recommended to simply use the RunnerFactory, which will automatically detect the test framework being used.

# ExecutionInfo

The execution info governs the various options passed to the process spawned by a test Runner. It is created via  an ExecutionInfoBuilder, and may be modified by overriding the `execution` method of a Runner, shown below:

```scala
def execution(testOrder: Stream[String], executionInfoBuilder: ExecutionInfoBuilder): ExecutionInfo
```

The following methods are available for an ExecutionInfoBuilder. Each will *modify* the execution info builder it is called on (that is, it will *not* create a copy and return that). The return value is merely for convenient use.

```scala
def timeout(timeout: Long, timeoutUnit: TimeUnit): ExecutionInfoBuilder
def classpath(classpath: String): ExecutionInfoBuilder
def javaAgent(javaAgent: Path): ExecutionInfoBuilder
def javaOpts(javaOpts: List[String]): ExecutionInfoBuilder
def addJavaOpts(javaOpts: List[String]): ExecutionInfoBuilder
def addProperty(property: (String, String)): ExecutionInfoBuilder
def addProperty(key: String, value: String): ExecutionInfoBuilder
def javaOpt(opt: String): ExecutionInfoBuilder
def outputPath(outputPath: Path): ExecutionInfoBuilder
def environment(env: java.util.Map[String, String]): ExecutionInfoBuilder

def build(): ExecutionInfo
```

# Executors

An executor configures the JUnitRunner for executing a lists of test methods, then executes them, mimicing the JUnit process as closely as possible.

# Test Run Results

The following methods are available for TestRunResults:

```java
public List<String> testOrder();
public Map<TestResult> results();
public Map<DiffContainer> diffs();
```

A test result contains the following information: name, result (PASS, ERROR, FAILURE, or SKIPPED), time (in seconds), and stack trace (only applies if the test did not pass and was not skipped).

# Configuration

The configuration object is used to keep track of properties, and provide a convenient interface for extracting properties without needing to manually specify type conversions. When the TestPlugin execution starts, the System properties will be copied into it. Additionally, all properties store in the global singleton Configuration (`Configuration.config()`) will be copied to the child process created by a Runner by default (though this may not hold for any runners not defined in this Project).